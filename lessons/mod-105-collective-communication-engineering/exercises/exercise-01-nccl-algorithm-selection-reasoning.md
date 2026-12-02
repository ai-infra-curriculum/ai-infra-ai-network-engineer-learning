# exercise-01: NCCL Algorithm Selection Reasoning

**Estimated effort:** 2 hours

## Objective

Produce a **predictive algorithm-selection worksheet** that, given a (collective, message size, rank count, topology, dtype) tuple, states which algorithm + protocol NCCL will pick and why. Validate your predictions against a real `NCCL_DEBUG=INFO` run (or a well-sourced trace if hardware is unavailable).

End state: you can read a `NCCL_DEBUG=INFO` log and, before the job runs, predict the "Using:" line within a reasonable tolerance. This is the foundational skill that makes every downstream tuning decision auditable.

## Prerequisites

- Chapters `01-collective-primitives-and-nccl-model.md` and `02-nccl-algorithm-family.md`.
- [NCCL algorithm documentation](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html#nccl-algo).
- Access to a GPU cluster (preferred) or a published `NCCL_DEBUG=INFO` trace from a reproducible open-source deployment.
- [nccl-tests](https://github.com/NVIDIA/nccl-tests) built against the NCCL version you're predicting on.

## Problem statement

A platform team asks you to predict what NCCL will do on three different workload scenarios before they deploy the workloads on their new cluster. The cluster: **128 nodes × 8 H100 HGX + NDR ConnectX-7 per GPU + Quantum-2 switches + NVLink Switch System (NVSwitch 3)**, SHARP available, NCCL 2.26.3.

### Three scenarios

**Scenario A — Large LLM training.** Data-parallel AllReduce of bf16 gradients. Tensor sizes per step: 32 MiB, 128 MiB, 512 MiB (gradient buckets). Rank counts: 64 (one rail-group), 512 (half cluster), 1024 (full).

**Scenario B — MoE inference.** AllToAll of bf16 activations. Message sizes per rank: 8 KiB, 64 KiB, 256 KiB. Rank counts: 128 (one expert-parallel group).

**Scenario C — FSDP training step.** AllGather of fp16 weights, then ReduceScatter of fp16 gradients. Message sizes per rank: 4 MiB AllGather, 4 MiB ReduceScatter. Rank count: 1024.

For each scenario, predict (and justify from Chapter 2 and NCCL source):

1. **Algorithm per size.** Which of Ring / Tree / NVLS / NVLSTree / PAT / CollNet will NCCL pick at each message size? If a crossover happens inside the scenario's size range, name the crossover size.
2. **Protocol per size.** Simple / LL / LL128?
3. **Whether SHARP engages.** For which collectives and which sizes? If SHARP does not engage for a collective, explain why (the collective is not SHARP-capable, the dtype is unsupported, etc.).
4. **Expected busbw at the largest size in the scenario.** Within ±15 % of a theoretical ceiling you cite from NIC / NVLink / SHARP spec.

Prepare a one-page worksheet. Each row is `(scenario, collective, size, N) → (algorithm, protocol, SHARP?, expected busbw)`.

## Requirements

Deliver `algorithm-worksheet.md` containing:

1. **Prediction table.** At least 12 rows covering the three scenarios. For each row: algorithm, protocol, SHARP engagement (yes/no + reason), expected busbw with cited theoretical ceiling.

2. **Reasoning paragraph per scenario.** 150-200 words explaining *why* each prediction was made. Reference Chapter 2's cost-model framework (latency-dominated vs. bandwidth-dominated, algorithm-collective matrix, protocol crossover points).

3. **Validation run (if you have hardware).** Run `nccl-tests` at the predicted sizes with `NCCL_DEBUG=INFO`. Capture the "Using:" line and the busbw. Compare against predictions. For each prediction that was wrong, explain *why* NCCL made a different call — did the cost-model input differ (topology, HCA BW)? Is there a NCCL version difference? A subtle collective-algorithm-matrix constraint you missed?

4. **Validation via published trace (if no hardware).** Find an [NCCL GitHub issue](https://github.com/NVIDIA/nccl/issues) or NVIDIA blog post with a `NCCL_DEBUG=INFO` trace from comparable hardware. Match your predictions against the published trace. Cite the source.

5. **Three sharpest insights.** The three predictions where you were confident in the reasoning but got it wrong — or confident in a counter-intuitive pick that the trace confirmed. Explain each in 50 words.

## Starter guidance

- Read [`src/graph/tuning.cc`](https://github.com/NVIDIA/nccl/blob/master/src/graph/tuning.cc) from the NCCL source. The cost-model formulas are commented. You do not need to run the C++ code; reading the formulas and the constants is enough to predict crossovers.
- Use the algorithm × collective matrix from Chapter 2. NVLSTree does only AllReduce; PAT does only AllGather/ReduceScatter; Tree does not do AllGather. Rule out the impossible first.
- For SHARP engagement, remember the seven-item enablement chain from `mod-103` Chapter 4. Not every scenario engages SHARP — AllGather is not a SHARP-accelerated collective.
- For AllToAll in scenario B, remember from Chapter 2 that AllToAll is not an "algorithm" in NCCL's sense — it's a pattern of SendRecv. The question becomes "will the transport be NVLink or IB?" rather than "which algorithm?"
- Keep units clean: bytes per message, bytes-per-second for bandwidth. Don't mix MiB with MB silently.

## Acceptance criteria

You pass if your worksheet has **all** of:

- [ ] At least 12 prediction rows spanning the three scenarios.
- [ ] Algorithm, protocol, SHARP-engagement, and expected busbw for each row.
- [ ] Reasoning paragraph per scenario citing Chapter 2's framework.
- [ ] Validation table (either hardware or published trace) with observed vs. predicted.
- [ ] At least three predictions where you explain why the reasoning was wrong (or where a counter-intuitive right prediction is worth calling out).
- [ ] Theoretical busbw ceilings cited to vendor spec (NIC rate, NVLink generation, SHARP ratio).
- [ ] Any `NCCL_ALGO` / `NCCL_PROTO` env vars needed to *validate* your prediction are listed (because forcing an algorithm to confirm it is 20 % slower than another is a legitimate validation technique).

## Stretch goals

- **The crossover plot.** For scenario A's 1024-rank AllReduce at bf16, plot busbw vs. message size for sizes 1 KiB, 4 KiB, 16 KiB, 64 KiB, 256 KiB, 1 MiB, 4 MiB, 16 MiB, 64 MiB, 256 MiB, 1 GiB. Annotate the measured algorithm crossover points. Compare to where you predicted them.
- **Topology sensitivity.** Pick scenario A at 1024 ranks. Re-predict the algorithm selection assuming the cluster had **no SHARP** (Quantum-1 switches, SHARPv1-only, dynamically unavailable). Which rows change? Why?
- **NCCL version delta.** Run (or find traces for) scenario C on NCCL 2.20 vs. NCCL 2.26.3. Does PAT change the AllGather pick at 1024 ranks? Document the pre- and post-PAT algorithm choice and the busbw delta.
- **The wrong env var.** Set `NCCL_ALGO=Ring` for scenario A at 1024 ranks. Predict and measure the busbw regression at 128 MiB. How much slower is forced-ring vs. NCCL's pick? Does that match Chapter 2's bandwidth-upper-bound-for-ring prediction?

## Submission format

Commit to your paired solutions repo as `mod-105/exercise-01/`:

- `algorithm-worksheet.md` — the prediction table and reasoning.
- `nccl-debug/` — captured `NCCL_DEBUG=INFO` logs for each validation run.
- `nccl-tests-output/` — one file per `(scenario, size, N)` nccl-tests run, if hardware available.
- `references.md` — cited NCCL source lines, docs, blog posts, published traces.
