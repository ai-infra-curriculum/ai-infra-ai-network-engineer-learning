# exercise-04: Checkpoint and Dataset Bandwidth Budget

**Estimated effort:** 2 hours

## Objective

Produce a **storage-fabric bandwidth budget worksheet** for a specified training run, map it onto a pod-level capacity plan, and reconcile it with the restore-time SLO. Deliver the artefact Chapter 5 called out: the worksheet that is handed to Chapter 6 (overlay-vs-shared decision) and to Chapter 7 (training-pipeline-engineer handoff).

End state: a one-page budget document + a two-page justification. A peer should be able to read the one-pager and immediately understand the per-job + per-pod TC1 requirement.

## Prerequisites

- Chapter `05-dataset-and-checkpoint-bandwidth-budget.md` (the arithmetic).
- Chapter `01-storage-fabric-position-and-contract.md` for the TC1 class contract.
- Chapter `07-boundary-with-training-pipeline-engineer.md` for who owns which policy input.
- A spreadsheet or markdown table editor.

No lab access required. This is a paper exercise, executed with the discipline of a capacity-planning doc.

## Problem statement

You are the AI network engineer for a 1024-GPU H100 pod running three training jobs concurrently. The pipeline engineer has provided their best estimate of:

| Job | Model | Params | Workload | Dataset | Step time | Batch / step | Ckpt cadence | Ckpt window | Restore SLO |
|---|---|---|---|---|---|---|---|---|---|
| **Job A** | LLM pretrain | 70B BF16 + FP32 Adam | Text | 1T tokens | 0.4 s | 2048 seq × 4096 tokens | 1 hour | 60 s | 120 s |
| **Job B** | LLM pretrain | 405B BF16 + FP32 Adam | Text | 3T tokens | 1.2 s | 1024 seq × 4096 tokens | 1 hour | 180 s | 300 s |
| **Job C** | Vision + language | 20B BF16 + FP32 Adam | Multi-modal (image+text) | 500 TB raw | 0.5 s | 512 clips × 16 frames × 1 MB | 2 hours | 120 s | 240 s |

All three jobs run simultaneously on the pod. Hardware:

- 128 × DGX H100 (1024 GPUs)
- 8 × ConnectX-7 NDR 400 Gb/s per host
- Shared fabric (Spectrum-4 leaves + spines); TC1 class carries storage
- Current TC1 ETS weight: 30%

Build and defend the fabric capacity plan.

## Requirements

Deliver `exercise-04/bandwidth-budget.md` structured as follows.

### Section 1 — Per-job worksheets

For each of Job A, B, C, produce a worksheet with the following rows (from Chapter 5):

- Model size (params).
- Ckpt bytes-per-param (identify optimiser and compute).
- Total ckpt size (sharded and unsharded).
- Cadence, write window → peak write BW, average write BW.
- Restore SLO → restore BW.
- Dataset bytes-per-sample, samples per step → dataset read BW.
- Prefetch overread factor (defend the chosen value).
- Effective dataset read BW.
- Eval BW (if applicable; if not, zero and defend).

### Section 2 — Per-job peak + average

For each job, derive:

- Peak TC1 BW = `max(ckpt_write_peak, restore_peak, dataset_read + eval_read)`.
- Average TC1 BW = `ckpt_write_avg + dataset_read + eval_read`.

Present as a table.

### Section 3 — Pod-level roll-up

Assume two coincidence policies and compute the pod-level peak + average under each:

- **Uncoordinated**: all three jobs can ckpt simultaneously; pod peak = sum of peaks.
- **Staggered**: ckpt cadence offset enforced by scheduler; pod peak = max of job peaks + sum of averages elsewhere.

For each, produce the pod-level peak + average TC1 BW.

### Section 4 — Fabric capacity vs. budget

Given the pod fabric:

- Compute per-leaf uplink capacity (assume 1:1 compute:spine ratio, then 2:1).
- Compute per-leaf TC1 allocation at the 30% ETS weight.
- Compute pod-level TC1 capacity assuming the storage farm attaches via 4 leaves.
- Compare against the uncoordinated + staggered peak from Section 3.

Report the margin in both absolute GB/s and as a ratio. Flag any case where margin < 1.5× as "insufficient — escalate."

### Section 5 — Recommendation + open questions

In 1–2 paragraphs:

- Which coincidence policy should the pod adopt?
- If "staggered," what does the scheduler need to enforce? (Cite `mod-111` for scheduler integration.)
- Is the 30% ETS weight sufficient? If not, propose an adjustment and the downstream impact on TC0 / TC3 / TC7.
- Which Chapter 6 shape (dedicated / shared / hybrid) does this budget support? Is "shared" still safe or should the pod shift to "dedicated storage overlay"?

List at least three open questions for the pipeline engineer:

- Where the prefetch-overread estimate came from.
- Whether ckpt cadence could be relaxed if restore SLO were relaxed.
- Whether eval workload BW is understated.

### Section 6 — Sensitivity analysis

Pick one input and double it. Re-run the pod-level roll-up. Which number moves the most?

Common choices:

- Model size (Job B 405B → 810B).
- Ckpt write window halved (60 s → 30 s on Job A).
- Prefetch overread factor doubled (1.5 → 3.0 on Job C).

Document the delta and whether the fabric still has margin.

## Starter guidance

- **Do the math per Chapter 5's formulas, don't improvise.** Chapter 5 is the reference. Every value in your sheet should trace back to a formula + input.
- **Defend the `bytes_per_param` for each optimiser.** Adam + BF16 master = ~14 B/param. If you choose differently, say why.
- **Prefetch overread**: 1.0 for text pretrain, 1.5–2.0 for image / multi-modal. A note on what the pipeline engineer actually uses is better than a guess.
- **The pod-level peak is NOT additive in practice if the scheduler enforces staggering.** Call this out explicitly; it is the biggest policy lever.
- **Fabric capacity math**: Spectrum-4 leaf with 128 × 400 Gb/s ports at 64 host-facing / 64 spine-facing = 25.6 Tb/s each direction. At 2:1 oversubscription, 12.8 Tb/s upstream. ETS 30% = 3.84 Tb/s = 480 GB/s per leaf for TC1.
- **Match your margin discipline to real risk.** Under 2× margin is tight for a production AI pod. Flag it; propose mitigations.
- **Where a value is an unknown**, mark `<!-- needs-research: -->` and move on. Do not fabricate.

## Acceptance criteria

You pass if `exercise-04/bandwidth-budget.md` has **all** of:

- [ ] All six sections present.
- [ ] Per-job worksheets for Jobs A, B, C with every row from Section 1.
- [ ] Peak + average columns derived from the per-job rows.
- [ ] Pod-level roll-up under both coincidence policies.
- [ ] Fabric-capacity math including per-leaf TC1 allocation.
- [ ] Margin computation + flag if < 1.5×.
- [ ] Recommendation naming a specific shape (dedicated / shared / hybrid).
- [ ] Sensitivity analysis showing which input moves the result most.
- [ ] At least three open questions for the pipeline engineer.
- [ ] `<!-- needs-research: -->` for every unverified value.
- [ ] Total length 1,500–3,000 words.

## Stretch goals

- **One-page executive summary.** Distil the 2 kw doc into one page for a non-fabric reader (ML researcher, finance, platform PM).
- **A second pod size.** Redo for a 4096-GPU Blackwell pod with the same jobs scaled proportionally. What changes?
- **Burst-coincidence probability model.** With 3 jobs each writing for 60–180 s per hour, what's the probability of a 60+ s coincident window? Simulate (Monte Carlo, 10 k trials). Use it to defend the staggering policy quantitatively.
- **Inference workload added.** Add a 4th "workload": a continuous inference service on 256 GPUs with model-swap-in bandwidth from storage. How does it change the budget?
- **Pair with `mod-111`.** Write the scheduler integration spec: how does the scheduler receive + enforce ckpt cadence offsets? Which scheduler (Slurm / Kubernetes / Ray) has primitives for this?

## Submission format

Commit to your paired solutions repo as `mod-108/exercise-04/`:

- `bandwidth-budget.md` — the main deliverable.
- `budget.xlsx` or `budget.csv` — the underlying spreadsheet with all per-job rows (optional but recommended).
- `recommendation.md` — the Chapter 6 shape + justification (if long enough to split).
- `open-questions.md` — the open items listed for the pipeline engineer.
