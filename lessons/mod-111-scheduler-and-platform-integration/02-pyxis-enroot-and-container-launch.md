# Container Launch Under Slurm — Pyxis, Enroot, and the PMIx Boundary

The training image is 14 GB. The scheduler just allocated 128 nodes. If each node pulls that image from a registry at launch, the registry melts, launch latency blows up, and the GPUs sit idle burning money. Even if the image is already on each node, the question remains: *how* does the container get the PMIx bootstrap, the InfiniBand devices, the correct GPU allocation, and the right rootfs — without wrapping every `srun` in a 40-line Docker invocation?

NVIDIA's answer, adopted across most HPC + AI shops that run Slurm, is **pyxis + enroot**. Enroot is a user-space container runtime optimised for the "unprivileged, HPC-shaped, GPU-present" case; pyxis is the Slurm SPANK plugin that teaches `srun` and `sbatch` to drive enroot. This chapter is about the two of them as a pair — what each owns, how PMIx threads through, and the production rollout discipline that keeps 4k-GPU jobs launching in seconds, not minutes.

Primary references:

- NVIDIA pyxis — [github.com/NVIDIA/pyxis](https://github.com/NVIDIA/pyxis). Slurm SPANK plugin for container launch.
- NVIDIA enroot — [github.com/NVIDIA/enroot](https://github.com/NVIDIA/enroot). The runtime under pyxis.
- NVIDIA enroot user guide — see the repo `doc/` tree.
- SchedMD, *SPANK — Slurm Plug-in Architecture for Node and job Kontrol* — [slurm.schedmd.com/spank.html](https://slurm.schedmd.com/spank.html).
- NVIDIA Container Toolkit (nvidia-container-cli) — [github.com/NVIDIA/nvidia-container-toolkit](https://github.com/NVIDIA/nvidia-container-toolkit).
- OCI Runtime Specification — [github.com/opencontainers/runtime-spec](https://github.com/opencontainers/runtime-spec).
- OpenPMIx — [github.com/openpmix/openpmix](https://github.com/openpmix/openpmix). PMIx client/server, as covered in Chapter 1.

## What enroot is — the runtime

Enroot is a **rootless** container runtime with three properties that matter in AI-fabric context:

1. **Unprivileged**. A user can import and run an image without root; container users map to the invoking user via user-namespace tricks. No docker daemon, no setuid.
2. **No overlay filesystem by default**. The image is a plain directory tree (the "sqsh" format is a compressed-read-only variant). Mounts are bind mounts. No overlayfs CoW layer between the image and the running process — fewer moving parts, less kernel surface, lower latency on launch.
3. **GPU / NIC pass-through via nvidia-container-cli**. The NVIDIA Container Toolkit's `nvidia-container-cli` injects `/dev/nvidia*`, `/dev/infiniband/*`, and the user-space driver libraries into the container; enroot calls it as a hook.

Workflow at the user level:

```
# Import an image (Docker registry format works):
enroot import docker://nvcr.io/nvidia/pytorch:24.07-py3
# Produces: nvidia+pytorch+24.07-py3.sqsh

# Create a container rootfs from the sqsh:
enroot create --name pt nvidia+pytorch+24.07-py3.sqsh

# Enter it (as the invoking user, no docker socket in sight):
enroot start pt bash
```

The `.sqsh` file is the production distribution unit: squashfs-compressed, reproducible, and content-addressable. One copy per node (typically on a local tmpfs or NVMe scratch) plus one copy on shared storage for the authoritative version.

## What pyxis is — the glue

Pyxis is a SPANK plugin loaded by `slurmstepd` on every node. It teaches `srun` / `sbatch` to understand container flags and drives enroot before the user command runs. The canonical flags:

```
--container-image=<spec>       # OCI registry URL or path to a .sqsh file
--container-name=<name>        # Reuse a pre-imported container by name
--container-mounts=<src:dst>   # Bind mounts into the container
--container-workdir=<path>     # Working directory inside the container
--container-remap-root         # Run as root inside the container (NB: still unprivileged outside)
--container-writable           # Make the rootfs writable (disables sqsh shortcut)
--container-save=<path>        # Snapshot after the job for forensics or image build
```

Typical production-shape invocation under Slurm:

```
srun \
  --mpi=pmix \
  --ntasks-per-node=8 \
  --container-image=/mnt/sqsh/nvcr.io/nvidia/pytorch_24.07-py3.sqsh \
  --container-mounts=/data:/data,/home:/home \
  --container-workdir=/workspace \
  python train.py
```

What pyxis does on each node at launch:

1. Resolves the image (import from registry if not already a `.sqsh`; otherwise mount the local sqsh).
2. Calls enroot to build the container rootfs on tmpfs.
3. Runs the NVIDIA Container Toolkit hook to inject GPU + InfiniBand devices and user-space libraries into the rootfs.
4. Sets up PMIx so the containerised task can bootstrap MPI (see next section).
5. Execs the user command inside the container with the correct cgroup, ulimit, and user namespace.

Pyxis respects Slurm's placement — topology-aware selection (Chapter 1) has already chosen the nodes; pyxis just prepares each one. Placement and container launch are **independent** stages.

## The PMIx boundary through a container

MPI tasks inside the container must find the PMIx server running on the host. Slurm sets `PMIX_SERVER_URI` (plus a couple of companion variables) in the task environment; the containerised MPI binary reads this and talks to the host's slurmstepd PMIx server over a unix socket that pyxis bind-mounts in.

Three things have to line up:

1. **The environment variables cross the boundary.** Slurm propagates `PMIX_*` to the task env; pyxis does not strip them.
2. **The unix socket is reachable.** Pyxis bind-mounts `/var/spool/slurmd/<step-dir>` (or the equivalent for your `SlurmdSpoolDir`) into the container at the same path, so the containerised process can find the PMIx server socket by the path in `PMIX_SERVER_URI`.
3. **PMIx client in the container is compatible with the PMIx server on the host.** PMIx aims for cross-version compatibility within a major release, but version skew between the client the MPI binary links against and the server slurmstepd runs is the first thing to check when `srun --mpi=pmix` hangs inside a container.

The practical implication: **bake PMIx into the image**. NVIDIA NGC PyTorch and HPC-X images do this; a custom image that strips the `/opt/hpcx` tree or rebuilds OpenMPI without `--with-pmix` will launch fine *outside* Slurm and fail mysteriously *inside*.

## Getting the fabric NIC and GPU visible inside the container

The nvidia-container-toolkit hook handles both. Its config (`/etc/nvidia-container-runtime/config.toml`) controls what is injected; the defaults for a GPU + IB host inject:

- `/dev/nvidia*` character devices (GPUs).
- `/dev/nvidia-uvm`, `/dev/nvidia-uvm-tools`.
- `/dev/infiniband/*` character devices (HCAs, `rdma_cm`, `umad`).
- The RDMA core user-space libs (`libibverbs`, `librdmacm`, provider libs such as `libmlx5`).
- The CUDA driver user-space libs (`libcuda.so.<ver>`).
- `nvidia-smi`, `nvidia-persistenced` control sockets if present.

For RDMA to work, `--container-remap-root` is *not* required, but **the user inside the container must be a member of a group that has RW access to `/dev/infiniband/*`**. Enroot configs map GIDs explicitly; the typical host configuration gives the `rdma` group access to the IB char devs and the running user is already in it.

What the hook does **not** inject by default:

- NUMA-pinning helpers (`numactl`, `hwloc`) — bake those into the image.
- UCX itself — part of the MPI stack you bake in.
- A topology file (`NCCL_TOPO_FILE`) — see Chapter 6; this is passed via env, not injected.

## The image-distribution problem — pulling on 4,096 GPUs

Pulling a 14 GB image to 512 hosts from one registry at job launch is a self-inflicted outage. Four distribution strategies, best to worst:

1. **Local sqsh on every node.** A nightly / per-release job pre-pulls the image and `enroot export`s a `.sqsh` to `/opt/images/` on every node. `srun --container-image=/opt/images/pt-24.07.sqsh` is then a filesystem reference, not a registry pull. Launch time: seconds.
2. **Shared parallel filesystem sqsh.** The sqsh lives on Lustre / GPFS / Weka. Every node reads from the same object; most parallel filesystems handle fan-in reads of a shared file gracefully. Launch time: seconds for the first node, slightly more for the last.
3. **Pull-through registry cache.** Put a local registry (Harbor, a registry mirror) on-cluster. Nodes pull from the cache. The first pull warms the cache; subsequent nodes get a LAN pull. Acceptable for interactive / dev; marginal for 4k-GPU production launches.
4. **Direct registry pull from every node.** Only acceptable for small clusters or interactive work. 1k+ nodes pulling the same image from an external registry simultaneously is a common cause of registry rate-limiting and launch-time variance.

Production rule: **images are a release artefact, pre-staged, versioned, and rotated like any other binary deployment.** `enroot import` runs out-of-band; `enroot create` runs at job-launch.

## Configuration files you should know

On the Slurm side, `plugstack.conf` loads pyxis:

```
# /etc/slurm/plugstack.conf
optional /usr/lib64/slurm/spank_pyxis.so
```

Pyxis options can be set there or in `/etc/pyxis/pyxis.conf`. The ones worth tuning:

- `container_image_default_path` — directory to search for `.sqsh` files when `--container-image` is a bare name.
- `container_scratch_dir` — where enroot stages the rootfs. Point at tmpfs for speed.
- `container_save_default_path` — where `--container-save` lands snapshots.
- `execute_entrypoint` — whether to honour the image ENTRYPOINT (usually off; Slurm supplies the command).

On the enroot side, `/etc/enroot/enroot.conf`:

- `ENROOT_RUNTIME_PATH` — per-user runtime directory; usually `${XDG_RUNTIME_DIR}/enroot`.
- `ENROOT_CACHE_PATH` — where imports land.
- `ENROOT_ROOTFS_WRITABLE` — default writability.
- Hook configs (`/etc/enroot/hooks.d/`) — where the NVIDIA toolkit hook lives.

## Debugging a failing container launch

The hierarchy when `srun --container-image=... --mpi=pmix` fails:

1. **Does enroot alone work?** `enroot start <name> bash` on the compute node. If no, the image is bad or the hook is misconfigured. Fix on one node before you run under Slurm.
2. **Do GPUs and HCAs show up inside?** Inside the container: `nvidia-smi` (GPUs), `ibv_devinfo` or `rdma link show` (HCAs), `ls /dev/infiniband`. Any blank output means the toolkit hook is not injecting what you expect.
3. **Does PMIx see the server?** Inside the container: `echo $PMIX_SERVER_URI`; try `pmix_test` or run a trivial MPI hello-world. A blank URI means pyxis is not propagating the env or Slurm is not configured for PMIx.
4. **Does the containerised MPI binary link against the right PMIx?** `ompi_info -c | grep -i pmix` for Open MPI inside the container. Version mismatch against the host's `srun --mpi=list` is the typical culprit.
5. **Does NCCL pick up the NICs?** `NCCL_DEBUG=INFO` on a small AllReduce. Chapter 6 covers the env plumbing.

## Security and tenant posture

Pyxis / enroot run as the invoking user. There is no privileged daemon equivalent to `dockerd`. That is the main security advantage over classical Docker + Slurm integrations: a compromised image cannot escalate past the user's privileges.

Caveats to be explicit about in the design review:

- **`--container-remap-root`** gives root *inside* the container. User namespaces still contain it, but anything the image writes to a bind-mounted host path writes as the invoking user outside — think about which host paths you mount in.
- **Mounting `/`**: do not. `--container-mounts=/:/` is a straight shot to privilege confusion.
- **Writable rootfs**: default to read-only `.sqsh`; only enable `--container-writable` for interactive dev.
- **`/dev/infiniband` exposure**: the NIC is shared; pKey / VRF-level isolation (see `mod-110`) is what prevents a tenant's containerised RDMA job from reaching another tenant. The container itself does not isolate; the fabric does.

## Summary

- Enroot is a rootless, hook-based container runtime; pyxis is the Slurm SPANK plugin that teaches `srun` to drive it via `--container-image` / `--container-mounts` / friends.
- Placement (Chapter 1) is unaffected by containers; pyxis only prepares each allocated node.
- PMIx crosses the container boundary via env variables plus a host bind-mounted socket — the MPI binary in the image must link against a compatible PMIx client.
- The NVIDIA Container Toolkit hook injects `/dev/nvidia*`, `/dev/infiniband/*`, and user-space libraries; it does not inject topology config or NUMA tooling — bake those in.
- Image distribution is the launch-time hot path; pre-staged `.sqsh` files on every node is the production default. Direct registry pulls at 1k-node scale do not work.
- Debug ladder: enroot alone → GPUs + HCAs visible → PMIx URI set → MPI PMIx version match → NCCL `NCCL_DEBUG=INFO`.
