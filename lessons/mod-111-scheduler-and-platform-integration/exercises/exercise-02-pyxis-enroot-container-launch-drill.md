# exercise-02: Pyxis / Enroot Container Launch Drill

**Estimated effort:** 2 hours

## Objective

Stand up pyxis + enroot on a Slurm cluster (or a small 2-node simulator), launch a containerised MPI hello-world through `srun --container-image=... --mpi=pmix`, and prove the container has the GPUs, HCAs, and PMIx bootstrap it needs. Produce the image-distribution-plan document covering how a 14 GB training image gets to 128 nodes without melting a registry.

This exercise is the practical complement to Chapter 2. You will have a reusable container-launch pattern you can hand to any training job on the cluster, and a documented plan for the image distribution side of production launches.

## Prerequisites

- Chapter `02-pyxis-enroot-and-container-launch.md`.
- Chapter `01-topology-aware-slurm.md` — PMIx baseline.
- Chapter `06-mpi-launchers-and-env-plumbing.md` — the two-rank NCCL hello-world (runs inside this exercise).
- Access to at least 2 Slurm-managed GPU nodes with ConnectX-series (or BlueField) HCAs, pyxis + enroot installed, and the NVIDIA Container Toolkit configured. A single-node setup is acceptable; the PMIx-across-nodes story is lesser in that case.
- An OCI-compatible image accessible from the cluster: either a public image (e.g., `nvcr.io/nvidia/pytorch:24.07-py3`) or a pre-pulled local `.sqsh`.

## Problem statement

### Scenario

A researcher has asked you (the network engineer) to confirm the cluster is ready to accept containerised distributed-training submissions. They expect to submit `sbatch` jobs that specify a container image and expect:

- GPUs and HCAs visible inside the container.
- PMIx bootstrap working across nodes.
- NCCL picking up the fabric NICs (not TCP fallback).
- Launch latency measured in seconds, not minutes, for pre-staged images.

### Deliverables

Commit to `exercise-02/` in your paired solutions repo:

- `sbatch/launch.slurm` — a reference `sbatch` script using pyxis for container launch and running the two-rank NCCL hello-world.
- `test-output.md` — the captured output from running the launch script: `enroot version`, `nvidia-smi` inside container, `ibv_devinfo` inside container, `NCCL_DEBUG=INFO` trace, final hello-world value.
- `distribution-plan.md` — image-distribution plan document (described below).
- `pyxis.conf` + `enroot.conf` (or their site-specific overrides) — the configuration you recommend.
- `failure-modes.md` — a short runbook of failure modes you hit (or were close to hitting) and how you resolved them.

## Requirements

### 1. A working `srun` + container + PMIx launch

The reference `sbatch` script must:

- Request at least 2 nodes, 1 task per node (or 2 tasks per node if single-node setup).
- Use `--mpi=pmix` (preferred) or `--mpi=pmi2` (with justification).
- Pass `--container-image=<spec>` to pyxis — either a local `.sqsh` path or a registry URL.
- Bind-mount at least `/home/$USER:/workspace` (or equivalent) so test code is accessible.
- Run the two-rank NCCL hello-world from Chapter 6.

The script must complete successfully with:

- `NCCL_DEBUG=INFO` output including `NET/IB` (not `NET/Socket`).
- Correct AllReduce value on both ranks (`rank=0 value=2.0`, etc.).
- Wall-clock launch-to-result < 30 s for a pre-staged `.sqsh` on both nodes.

### 2. Verification trace

`test-output.md` must contain the captured text of each check below, with annotations explaining what the output proves:

1. `enroot version` — the installed runtime version.
2. Pyxis plugin loaded — `grep -i pyxis /var/log/slurm/*` or `scontrol show config | grep -i plugstack` output.
3. `nvidia-smi` inside the container — all GPUs visible.
4. `ibv_devinfo` inside the container — HCAs ACTIVE, correct `max_mtu`, correct GUID.
5. `ls /dev/infiniband` inside the container — char devices present.
6. `echo $PMIX_SERVER_URI` inside each container — set, non-empty, matches the slurmstepd-hosted socket.
7. NCCL init trace — annotated to point out the `NET/IB` line and the HCA list.
8. Timings — `date` at launch start and at completion; wall-clock calculation.

### 3. Image distribution plan

`distribution-plan.md` must cover:

- **Target scale.** State the planned scale (e.g., 128 nodes) — this exercise's deliverable is the plan, not actually running at scale.
- **Mechanism choice.** Pick one of the Chapter 2 strategies (local sqsh on every node, parallel-filesystem sqsh, local registry cache, direct pull) and justify. If the choice is site-dependent (e.g., constrained by what parallel filesystem exists), say so.
- **Staging workflow.** Who runs `enroot import`? On which node(s)? What triggers it? How often? Cover the rollout of a new image version end to end.
- **Verification.** How do you know every node has the correct `.sqsh` before a job is submitted (if that is your strategy)?
- **Garbage collection.** Old `.sqsh` versions accumulate; what is the retention policy?
- **Failure modes.** What happens if a node is down during a staging run? What happens if the registry is unreachable?

### 4. Pyxis / enroot configuration review

`pyxis.conf` + `enroot.conf` must reflect **production-ready** choices:

- `container_scratch_dir` — pointing at tmpfs or high-speed local storage.
- `container_image_default_path` — if used, which directory and why.
- `execute_entrypoint` — off (Slurm supplies the command).
- Enroot `ENROOT_ROOTFS_WRITABLE` — default off.
- Enroot hook configuration — NVIDIA container toolkit hook present.
- Document each deviation from the defaults with a one-line reason.

### 5. Failure-modes runbook

Walk the Chapter 2 debugging ladder. For each of the five rungs, include:

- The symptom you would see.
- The command to diagnose.
- The fix.

Even if you did not actually hit all five during the exercise, the runbook must be testable — someone else following it on a fresh cluster should be able to debug these.

## Starter guidance

- **Pre-pull the image before trying `srun --container-image=`.** The first registry pull at 4 KB/s will teach you nothing about pyxis; diagnose that separately. `enroot import docker://nvcr.io/...` first, then run `enroot start` to validate the image outside Slurm, then introduce Slurm.
- **PMIx version mismatch is the #1 failure in containers.** Before anything else, in the chosen image: `ldconfig -p | grep pmix` and `cat /opt/hpcx/pmix/include/pmix_version.h` (or wherever it lives). Compare with `srun --mpi=list` on the cluster. If versions do not match in major.minor, either rebuild the image or pick a different image.
- **The two-node setup is the minimum.** A single-node PMIx test does not exercise the cross-node fence operation; passes there do not generalise. Use 2 nodes even if trivially.
- **`NCCL_DEBUG=INFO` is your friend.** Set it; collect the first 100 lines of output; `grep NET/`. One line tells you whether NCCL picked the fabric.
- **Keep the container minimal for this exercise.** Use the stock `nvcr.io/nvidia/pytorch` image; do not layer in custom packages. Save custom-image work for the next exercise.
- **Distribution plan is an *engineering* document, not a theoretical one.** Pick the strategy that matches the cluster you actually have (or will have). Cite the parallel filesystem by name; cite the registry by product.

## Acceptance criteria

You pass if `exercise-02/` contains:

- [ ] `sbatch/launch.slurm` — a working reference launch script.
- [ ] `test-output.md` — the full eight-check verification trace with annotations.
- [ ] `distribution-plan.md` — scale target, mechanism choice + justification, staging workflow, verification, GC, failure modes.
- [ ] `pyxis.conf` + `enroot.conf` with each production-oriented deviation from default documented.
- [ ] `failure-modes.md` — five-rung debugging runbook.
- [ ] Verified: `NCCL_DEBUG=INFO` shows `NET/IB`, AllReduce value is correct, wall-clock launch < 30 s with pre-staged image.
- [ ] If any factual claim cannot be verified from NVIDIA / SchedMD / pyxis repo docs, it is marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Image-build pipeline.** Build a custom image on top of the baseline, pin a Python package, re-run the drill. Document the PMIx-version-matching step in the Dockerfile / enroot config.
- **`--container-save` forensics.** Deliberately break something (remove a file) in the container at runtime, use `--container-save` to snapshot, import the snapshot into a dev environment, root-cause. Produces a forensics runbook addendum.
- **Scale test to 32 nodes.** If you have the cluster, run the hello-world at 32-node scale and measure the launch-time distribution (p50 / p95 / p99). Attach the measurement to the distribution plan.
- **Rootless-with-user-remap drill.** Launch the same container with `--container-remap-root`. Document which host paths the containerised root can and cannot touch under your enroot config. Add this as a security section to the distribution plan.

## Submission format

Commit to your paired solutions repo as `mod-111/exercise-02/`:

- `sbatch/launch.slurm`
- `test-output.md`
- `distribution-plan.md`
- `pyxis.conf`, `enroot.conf`
- `failure-modes.md`
- Optional: `stretch/`
