# exercise-05: MPI Launcher and Env Plumbing Drill

**Estimated effort:** 2 hours

## Objective

Produce the canonical cluster-wide environment-plumbing checklist and prove, with a scripted drill, that it is correct. Given a Slurm or Kubernetes cluster, show that NCCL picks up the fabric NICs, PMIx bootstraps cleanly, and the per-rank environment variables carry the right values for the Chapter 6 catalogue. Then deliberately break one variable at a time and confirm the symptom matches the catalogue — the "fingerprints" that let an on-call engineer debug a cold incident.

This exercise is the one you keep as a durable artefact. The checklist becomes the first thing the `ai-infra-ml-platform` peer references when a researcher reports a slow collective.

## Prerequisites

- Chapter `06-mpi-launchers-and-env-plumbing.md` — the variable catalogue.
- Either exercise-02 (Slurm + pyxis + enroot) OR exercise-03 and exercise-04 (Kubernetes + Network Operator + MPIJob) complete.
- A functioning two-node (or more) RDMA-attached environment.
- An MPI-capable image.

## Problem statement

### The deliverable mental model

You are producing the artefact a new on-call engineer would reach for at 3 am. It has three parts: a reference-correct env-variable list, a one-command smoke test, and a fingerprint table mapping variable corruption → observable symptom.

### Deliverables

Commit to `exercise-05/` in your paired solutions repo:

- `env-checklist.md` — the canonical env-variable checklist for your cluster.
- `smoke-test/` — the one-command two-rank NCCL hello-world script (Slurm or Kubernetes variant).
- `baseline-trace.md` — the captured `NCCL_DEBUG=INFO` + PMIx + UCX trace from a **good** run, with annotations.
- `fingerprint-table.md` — the deliberate-break results.
- `wrapper.sh` or equivalent — a reusable script that sets the right env for any downstream job.

## Requirements

### 1. The canonical env checklist

Populate the Chapter 6 variable-catalogue table **for your cluster**. For each variable, record:

- Variable name.
- Canonical value (for your fabric substrate — IB vs RoCEv2, rail count, HCA naming).
- Owner (cluster default, image default, operator injection, job env).
- Verification command: how do you check, at runtime, that the value is set and consumed correctly?

Target at least these variables:

- `NCCL_SOCKET_IFNAME`, `NCCL_IB_HCA`, `NCCL_IB_GID_INDEX` (RoCE only), `NCCL_IB_TC`, `NCCL_IB_SL` (IB only), `NCCL_TOPO_FILE`, `NCCL_DEBUG`.
- `UCX_NET_DEVICES`, `UCX_TLS`, `UCX_IB_GID_INDEX` (RoCE only), `UCX_IB_PKEY` (IB), `UCX_IB_TRAFFIC_CLASS`.
- `OMPI_MCA_pml`, `OMPI_MCA_btl`, `OMPI_MCA_osc`, `OMPI_MCA_mpi_warn_on_fork`.
- `PMIX_SERVER_URI` (verification only; set by launcher).
- `CUDA_VISIBLE_DEVICES` (verification only; set by launcher).

### 2. One-command smoke test

`smoke-test/run.sh` — a single script that:

- Runs the two-rank NCCL hello-world from Chapter 6.
- Captures `NCCL_DEBUG=INFO` output.
- Captures `UCX_LOG_LEVEL=info` output (via `UCX_LOG_LEVEL=info` + log collection).
- Captures `ibv_devinfo` + `rdma link show` output from inside each rank.
- Returns exit code 0 only if:
  - AllReduce value is correct on both ranks.
  - `NCCL_DEBUG` output contains `NET/IB`.
  - Wall-clock runtime < 30 s.

The script must be runnable by someone else on the same cluster with zero manual steps. "Zero manual steps" means: no commenting out of placeholders, no "set your path here first."

### 3. Baseline trace

Run `smoke-test/run.sh` once; capture its output verbatim; save as `baseline-trace.md`. Annotate:

- The NCCL init block — point out the `NET/IB Dev <HCA>` line and the HCA list order.
- The UCX init — point out the `UCX_NET_DEVICES` effect.
- PMIx — rank, size, server URI.
- Timings.

This baseline is what future runs are compared against.

### 4. Fingerprint table (the deliberate-break drill)

For each row below, modify `smoke-test/run.sh` (or a copy) to deliberately break one variable, re-run, and record the symptom. Produce the table in `fingerprint-table.md`:

| # | Broken variable | How you broke it | NCCL log fingerprint | UCX log fingerprint | End-user symptom | Diagnosis command |
|---|-----------------|------------------|----------------------|---------------------|------------------|-------------------|
| 1 | `NCCL_IB_HCA` | unset entirely | | | | |
| 2 | `NCCL_SOCKET_IFNAME` | includes `eth0` | | | | |
| 3 | `NCCL_IB_GID_INDEX` (RoCE) | set to the RoCEv1 index | | | | |
| 4 | `UCX_NET_DEVICES` | names a non-existent device | | | | |
| 5 | `OMPI_MCA_pml` | set to `ob1` (forces non-UCX) | | | | |
| 6 | `NCCL_TOPO_FILE` | set to a non-existent path | | | | |
| 7 | `NCCL_IB_TC` | set to a value the fabric does not honour (e.g., 0) | | | | |

If a row is infeasible to break safely in your environment (e.g., the fabric does not honour TC the way row 7 suggests), note that in-line and skip it — but at least five rows must have actual captured output.

### 5. Reusable wrapper

`wrapper.sh` — a shell script that, when `source`d or executed before a user command, sets the canonical env from the checklist. It must:

- Be idempotent.
- Not override existing variables (so a user can locally override during debugging).
- Emit a warning (to stderr) if any variable in the checklist is unset after wrapper execution.
- Be portable to both the Slurm job and the Kubernetes pod (via a mode flag or env detection).

Example invocation from a user's job script:

```
source /opt/platform/wrapper.sh --mode=slurm --rail-count=4 --fabric=ib
srun --mpi=pmix -N 16 -n 128 python train.py
```

## Starter guidance

- **One variable at a time.** The whole point of the fingerprint table is to isolate one failure mode per row. Setting two wrong variables simultaneously produces a conflated symptom.
- **Capture full output, then grep.** Save the complete log; annotate with pointers. Future you (or the on-call engineer) will want more than the single line you thought mattered.
- **Owner conflicts matter.** If `NCCL_IB_HCA` is set by both the GPU Operator (default `mlx5_0:1,mlx5_1:1,...`) and by the job env (`mlx5_0:1`), the last-writer wins and the job runs single-rail. Document the owner for each variable, and when running the drill confirm by shutting down each possible override independently.
- **`NCCL_DEBUG=INFO` is noisy.** Grep for `NET/`, `Ring`, `Tree`, `Channel`, and `Init COMPLETE` to find the useful 20 lines.
- **Keep the wrapper pure.** No special-case logic for specific users or framework versions. The wrapper is a dumb "set these variables"; policy exceptions belong in the training job's own env, not the wrapper.
- **Sanity-check the fabric before blaming env.** If the fabric itself is broken (bad optic, PFC storm from another job), the fingerprint-table output will be chaotic and won't match the catalogue. Run `ib_write_bw` outside NCCL before starting; confirm clean baseline.

## Acceptance criteria

You pass if `exercise-05/` contains:

- [ ] `env-checklist.md` with every variable from the Chapter 6 catalogue populated for this cluster — value, owner, verification command.
- [ ] `smoke-test/run.sh` — one-command two-rank NCCL hello-world; exit code encodes pass/fail; captures the required traces.
- [ ] `baseline-trace.md` — annotated captured good run.
- [ ] `fingerprint-table.md` — at least five rows with real captured output (not "would show X" placeholders).
- [ ] `wrapper.sh` — reusable env-setup; idempotent; warns on missing.
- [ ] Variable owner conflicts documented; the drill was run with override-source isolation.
- [ ] Any factual claim about variable behaviour that cannot be verified against NCCL / UCX / OpenMPI / PMIx docs is marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Multi-rail binding drill.** With 4 rails per node, test rank-to-rail affinity. Compare `mpirun -np 8 --map-by numa` vs. `--map-by core` vs. no-binding; measure p99 collective latency under each. Produce a short memo recommending the binding for the cluster.
- **GPUDirect regression test.** Toggle `NCCL_NET_GDR_LEVEL` between 0 and 5; measure p99 AllReduce latency delta. Add the result to `fingerprint-table.md` as an educational row.
- **PMIx version matrix.** Build three images against three different PMIx minor versions and attempt to run each under the cluster's `srun --mpi=pmix`. Document the version-skew behaviour — some fail, some warn, some run silently degraded.
- **Golden-image enforcement webhook.** Write an admission policy that rejects any Kubernetes Pod (or MPIJob worker spec) that does not have the canonical `NCCL_*` + `UCX_*` env vars set. This makes the wrapper mandatory rather than advisory.

## Submission format

Commit to your paired solutions repo as `mod-111/exercise-05/`:

- `env-checklist.md`
- `smoke-test/run.sh` (+ any helpers)
- `baseline-trace.md`
- `fingerprint-table.md`
- `wrapper.sh`
- Optional: `stretch/`
