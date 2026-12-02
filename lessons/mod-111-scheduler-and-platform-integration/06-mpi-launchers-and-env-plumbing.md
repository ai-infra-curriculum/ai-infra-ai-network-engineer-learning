# MPI Launchers and Environment Plumbing — Open MPI PMIx/UCX, MPICH Hydra, NCCL

Chapters 1–5 built the scaffolding: a topology-aware scheduler, a container runtime, a Multus-wired SR-IOV VF per pod, and gang-scheduled admission. The GPUs are allocated, the containers are running, the fabric NIC is attached. And the first NCCL AllReduce runs at a tenth of expected throughput because `NCCL_SOCKET_IFNAME` is wrong and the collective fell back to TCP over the primary CNI.

This chapter is about the last mile: convincing the *user process* to actually use the fabric the operator wired up for it. Three workstreams, all tied together by environment variables:

1. **The launcher chain** — mpirun under Slurm (`srun --mpi=pmix` is the Slurm-native path; `mpirun` wraps it), mpirun under Kubernetes via the MPI Operator, and the MPICH Hydra alternative.
2. **The PMIx / UCX / NCCL stack** — what each library does and which variables each honours.
3. **The variable catalogue** — the ~15 env variables that between them determine whether a collective runs on the fabric at line rate or falls back to TCP.

This is the chapter you refer back to when debugging. It is deliberately a *catalogue* chapter: terse, reference-oriented, and the thing you print and tape to the wall.

Primary references:

- Open MPI user guide — [docs.open-mpi.org](https://docs.open-mpi.org/).
- OpenPMIx standard — [pmix.github.io/standard](https://pmix.github.io/standard/).
- UCX documentation — [openucx.readthedocs.io](https://openucx.readthedocs.io/). Build options and environment variables.
- MPICH documentation — [mpich.org](https://www.mpich.org/) and [github.com/pmodels/mpich](https://github.com/pmodels/mpich). Hydra process manager at `src/pm/hydra/`.
- NVIDIA NCCL documentation — [docs.nvidia.com/deeplearning/nccl](https://docs.nvidia.com/deeplearning/nccl/). Environment variables, topology files.
- NVIDIA HPC-X — [docs.nvidia.com/networking/hpcx](https://docs.nvidia.com/networking/hpcx/).
- SchedMD, Slurm MPI guide — [slurm.schedmd.com/mpi_guide.html](https://slurm.schedmd.com/mpi_guide.html).

## The stack in one diagram

```
┌───────────────────────────────────────────────────────────────────┐
│  User process (PyTorch, TensorFlow, Megatron-LM, custom MPI code)  │
└───────────────────────────────────────────────────────────────────┘
                │                                     │
                ▼                                     ▼
      ┌─────────────────┐                  ┌───────────────────┐
      │ MPI (Open MPI / │                  │ NCCL              │
      │ MPICH) over UCX │                  │ (collective comms │
      │                 │                  │  for GPU tensors) │
      └─────────────────┘                  └───────────────────┘
                │                                     │
                ▼                                     ▼
      ┌───────────────────────────────────────────────────────┐
      │  UCX (transport layer: RC, DC, UD, TCP, shared-mem)    │
      └───────────────────────────────────────────────────────┘
                              │
                              ▼
      ┌───────────────────────────────────────────────────────┐
      │  libibverbs / libfabric / RoCE verbs / TCP sockets     │
      └───────────────────────────────────────────────────────┘
                              │
                              ▼
      ┌───────────────────────────────────────────────────────┐
      │  /dev/infiniband/*, /dev/nvidia-uvm, /sys/class/net   │
      │  (the hardware the SR-IOV VF or shared HCA exposed)   │
      └───────────────────────────────────────────────────────┘

      ┌───────────────────────────────────────────────────────┐
      │  PMIx server (slurmstepd on Slurm; mpirun process      │
      │  with a PMIx-backed launcher on Kubernetes)            │
      └───────────────────────────────────────────────────────┘
```

Each layer has env variables that steer it. Getting them consistent across the whole stack is the job.

## Launcher — what mpirun actually does

`mpirun` is a *process launcher*. It does five things:

1. **Reads a hostfile or discovers hosts from the resource manager.** Under Slurm, mpirun reads `$SLURM_JOB_NODELIST`. Under Kubernetes, the MPI Operator supplies a hostfile mounted into the Launcher pod.
2. **Starts N copies of the user binary on the right nodes.** Via SSH, via Slurm's PMIx launch, or via other transports depending on build options and flags.
3. **Bootstraps PMIx / PMI-2.** A key-value store each rank uses to exchange its endpoint info. Open MPI, MPICH, NCCL (via OMPI), and UCX all consume it.
4. **Propagates environment variables** from the launcher process to each rank.
5. **Collects exit codes** and signals the process group on failure.

The Slurm-native equivalent is `srun --mpi=pmix` — the launcher *is* `srun`, and PMIx is hosted by `slurmstepd`. In that case `mpirun` is not needed at all; the binary links against Open MPI / MPICH, which detects the PMIx server on startup.

### Open MPI — the two launchers

Open MPI ships two launchers:

- **PRRTE / PRTE** — the modern launcher, successor to ORTE. Used by `mpirun` in Open MPI 5.x. PMIx-native. [github.com/openpmix/prrte](https://github.com/openpmix/prrte).
- **ORTE** — the legacy launcher in Open MPI 4.x and earlier. Still PMIx-capable but with a different internal architecture.

Under Slurm, prefer `srun --mpi=pmix` over `mpirun` when PMIx versions match — fewer moving parts. Under Kubernetes, the MPI Operator runs `mpirun` from the Launcher pod; PRRTE / ORTE handle the fan-out via SSH or a mounted PMIx server.

### MPICH Hydra

MPICH's default launcher is **Hydra** (`mpiexec.hydra`), independent of Slurm / ORTE. Hydra:

- Spawns processes via SSH, rsh, or a resource-manager-specific bootstrap (Slurm, PBS, LSF).
- Provides its own bootstrap PM (process manager) protocol (PMI-1 or PMI-2); PMIx support requires additional build steps.
- Under Slurm: `srun --mpi=pmi2` is the companion.

Hydra is the standard launcher on cray-mpich and Intel MPI derivatives. On NVIDIA-stack clusters, Open MPI + PMIx is more common, so Hydra tends to appear only when a library specifically wants MPICH ABI.

### Container caveat (recap of Chapter 2)

Inside a pyxis / enroot container, both PRRTE/ORTE and Hydra work *provided* the PMIx client library in the image matches the PMIx server on the host (Slurm) or the launcher pod (Kubernetes MPI Operator). Version skew is the #1 container-launch failure.

## PMIx — the bootstrap

PMIx is the Process Management Interface for Exascale: a key-value store with pub/sub semantics, group operations, and fabric-aware extensions.

What PMIx actually carries, per rank:

- **Rank ID** (`PMIX_RANK`), job ID (`PMIX_JOB_ID`), local rank (`PMIX_LOCAL_RANK`).
- **Endpoint info** — IP:port, GID, QP numbers, UCX worker addresses — each rank publishes its own, fences, then reads peers'.
- **Fabric topology hints** — the "fabric" namespace that lets MPI libraries query "which of these ranks is in my NUMA / GPU / leaf neighbourhood?" This is the plumbing NCCL uses for rail affinity via `NCCL_TOPO_FILE`.

Three env variables matter from the user side:

- `PMIX_SERVER_URI` — the launcher sets this; applications link to libpmix and connect. Do not set it manually.
- `PMIX_MCA_...` — Open MPI style tuning of the PMIx client. Rare to touch.
- `PMIX_HOSTNAME` — override the hostname a rank publishes; useful in tunnel / NAT'd environments, rarely in-cluster.

`srun --mpi=list` lists Slurm's compiled-in PMIx versions; `ompi_info -c | grep PMIx` prints Open MPI's. A match here is a precondition for everything else working.

## UCX — the transport layer

UCX (Unified Communication X) is the user-space transport under Open MPI and increasingly under NCCL. It supports InfiniBand (RC / DC / UD), RoCE (over the same verbs stack), TCP, shared memory, CUDA IPC, and GPUDirect RDMA.

Core UCX env variables:

- `UCX_NET_DEVICES=mlx5_0:1,mlx5_1:1,mlx5_2:1,mlx5_3:1` — the devices to use. Format is `<device>:<port>`. Comma-separated for multi-rail.
- `UCX_TLS=rc,ud,sm,cuda_copy,cuda_ipc,gdr_copy` — transports to consider. `rc` for reliable connected IB/RoCE, `ud` for unreliable datagram, `sm` for shared memory within node, `cuda_copy` + `cuda_ipc` for GPU-to-GPU on same node, `gdr_copy` + `gdr_copy` for GPUDirect RDMA.
- `UCX_IB_GID_INDEX=3` — RoCEv2 GID index, when `rdma_cm` cannot pick; see Chapter 4.
- `UCX_IB_PKEY=0x0a01` — explicit pKey; when the default partition is `limited` (as it should be per `mod-110`).
- `UCX_IB_TRAFFIC_CLASS=106` — the DSCP value (shifted) to tag traffic with, for mapping into a leaf-switch TC.
- `UCX_LOG_LEVEL=info` — diagnostic output on initialisation.
- `UCX_MEMTYPE_CACHE=n` — disable memory type cache during debug; leave on for production.

The devices in `UCX_NET_DEVICES` must match the devices the container actually sees. Inside the pod: `ibv_devinfo` shows HCA names; `UCX_NET_DEVICES` references those names.

## NCCL — the GPU collective layer

NCCL is the GPU-to-GPU collective library. For deep learning, NCCL is where the AllReduce actually runs; MPI / UCX is often just the bootstrap.

Critical NCCL env variables:

- `NCCL_SOCKET_IFNAME=ibs1f0,ibs1f1,ibs1f2,ibs1f3` — Linux interface names to use for the bootstrap connections (TCP-based) and as fallback. Important: the fabric NIC must be listed here *and* the primary CNI (eth0) must be excluded, or NCCL will race and pick the slow path for bootstrap.
- `NCCL_IB_HCA=mlx5_0:1,mlx5_1:1,mlx5_2:1,mlx5_3:1` — RDMA HCA list. This is the data-path selector. Without it, NCCL probes and can pick the wrong HCA order.
- `NCCL_IB_GID_INDEX=3` — RoCEv2 GID index; see Chapter 4.
- `NCCL_IB_TC=106` — DSCP value for RoCE; maps to a traffic class on the leaf switch, honouring the `mod-107` per-TC policy.
- `NCCL_IB_SL=3` — Service Level for InfiniBand; maps to a VL per `mod-107` / `mod-110`.
- `NCCL_IB_TIMEOUT=22` — retry timeout. Default is 14 (4.1 s); 22 is 67 s, useful for very large collectives or sketchy fabrics.
- `NCCL_IB_RETRY_CNT=7` — retransmit attempts. Default 7.
- `NCCL_TOPO_FILE=/etc/nccl/topo.xml` — per-node topology file describing GPU-to-NIC connectivity through NVSwitch, PCIe, NUMA. See [docs.nvidia.com/deeplearning/nccl/user-guide](https://docs.nvidia.com/deeplearning/nccl/user-guide/) and the `nvidia-container-toolkit` default location at `/var/run/nvidia-topologyd/virtualTopology.xml`.
- `NCCL_P2P_DISABLE=0` — intra-node NVLink P2P; leave enabled on NVLink-connected GPUs.
- `NCCL_SHM_DISABLE=0` — shared-memory intra-node fallback; enabled.
- `NCCL_NET_GDR_LEVEL=5` — GPUDirect RDMA level; 5 enables peer across all topologies the HCA supports.
- `NCCL_ALGO=Tree,Ring` — algorithm preference; NCCL picks adaptively.
- `NCCL_DEBUG=INFO` — the diagnostic switch. Print one-rank-per-pod init trace; the first line to check when collectives are slow.
- `NCCL_DEBUG_SUBSYS=INIT,NET,TUNING` — narrow the output.

The "did NCCL pick the fabric" check:

```
NCCL_DEBUG=INFO ... ./train 2>&1 | grep -E "NET/IB|Using network"
```

Look for `NET/IB` — fabric path. `NET/Socket` means it fell back to TCP; `NET/SHM` is intra-node fine; `NET/Plugin` is a custom provider.

## OMPI_MCA — the Open MPI knob surface

Open MPI tunes via the MCA (Modular Component Architecture). Variables take the form `OMPI_MCA_<framework>_<component>_<param>`. The ones that matter in AI-fabric context:

- `OMPI_MCA_pml=ucx` — force the point-to-point messaging layer to UCX. Highly recommended over the built-in PML / BML / BTL chain for RDMA fabrics.
- `OMPI_MCA_osc=ucx` — one-sided communications via UCX.
- `OMPI_MCA_btl=^openib,tcp` — disable the deprecated `openib` BTL and (optionally) TCP BTL. `openib` is being removed in favor of UCX.
- `OMPI_MCA_coll=^hcoll` — disable HCOLL (the NVIDIA hierarchical collective offload) if debugging its interaction with NCCL. Leave it on in production for optimised `MPI_Allreduce` / `MPI_Barrier`.
- `OMPI_MCA_mpi_show_mca_params=all` — dump all effective MCA params at startup. Useful once when auditing a cluster config.
- `OMPI_MCA_mpi_warn_on_fork=0` — suppress the warning when Python forks after MPI_Init. Required because many ML frameworks fork.
- `OMPI_MCA_mca_base_component_show_load_errors=0` — suppress component-load warnings; used for cleaner logs in production.

## Variable catalogue — what to set where

A production AI job sets these systematically. Treat the list below as the canonical set to review against your job:

| Category | Variable | Typical value | Owner |
|---|---|---|---|
| Launcher | `MpiDefault` (`slurm.conf`) | `pmix` | Cluster admin |
| Launcher | `--mpi=pmix` | — | Job script |
| PMIx | `PMIX_SERVER_URI` | *set by Slurm / launcher* | Automatic |
| Open MPI | `OMPI_MCA_pml` | `ucx` | Image or job env |
| Open MPI | `OMPI_MCA_osc` | `ucx` | Image or job env |
| Open MPI | `OMPI_MCA_btl` | `^openib` | Image or job env |
| Open MPI | `OMPI_MCA_mpi_warn_on_fork` | `0` | Image or job env |
| UCX | `UCX_NET_DEVICES` | `mlx5_0:1,mlx5_1:1,mlx5_2:1,mlx5_3:1` | Job env |
| UCX | `UCX_TLS` | `rc,ud,sm,cuda_copy,cuda_ipc,gdr_copy` | Image default |
| UCX | `UCX_IB_GID_INDEX` | `3` (RoCEv2) | Job env; omit on IB |
| NCCL | `NCCL_SOCKET_IFNAME` | `=ibs1f0,ibs1f1,ibs1f2,ibs1f3` | Job env |
| NCCL | `NCCL_IB_HCA` | `mlx5_0:1,mlx5_1:1,mlx5_2:1,mlx5_3:1` | Job env |
| NCCL | `NCCL_IB_GID_INDEX` | `3` (RoCEv2) | Job env; omit on IB |
| NCCL | `NCCL_IB_TC` | `106` | Job env |
| NCCL | `NCCL_IB_SL` | `3` | Job env (IB) |
| NCCL | `NCCL_TOPO_FILE` | `/etc/nccl/topo.xml` | Operator / image |
| NCCL | `NCCL_DEBUG` | `INFO` for dev, unset for prod | Developer |
| NCCL | `NCCL_ALGO` | *unset (adaptive)* | Only set for tuning |
| GPUDirect | `NCCL_NET_GDR_LEVEL` | `5` | Default OK |
| CUDA | `CUDA_VISIBLE_DEVICES` | per-rank | Launcher sets it |
| CUDA / NUMA | Rank-to-core binding | `numactl --physcpubind` / `--bind-to` | Launcher / wrapper |

The "owner" column matters: a variable set three ways (image default, operator injection, job env) gets its value from whichever layer runs last. Agree on one owner per variable or write them down.

## The hello-world: does it work at all?

Before running any real workload on a new cluster or new image, run the two-rank hello:

```bash
srun --nodes=2 --ntasks-per-node=1 --mpi=pmix \
  --container-image=/opt/images/pt-24.07.sqsh \
  bash -c 'NCCL_DEBUG=INFO python -c "
import torch, torch.distributed as dist
dist.init_process_group(backend=\"nccl\")
t = torch.ones(1, device=\"cuda\")
dist.all_reduce(t)
print(f\"rank={dist.get_rank()} value={t.item()}\")
"'
```

Expected:

- NCCL_DEBUG trace shows `NET/IB` and the HCA list.
- `rank=0 value=2.0` and `rank=1 value=2.0`.
- Total runtime < 2 s.

If it hangs, if value is wrong, if NCCL falls back to socket — you have a plumbing problem and the four steps are:

1. Can rank 0 see the HCA? `ibv_devinfo` inside the container.
2. Does PMIx see peers? `PMIX_RANK` and `PMIX_SIZE` set inside each container.
3. Does NCCL see the HCA? `NCCL_DEBUG=INFO` first-20-lines `NET/IB Dev <HCA>` block.
4. Does the pair have fabric connectivity? `ib_write_bw` between the two hosts on the chosen HCAs, bypassing NCCL.

## Common failure modes

- **TCP fallback.** `NCCL_DEBUG` shows `NET/Socket`. Usually `NCCL_IB_HCA` wrong or not set; `UCX_NET_DEVICES` missing; container did not get `/dev/infiniband`.
- **Wrong rail.** Collective runs but p99 is 2× expected. `NCCL_IB_HCA` lists all 4 HCAs but the user did not pin the rank-to-rail binding, so all 8 ranks on a node hammer one HCA. Fix: rank-to-rail binding via `OMPI_MCA_rmaps_base_mapping_policy=numa` and matching `NCCL_IB_HCA` per-rank slicing, or a topology file with the correct NIC affinity.
- **PMIx mismatch.** `srun --mpi=pmix` returns immediately with `PMIX_ERR_UNREACH`. Image's PMIx version does not match Slurm's. Rebuild the image against the cluster's PMIx.
- **Wrong GID.** On RoCEv2 clusters, `NCCL_IB_GID_INDEX` defaults to the RoCEv1 GID and traffic goes to a VLAN the leaf drops. Explicitly set the index that `show_gids` prints as RoCEv2.
- **MTU mismatch.** `UCX_IB_MTU` or `NCCL_IB_MTU` set to a value larger than the fabric supports. Symptoms: hangs at `ibv_create_qp` or at the first large message. Align with fabric MTU (`mod-104` / `mod-110`).
- **Fork warning spam.** Suppress via `OMPI_MCA_mpi_warn_on_fork=0`; the warning is harmless with modern RDMA stacks but is noisy in container logs.
- **HCOLL vs NCCL fight.** For `MPI_Allreduce`, HCOLL and NCCL can both claim the operation; in some builds this causes a performance regression or a hang. If debugging a Megatron-style workload, try `OMPI_MCA_coll=^hcoll` to isolate.

## Summary

- The launcher chain — `srun --mpi=pmix` under Slurm; `mpirun` from the MPI Operator Launcher pod under Kubernetes — is responsible for process spawn, PMIx bootstrap, and environment propagation.
- PMIx is the version-sensitive pivot: Slurm's compiled PMIx and the MPI stack's PMIx must agree, or launches fail cryptically. Verify with `srun --mpi=list` and `ompi_info`.
- UCX is the transport; `UCX_NET_DEVICES`, `UCX_TLS`, `UCX_IB_GID_INDEX`, `UCX_IB_PKEY`, `UCX_IB_TRAFFIC_CLASS` are the knobs.
- NCCL is the GPU collective layer; `NCCL_SOCKET_IFNAME`, `NCCL_IB_HCA`, `NCCL_IB_GID_INDEX`, `NCCL_IB_TC`, `NCCL_IB_SL`, `NCCL_TOPO_FILE` are its fabric-identity variables.
- Open MPI MCA knobs — `OMPI_MCA_pml=ucx`, `OMPI_MCA_btl=^openib`, `OMPI_MCA_osc=ucx` — route MPI through UCX; the deprecated `openib` BTL is being removed.
- Agree on one owner per variable (cluster default, image default, operator injection, job env); a variable set three ways gets its value from last-writer.
- Two-rank NCCL hello-world is the production-readiness test for any new image or cluster. If `NCCL_DEBUG=INFO` does not print `NET/IB`, nothing beyond is worth running.
