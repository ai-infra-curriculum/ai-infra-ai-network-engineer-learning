# MPI and NCCL Coexistence

"Just use NCCL" is a simplification. In practice, a distributed-AI job's launcher is almost always built on top of **MPI** or a **PMIx-speaking** job manager (Slurm, Kubernetes with a PMIx plugin). The MPI stack handles process launch, rank-to-host mapping, environment distribution, and the initial handshake; NCCL handles the collectives once ranks are running. The two coexist cleanly — but understanding how they divide labour is required before you can debug a launch-time hang or decide whether to use `mpirun` vs. `srun --mpi=pmix` vs. `torchrun`.

This chapter explains the MPI side of the story: what MPI does for a NCCL job, which MPI implementation to pick, how the launcher invokes NCCL, and how the two libraries' env vars stay out of each other's way.

Primary references:

- [MPI Forum: MPI 4.1 Standard](https://www.mpi-forum.org/docs/) — the authoritative document.
- [Open MPI documentation](https://www.open-mpi.org/) and [Open MPI FAQ](https://www.open-mpi.org/faq/).
- [MPICH](https://www.mpich.org/) and the [MVAPICH2 / MVAPICH2-GDR project](https://mvapich.cse.ohio-state.edu/).
- [PMIx standard](https://pmix.org/) — the process-management interface.
- [Slurm MPI plugins documentation](https://slurm.schedmd.com/mpi_guide.html).
- [PyTorch Elastic / torchrun](https://pytorch.org/docs/stable/elastic/run.html).

## Why MPI appears in a NCCL job

A NCCL job needs three things before its first `ncclAllReduce`:

1. **Processes launched on each host.** N GPUs across M nodes means N processes, one per GPU (one-process-per-GPU is the current norm).
2. **Each process knows its rank** (0..N-1) and the total rank count.
3. **A way to exchange the NCCL `UniqueId`** — the TCP control-plane token that lets ranks find each other.

MPI gives you all three for free. `mpirun -np 1024 --hostfile hosts ./train.py` launches 1024 processes across the hosts, sets `OMPI_COMM_WORLD_RANK` / `PMI_RANK` env vars per process, and provides the `MPI_COMM_WORLD` communicator that NCCL uses to broadcast its UniqueId.

The alternative is `torchrun` (PyTorch's own launcher that uses rendezvous via a TCP server) or `srun --mpi=pmix` (Slurm using PMIx directly, no MPI daemons involved). All three solve the same problem; the trade-offs are about the launcher's own fault-tolerance and the env-var ergonomics (see [PyTorch Elastic](https://pytorch.org/docs/stable/elastic/run.html)).

MPI is still the most common choice on HPC clusters for one reason: it is the launcher the operator's existing job-scheduler integration assumes. Pick the launcher you can operate, not the one that's trendy.

## The MPI implementations you'll meet

Three live MPI implementations matter in AI-infra:

### Open MPI

[Open MPI](https://www.open-mpi.org/) — the most common choice in NVIDIA-ecosystem AI deployments. Modular, modular-component-architecture (MCA). Rides UCX (via the UCX PML) by default on modern IB/RoCE fabrics; falls back to `openib` BTL on older versions (deprecated).

Key properties:

- **PML / MTL / BTL layering** — explained below.
- **UCX by default** — `mca pml ucx` since Open MPI 4.0.
- **Strong PMIx support** — Open MPI is the home project for PMIx; the integration is tight.
- **HPC-X is Open MPI** — NVIDIA's HPC-X SDK ships a preconfigured Open MPI tuned for ConnectX + Quantum, with SHARP + HCOLL enabled out of the box.

### MPICH

[MPICH](https://www.mpich.org/) — the reference-implementation lineage behind IBM Platform MPI, Intel MPI, MVAPICH2, Cray MPI. Different architectural choices than Open MPI; same MPI-standard API.

- **CH4 device** — the current network layer. Uses libfabric by default (not UCX).
- **Common in Intel-stack deployments** — Intel MPI is MPICH-derived.

### MVAPICH2 / MVAPICH2-GDR

[MVAPICH2](https://mvapich.cse.ohio-state.edu/) — Ohio State's MPI, focused on high-performance IB/RoCE and especially on **GPUDirect** integration for CUDA-aware MPI. **MVAPICH2-GDR** is the GPU-direct variant.

Relevant on legacy HPC centres where MVAPICH2's specific tuning for IB fabrics outperforms Open MPI on certain workloads. Less common in commercial AI cloud deployments.

### Which to pick

- **NVIDIA GPU + IB/RoCE in commercial AI:** NVIDIA HPC-X (Open MPI).
- **Intel CPU + oneAPI:** Intel MPI (MPICH-derived).
- **HPC centres with specific MVAPICH2 lineage:** whatever the local fabric team qualified.

As an AI-network-engineer at an NVIDIA-primary shop, assume HPC-X / Open MPI unless told otherwise.

## The Open MPI layering — PML / MTL / BTL

Open MPI's internals are modular. For a NCCL coexistence story, three layers matter:

### PML — Point-to-point Message Layer

The topmost; implements `MPI_Send`/`MPI_Recv` semantics. Two production PMLs:

- **`pml/ucx`** — delegates to UCX. Default on modern Open MPI with IB/RoCE fabrics. One of the two reasons UCX matters in Chapter 5.
- **`pml/ob1`** — the original, uses BTLs underneath. Fallback / debug option.

You select with `--mca pml ucx` or `--mca pml ob1`. The default is correct 95 % of the time; the explicit flag is useful when debugging.

### MTL — Matched Transport Layer

Alternative to BTL for one-sided-friendly transports. Used primarily with `pml/cm`. Relevant providers:

- **`mtl/ofi`** — libfabric. Used on AWS EFA, HPE Slingshot.
- **`mtl/psm2`** — Intel Omni-Path (legacy).

On EFA: `--mca pml cm --mca mtl ofi`. On IB: `--mca pml ucx`.

### BTL — Byte Transport Layer

The original point-to-point transport layer (OB1 PML uses BTLs). Historical:

- **`btl/openib`** — direct IB verbs. Deprecated in favor of UCX.
- **`btl/vader`** / **`btl/sm`** — shared memory intra-node.
- **`btl/tcp`** — TCP fallback.

You will see BTL references in older configs. For new builds, avoid `openib` BTL; use UCX.

### What any of this has to do with NCCL

Nothing, directly. NCCL is not in the MPI point-to-point path. But: MPI and NCCL are both talking to the same IB HCAs, and their transport-selection must align. If MPI is on UCX with `UCX_NET_DEVICES=mlx5_0:1,mlx5_1:1` and NCCL is on `NCCL_IB_HCA=mlx5_0,mlx5_1`, both use the same NICs — good. If MPI uses `openib` BTL with a different NIC list, you have two libraries competing for QPs on different devices and the failure mode is a slow bootstrap.

Rule: **keep MPI's HCA / GID selection in sync with NCCL's.** One set of HCAs, one GID index, one SL/TC, two libraries pointing at them.

## The launcher story — mpirun vs. srun --mpi=pmix

### mpirun (Open MPI's launcher)

```bash
mpirun -np 1024 --hostfile hosts.txt \
    --bind-to numa --map-by ppr:8:node \
    -x NCCL_DEBUG=INFO -x NCCL_IB_HCA -x NCCL_SOCKET_IFNAME \
    -x LD_LIBRARY_PATH \
    --mca pml ucx --mca btl ^openib \
    python train.py
```

What each flag does:

- `-np 1024` — total process count.
- `--hostfile hosts.txt` — which hosts, how many slots each.
- `--bind-to numa` — pin each process to a NUMA node (prevents the OS from migrating).
- `--map-by ppr:8:node` — processes-per-resource = 8 per node (one per GPU).
- `-x NCCL_DEBUG=INFO` — forward this env var to every spawned process. **Critical** — env vars do not propagate automatically.
- `--mca pml ucx --mca btl ^openib` — force UCX PML, exclude openib BTL (belt-and-braces).

`mpirun` spawns `orted` daemons on each host over SSH (or launcher backend) and the daemons fork the user processes. The handshake uses `mpirun`'s own protocol; PMIx is used for process-management operations.

### srun --mpi=pmix

```bash
srun --mpi=pmix -N 128 --ntasks-per-node=8 \
    --export=ALL,NCCL_DEBUG=INFO,NCCL_IB_HCA=mlx5_0,… \
    python train.py
```

Slurm's native launcher. `--mpi=pmix` tells Slurm to use the PMIx server built into the compute daemon (`slurmstepd`) for process management. No MPI daemons involved — Slurm does the work.

The job's processes still link against MPI (so `MPI_Init` inside the process works), but the launch mechanism is pure Slurm/PMIx.

Advantages over `mpirun` under Slurm: Slurm gets accurate per-process accounting, cgroups, oom-kill, and signal propagation. The mpirun-under-srun composition works but Slurm's visibility is weaker.

In practice: **on Slurm clusters, prefer `srun --mpi=pmix`**. On non-Slurm clusters (bare Kubernetes, custom orchestration), `mpirun` is the default.

### torchrun

```bash
torchrun --nnodes=128 --nproc-per-node=8 \
    --rdzv-backend=c10d --rdzv-endpoint=rank0.host:29500 \
    --rdzv-id=job-12345 \
    train.py
```

PyTorch's launcher. No MPI. Processes rendezvous through a TCP endpoint; `torch.distributed.init_process_group(backend='nccl')` builds the NCCL communicator from that rendezvous.

Advantages:

- No MPI library dependency (your container doesn't need HPC-X).
- Built-in failure recovery via [torchelastic](https://pytorch.org/docs/stable/elastic/run.html) — a crashed rank can be relaunched and the group re-forms.
- Native to PyTorch — one fewer stack to manage.

Trade-offs:

- Not great under traditional HPC schedulers that expect PMIx.
- No MPI available in the user code (fine if your code doesn't use MPI).

**torchrun is the default for Kubernetes-launched PyTorch jobs** (via Kubeflow PyTorch Operator, etc.). On a Slurm HPC cluster, `srun --mpi=pmix` is more idiomatic.

## PMIx — the shared bootstrap API

[PMIx](https://pmix.org/) is a standardised Process Management Interface API that lets a job scheduler (Slurm, PBS, OpenHPC) expose process-management services (job-start, rank-exchange, barrier, publish/lookup) to MPI implementations and other parallel runtimes.

Before PMIx: each MPI had its own `PMI-1` or `PMI-2` client that spoke to a scheduler-specific server. Open MPI on Slurm used a different code path than MPICH on Slurm. Painful.

With PMIx: scheduler and MPI library both speak PMIx. Any PMIx-compliant launcher (Slurm's slurmstepd, Open MPI's orted, PBS's pbs_mom) can launch any PMIx-compliant parallel app.

**PMI-1 / PMI-2 are legacy.** New deployments are PMIx. `srun --mpi=pmix` is the modern invocation; `srun --mpi=pmi2` is legacy.

Why this matters to a NCCL job: NCCL itself doesn't speak PMIx — it uses MPI (via PyTorch's process group) or its own TCP bootstrap. But the launcher path matters when things break. A `srun --mpi=none` run won't give MPI processes their rank/size, and `MPI_Init` inside PyTorch will segfault.

## How NCCL and MPI coexist in one process

Inside a single Python process in an MPI-launched job:

```python
import torch.distributed as dist
# Behind the scenes: dist.init_process_group(backend='nccl')
# - Rank 0 calls ncclGetUniqueId(&id)
# - MPI_Bcast(id) sends id to every rank (uses MPI's point-to-point, which is UCX/libfabric)
# - Every rank calls ncclCommInitRank(&comm, world_size, id, rank)
# - NCCL establishes its own RC QPs (not sharing MPI's)
```

Two libraries, two sets of RC QPs on the same HCA. HCAs handle this fine — QPs are a per-HCA resource shared across libraries. The HCA sees two QP tables (MPI's and NCCL's) and dispatches completions to each.

Operational consequence: a ConnectX-7 HCA has finite QP capacity (hundreds of thousands, but not unlimited). On very large jobs with both MPI and NCCL QPs, you can approach the HCA cache limit. XRC (see `mod-103` Chapter 1) is MPI's answer for QP-reduction; NCCL's answer is channels.

## The three bootstrap stories

Three ways a NCCL communicator can finish init:

### Story 1 — MPI as the bootstrap channel

```python
# Pseudo-code
import torch.distributed as dist
dist.init_process_group(backend='nccl', init_method='env://')
# PyTorch reads MASTER_ADDR / MASTER_PORT from env (set by mpirun / slurm);
# uses torch.distributed's rendezvous backend, not MPI directly, for the UniqueId exchange.
```

Common in practice: the launcher (mpirun / srun / torchrun) sets `MASTER_ADDR` and `MASTER_PORT` env vars; PyTorch's `c10d` rendezvous backend uses TCP on those; NCCL's UniqueId is passed through c10d. MPI is just the launcher; the bootstrap itself is TCP.

### Story 2 — MPI collectives bootstrap the UniqueId

Older / lower-level code may do:

```c
MPI_Init(&argc, &argv);
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);
ncclUniqueId id;
if (rank == 0) ncclGetUniqueId(&id);
MPI_Bcast(&id, sizeof(id), MPI_BYTE, 0, MPI_COMM_WORLD);
ncclCommInitRank(&comm, size, id, rank);
```

MPI does the UniqueId broadcast over its own transport. This is what nccl-tests does ([source](https://github.com/NVIDIA/nccl-tests/blob/master/src/common.cu)).

### Story 3 — no MPI at all

`torchrun` + c10d rendezvous. Processes launched by `torchrun`, discover each other via a rendezvous endpoint (c10d, etcd, redis), exchange UniqueId over TCP, call `ncclCommInitRank`. No MPI library involved.

All three work. The story you're on is determined by the launcher and the framework (PyTorch vs. direct-NCCL code). Know which by reading the launcher command.

## Debugging MPI + NCCL coexistence

### Common failure signatures

**"ssh: connect failed" during mpirun launch** — orted can't start on a host. Check SSH keys, firewall. Not a NCCL issue.

**"PMI_Init failed" / "PMIX ERROR"** — launcher-side. Usually a mismatch between MPI version and Slurm's PMIx version. `srun --mpi=list` enumerates supported MPI plugins; verify your MPI is one of them.

**MPI hangs at `MPI_Init`, never reaches NCCL** — a UCX / libfabric transport issue. Enable `UCX_LOG_LEVEL=info` or `FI_LOG_LEVEL=info`.

**MPI initialises; NCCL hangs at `ncclCommInitRank`** — UniqueId broadcast succeeded (MPI is up) but NCCL's own TCP bootstrap failed. `NCCL_SOCKET_IFNAME` check. Chapter 4 covers.

**NCCL and MPI pick different HCAs** — `NCCL_DEBUG=INFO | grep NIC` shows the NCCL pick; `UCX_LOG_LEVEL=info | grep devices` shows the UCX pick. Align them.

### The env-var propagation gotcha

`mpirun` does not forward environment variables to spawned processes by default. If you export `NCCL_DEBUG=INFO` in your shell and then run `mpirun ./train.py`, the processes do not see `NCCL_DEBUG`.

The fix:

```bash
# Explicitly forward each var
mpirun -x NCCL_DEBUG -x NCCL_IB_HCA -x NCCL_SOCKET_IFNAME -x LD_LIBRARY_PATH ...

# Or forward everything matching a prefix
mpirun -x "NCCL_*" ...   # Open MPI 5+; older versions require individual listing

# Or source a file
mpirun -x LD_LIBRARY_PATH bash -c 'source /opt/nccl-env.sh && exec python train.py'
```

`srun`'s equivalent is `--export=ALL` (default) or `--export=ALL,VAR1=X,VAR2=Y`. torchrun inherits from the parent shell by default.

**Confirm env vars propagated before anything else.** `mpirun -x NCCL_DEBUG=INFO env | grep NCCL` as a smoke test prints the env the spawned processes will see.

## When NCCL and MPI disagree

An under-appreciated failure: MPI's collectives and NCCL's collectives are *separate paths* within the same job. If you call `MPI_Allreduce` on a tensor, it goes through MPI's UCC-backed collective (potentially SHARP-accelerated via UCC + HCOLL). If you call `torch.distributed.all_reduce`, it goes through NCCL. They produce the same result but take different wires.

In a job that uses both — some AI workloads do; e.g., MPI for data-loading coordination and NCCL for gradient sync — you can have MPI collectives engaging SHARP via UCC while NCCL collectives engage SHARP via CollNet, competing for the same SHARP trees. UFM's SHARP AM will serialise allocations but the behaviour under scarcity is: whichever library gets there first.

Resolution: pick one collective library per logical group, and don't mix. `torch.distributed` for ML; MPI for non-ML IPC. If you must use both for collectives, verify SHARP tree accounting under scarcity.

## Summary

- **MPI's job in a NCCL setup** is launch, rank-assignment, env-distribution, and (optionally) UniqueId broadcast. NCCL's job is collectives once ranks are running.
- **Launcher options:** `mpirun` (MPI-native), `srun --mpi=pmix` (Slurm + PMIx; preferred on Slurm), `torchrun` (PyTorch-native; preferred on Kubernetes).
- **MPI implementations:** Open MPI (dominant in NVIDIA AI; HPC-X ships a preconfigured one), MPICH (reference lineage; Intel MPI derived), MVAPICH2 (HPC-center specific, GPUDirect-focused).
- **Open MPI layering:** PML (ucx|cm|ob1) → MTL (ofi|psm2) or BTL (vader|tcp|openib legacy). On modern IB/RoCE: `--mca pml ucx`.
- **PMIx** is the modern bootstrap API; PMI-2 is legacy. `srun --mpi=pmix` is the invocation on Slurm.
- **MPI + NCCL coexist** cleanly in one process — two libraries, two sets of RC QPs on the same HCA — but their HCA/GID/SL config must align or one competes for the other's resources.
- **Env-var propagation** is explicit: `mpirun -x NCCL_*` or `srun --export`; nothing propagates by default on mpirun. Smoke-test with `env | grep NCCL`.
- **Common failures:** PMIx version mismatch (launcher-side), `NCCL_SOCKET_IFNAME` misconfig (bootstrap-side), HCA mis-alignment between MPI and NCCL (co-tenant-side). Chapter 4's triage path applies for NCCL-specific hangs.
- **Don't mix MPI and NCCL collectives for the same data.** They compete for SHARP trees under scarcity.
