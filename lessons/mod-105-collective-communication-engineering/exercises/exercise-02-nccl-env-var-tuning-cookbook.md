# exercise-02: NCCL Env-Var Tuning Cookbook

**Estimated effort:** 3 hours

## Objective

Author a **production-quality NCCL env-var configuration** for a specific cluster, following the discipline in Chapter 3 — every variable justified in a comment, base + overlay structure, pinned version, regression-guard procedure. Then audit a provided "bad" config and refactor it to the standard.

This is what "tuning survives operator turnover" looks like in practice. The deliverable is a config file a colleague six months from now can read, understand, and change without breaking.

## Prerequisites

- Chapter `03-nccl-tuning-env-vars.md`.
- [NCCL environment variables](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html).
- Access to a real cluster's `NCCL_DEBUG=INFO` output or a published reference.

## Problem statement

Your cluster — **64 nodes × 8× H100 HGX, ConnectX-7 NDR (one per GPU), Quantum-2 switches, UFM enterprise, SHARP enabled** — currently has the following NCCL env baseline that you inherited from the previous ops team. Three issues: nobody can explain half the variables, the file is one monolithic block with no workload separation, and there is no version pin or change procedure.

### The inherited config (what you got)

```bash
# nccl.sh
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=ALL
export NCCL_IB_HCA=mlx5
export NCCL_IB_GID_INDEX=3
export NCCL_IB_TIMEOUT=28
export NCCL_IB_RETRY_CNT=15
export NCCL_IB_DISABLE=0
export NCCL_P2P_DISABLE=0
export NCCL_SOCKET_IFNAME=eth
export NCCL_ALGO=Ring
export NCCL_PROTO=Simple
export NCCL_NET_GDR_LEVEL=5
export NCCL_BUFFSIZE=16777216
export NCCL_MIN_NCHANNELS=4
export NCCL_MAX_NCHANNELS=32
export NCCL_COLLNET_ENABLE=1
export NCCL_NVLS_ENABLE=1
export NCCL_IB_TC=96
export NCCL_IB_SL=3
export NCCL_IGNORE_CPU_AFFINITY=1
export NCCL_ASYNC_ERROR_HANDLING=1
export NCCL_LAUNCH_MODE=GROUP
export NCCL_CROSS_NIC=1
```

Deliver a refactored config and a change-procedure document.

## Requirements

Deliver the following in your paired solutions repo:

### 1. Audit of the inherited config

A section `audit.md` that for **every** env var in the inherited config answers:

- **What it does.** One sentence citing the NCCL docs.
- **Is the value correct for this cluster?** Yes / no / unknown-without-measurement.
- **If incorrect:** what is the right value and why.
- **If correct but not needed:** can it be removed (because the default is already right)?

Expected number of "remove / fix" calls: at least 6. The inherited config has several anti-patterns the chapter warns about (`NCCL_IB_DISABLE=0` is a no-op; `NCCL_ALGO=Ring` globally disables NVLS; `NCCL_PROTO=Simple` disables LL/LL128; `NCCL_DEBUG_SUBSYS=ALL` is loud; `NCCL_IB_TIMEOUT=28` + `NCCL_IB_RETRY_CNT=15` masks fabric faults).

### 2. Refactored baseline

A file `nccl-env-baseline.sh` (shell-sourceable) with:

- **Header comment:** cluster identification, NCCL version pin, last-qualified date, change procedure link.
- **Section comment per tier:** Tier 1 (every job), Tier 2 (topology), Tier 3 (workload defaults).
- **Per-variable comment:** what it does, why this value, link to runbook or ticket if applicable.
- **Only the variables that are actually needed.** Remove no-ops and anti-patterns.

### 3. Workload overlays

Three overlay files that source the baseline and add workload-specific overrides:

- `nccl-env-training-llm.sh` — LLM data-parallel AllReduce heavy. May enable CollNet with SHARP; may tune channel count.
- `nccl-env-inference-vllm.sh` — small-message AllReduce (TP=8). May prefer Tree, tune for latency.
- `nccl-env-moe.sh` — AllToAll heavy. Higher channel count.

Each overlay has its own header comment explaining why it differs from the baseline.

### 4. Change procedure

A `change-procedure.md` that documents:

- Who reviews changes (named roles).
- What regression test must pass (point to Exercise 06's sweep).
- What criteria abort a rollout (>5 % busbw regression at any size in any collective).
- Rollback steps if a change is bad in production.

### 5. Smoke-test script

A `smoke.sh` that: sources the baseline + a chosen overlay, runs `nccl-tests all_reduce_perf` with a small sweep, compares `busbw` against an expected-value file, exits non-zero on regression. Short (≤40 lines).

## Starter guidance

- Read Chapter 3's "worked production env" at the end; your baseline will look similar in structure.
- `NCCL_DEBUG_SUBSYS=ALL` is overwhelming in prod; `INIT,GRAPH,TUNING,NET` is a sensible default.
- `NCCL_IB_HCA=mlx5` is a prefix match that works but is lazy; prefer explicit `mlx5_0:1,mlx5_1:1,...` or `==mlx5_0:1,...` for grep-ability.
- `NCCL_ALGO` and `NCCL_PROTO` — do *not* force values in the baseline unless you have measured justification. The default (NCCL picks) is almost always right. If the inherited config has them set, challenge them.
- `NCCL_IB_TIMEOUT` and `NCCL_IB_RETRY_CNT` — the inherited values are inflated. Chapter 3 calls this out as an anti-pattern (hiding fabric problems). Suggest default values and document the rationale for not bumping them.
- `NCCL_NET_GDR_LEVEL=5` — that's the numeric form of `SYS`. Prefer the symbolic form (e.g., `PHB`) for readability.
- `NCCL_IB_TC=96` means DSCP 24 on RoCEv2. On IB-native, the SL (Service Level) matters more. Challenge whether TC makes sense here.
- `NCCL_IGNORE_CPU_AFFINITY=1` is suspicious in a default; typically you want CPU affinity *respected*. Audit why it's set.
- Use the NCCL source and docs for any env var whose purpose is unclear; cite the authoritative source.

## Acceptance criteria

You pass if **all** of:

- [ ] `audit.md` has one entry per inherited variable, with a verdict.
- [ ] At least 6 inherited variables are flagged as remove / fix with justification.
- [ ] `nccl-env-baseline.sh` has a complete header (cluster, version, date, procedure link).
- [ ] Every variable in baseline has a comment above it stating why.
- [ ] Baseline respects the Tier 1 / Tier 2 / Tier 3 structure from Chapter 3.
- [ ] Three overlay files exist; each sources the baseline and overrides *only* what's workload-specific; each has a header comment.
- [ ] `change-procedure.md` names reviewers, the regression test, abort criteria, rollback.
- [ ] `smoke.sh` works end-to-end (sources env, runs nccl-tests, compares to expected, exits with non-zero code on regression).
- [ ] The refactored baseline does **not** force `NCCL_ALGO` or `NCCL_PROTO` without a measured justification documented in-comment.

## Stretch goals

- **A/B measurement.** Run `nccl-tests all_reduce_perf` with the inherited config and with your refactored baseline. Table the busbw at 1 MiB, 16 MiB, 256 MiB. Which is faster and by how much? Attribute each delta to a specific variable change.
- **The "forgotten knob" catalog.** List five NCCL env vars that are *not* in the inherited config but that you might consider setting on specific future clusters (e.g., `NCCL_CROSS_NIC`, `NCCL_IB_SPLIT_DATA_ON_QPS`, `NCCL_NET_PLUGIN`, `NCCL_UCX_RNDV_SCHEME`, `NCCL_TOPO_FILE`). For each, one sentence on when you'd set it.
- **GitOps pattern.** Draft a `.gitlab-ci.yml` (or GitHub Actions equivalent) that runs `smoke.sh` on every PR that touches any `nccl-env-*.sh` file, and blocks merge on failure. Short, 20-30 lines of YAML.
- **Topology file.** Author (or import from an NVIDIA reference) a `NCCL_TOPO_FILE` XML for this cluster. Document in the file-comment: who derived it, what sysfs evidence it was derived from, when to re-validate.

## Submission format

Commit to `mod-105/exercise-02/`:

- `audit.md`
- `nccl-env-baseline.sh`
- `nccl-env-training-llm.sh`
- `nccl-env-inference-vllm.sh`
- `nccl-env-moe.sh`
- `change-procedure.md`
- `smoke.sh`
- `expected-busbw.txt` (the regression reference)
- `README.md` with a one-paragraph summary of what changed
