# exercise-05: MPI and NCCL Coexistence Drill

**Estimated effort:** 3 hours

## Objective

Successfully launch a multi-node PyTorch distributed job via **three different launchers** — `mpirun` (Open MPI), `srun --mpi=pmix` (Slurm + PMIx), and `torchrun` (PyTorch elastic) — on the same cluster, verify NCCL comes up correctly under each, and document the operational trade-offs you observed.

End state: you can defend a launcher choice to a platform-architect stakeholder with specific evidence (not "I prefer torchrun"), and you know how to debug a launch-time hang in each of the three stacks.

## Prerequisites

- Chapter `06-mpi-and-nccl-coexistence.md`.
- A multi-node cluster with Slurm, SSH, and NCCL-enabled PyTorch available. Minimum: 2 nodes × 2 GPUs. Preferred: 4 nodes × 8 GPUs.
- [nccl-tests](https://github.com/NVIDIA/nccl-tests), Open MPI (HPC-X preferred), PyTorch with torchrun.
- Optional: UCX in verbose mode for the MPI path.

## Problem statement

You have a simple PyTorch distributed workload (a few hundred iterations of AllReduce on a bf16 tensor). You need to run it three ways:

1. `mpirun -np 16 --hostfile hosts ...` — pure Open MPI.
2. `srun --mpi=pmix -N 2 --ntasks-per-node=8 ...` — Slurm + PMIx.
3. `torchrun --nnodes=2 --nproc-per-node=8 ...` — PyTorch elastic.

For each path, you must:

- Produce a working launch command.
- Confirm (via NCCL log) that the collective engages the right transport, right HCA, right algorithm.
- Confirm (via MPI/UCX/launcher log) that bootstrap used the expected path.
- Deliberately induce *one* failure mode per launcher and observe how the debug output differs.
- Record the operational differences that matter for day-to-day use.

## Requirements

Deliver `coexistence-drill.md` with the following sections.

### 1. Three working launches

For each launcher, include:

- **The full launch command** (with env-var export and any `-x` / `--export` flags).
- **The first 50 lines of NCCL log** showing bootstrap and algorithm selection.
- **A one-line `busbw` summary** from the smoke-test iteration.
- **Three env-vars-propagation confirmations** (e.g., `env | grep NCCL` inside a spawned process).

### 2. Launcher-specific debug log

For each launcher, show the bootstrap-side log alongside the NCCL log. Specifically:

- **mpirun:** Open MPI PML / BTL / MTL selection log (`--mca pml_base_verbose 10` or `-mca mpi_show_mca_params=all`).
- **srun --mpi=pmix:** Slurm's PMIx debug (`SLURM_PMIX_DEBUG=1` or `--mpi=pmix_v4 -vv`).
- **torchrun:** c10d rendezvous log (set `LOGLEVEL=INFO` and `TORCH_DISTRIBUTED_DEBUG=INFO`).

Call out the specific line in each log that confirms: (a) process launch succeeded, (b) rank assignment is correct, (c) the NCCL `UniqueId` broadcast completed.

### 3. One induced failure per launcher

Deliberately misconfigure each launcher in a *different* way and capture the diagnostic signature:

- **mpirun:** Omit `-x NCCL_DEBUG` so env doesn't propagate. Observe: the launch succeeds but NCCL log is empty. Fix: add `-x NCCL_DEBUG`.
- **srun --mpi=pmix:** Request `--mpi=pmi2` (legacy) on a PMIx-only build. Observe: fail-fast at launch with a PMI mismatch. Fix: `--mpi=pmix`.
- **torchrun:** Set `--rdzv-endpoint=unreachable-host:29500`. Observe: hang at rendezvous. Fix: correct endpoint.

For each, produce:

- The induced failure's exact output.
- The symptom you would see on an operational dashboard (if any).
- The resolution and the command delta.

### 4. Operational trade-off writeup

A 300-word section comparing the three launchers on these dimensions:

- **Ease of containerisation** — which is easiest to pack into a Docker image?
- **Failure recovery** — which recovers when one rank dies mid-job?
- **Slurm integration** — which gives Slurm the best per-process accounting?
- **Debuggability** — which has the most informative error messages on failure?
- **Existing-workflow friction** — which fits an HPC-centre's workflow? A Kubernetes-centric cloud workflow?

End with a recommendation table: "For $context, use $launcher because $reason."

### 5. HCA / GID alignment check

Prove that NCCL and MPI (under the `mpirun` launch) are picking the *same* HCAs with the *same* GID index and *same* SL. Specifically:

- Run with `NCCL_DEBUG=INFO` + `UCX_LOG_LEVEL=info`.
- Grep the two logs for device enumeration.
- Show that NCCL's picks and UCX's picks agree.
- If they don't, document the gotcha and the fix (align `NCCL_IB_HCA` and `UCX_NET_DEVICES`).

## Starter guidance

- For the Python workload, a minimal nccl-tests-equivalent script is enough:
  ```python
  import os, torch
  import torch.distributed as dist
  dist.init_process_group(backend='nccl', init_method='env://')
  rank = dist.get_rank(); world = dist.get_world_size()
  x = torch.ones(2**20, dtype=torch.bfloat16, device=f'cuda:{rank % torch.cuda.device_count()}')
  for _ in range(100): dist.all_reduce(x)
  torch.cuda.synchronize()
  if rank == 0: print(f'done world={world}')
  dist.destroy_process_group()
  ```
- For `mpirun`, use `--mca pml_base_verbose 10` in your first run to see which PML wins; stabilise on `--mca pml ucx` for the clean run.
- For `srun --mpi=pmix`, the version suffix (`pmix_v4`, `pmix_v5`) depends on Slurm build; `srun --mpi=list` enumerates supported.
- For `torchrun`, `MASTER_ADDR` must be reachable from every node; use the host's data-plane IP, not localhost.
- Keep the induced failures small and reversible. Nothing that leaves the cluster broken for the next person.

## Acceptance criteria

You pass if **all** of:

- [ ] Three working launches, each with command, NCCL log excerpt, busbw summary.
- [ ] Launcher-side debug logs for each path with specific line citations for bootstrap success.
- [ ] One induced failure per launcher, with output, symptom, resolution.
- [ ] 300-word trade-off writeup covering the five dimensions.
- [ ] Recommendation table matching context to launcher.
- [ ] HCA/GID alignment check for the `mpirun` path with explicit evidence of agreement (or a documented mis-alignment and its fix).

## Stretch goals

- **PMIx version matrix.** Document which PMIx version your Slurm was built against (`srun --mpi=list` or `/opt/pmix/bin/pmix_info`), and which versions of Open MPI will link against it without re-build. A one-paragraph writeup saves the next operator a day.
- **Launcher benchmarks.** Measure the launch latency for each launcher: time from `mpirun` / `srun` / `torchrun` invocation to first NCCL AllReduce completing. Table across launchers on the same workload. Does `torchrun` win on small jobs? Does `srun --mpi=pmix` scale best on large?
- **Elastic recovery test.** With `torchrun --max-restarts=3`, kill one worker rank mid-job. Observe c10d rendezvous recovering and the job continuing. Produce a short writeup of the recovery event — what the log looked like, what the job's user-visible state was. Then try the same with `mpirun` (it will not recover; the job dies) and note the operational implication.
- **Mixed NCCL + MPI collectives.** Write a small script that does both `MPI_Allreduce` (via mpi4py) and `torch.distributed.all_reduce` in the same process. Verify both complete. Check `UFM` logs for SHARP tree-allocation events from each library — are they coordinating or competing?
- **Container-based launches.** Package the workload into a container (NVIDIA PyTorch NGC + nccl-tests) and launch it via all three launchers from the container — `enroot` + `pyxis` for Slurm, Docker + torchrun for containers-first, Singularity + mpirun for HPC. Document the container-side friction for each.

## Submission format

Commit to `mod-105/exercise-05/`:

- `coexistence-drill.md` — the main deliverable.
- `launches/` — one subdirectory per launcher with the command script and captured logs.
- `induced-failures/` — the three failure captures.
- `smoke.py` — the minimal PyTorch workload.
- `tradeoff-table.md` — the recommendation table in a standalone file for runbook reuse.
- `pmix-version-notes.md` (stretch).
