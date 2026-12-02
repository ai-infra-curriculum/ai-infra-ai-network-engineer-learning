# exercise-05: Dedicated vs. Shared Storage-Overlay Decision

**Estimated effort:** 2 hours

## Objective

Write a **one-page decision memo** that commits a pod to either a dedicated storage-overlay fabric, a shared fabric (TC1 class on the compute fabric), or a hybrid. The memo must cite the Chapter 5 bandwidth budget, the Chapter 6 oversubscription math, and the PFC-risk model. Append a 2–3 page justification appendix.

End state: the memo is the thing you'd walk into a pod design-review with. The reviewer should walk out knowing which shape was chosen, why, and what the fabric engineer committed to deliver.

## Prerequisites

- Chapter `06-dedicated-vs-shared-storage-overlay.md` (the decision framework).
- Chapter `05-dataset-and-checkpoint-bandwidth-budget.md` (the budget feeds the decision).
- Chapter `01-storage-fabric-position-and-contract.md` (TC1 contract, failure-mode framing).
- `mod-107-congestion-control-and-routing` Chapter 4 (TC policy on shared).
- Ideally, output of `exercise-04` (the bandwidth budget) as input. If not done, synthesise reasonable inputs.

## Problem statement

You are the AI network engineer for a pod coming online in a new DC row. The parameters:

| Parameter | Value |
|---|---|
| Pod size | 1024 × H100 GPUs (128 × DGX H100) |
| Compute NICs | 8 × ConnectX-7 NDR 400 Gb/s per host |
| Compute fabric | Spectrum-4 + Spectrum-4 (two-tier Clos) |
| Target storage | WEKA (all-flash, RDMA client) |
| Peak TC1 BW | 50 GB/s pod (uncoordinated); 20 GB/s (staggered); from Chapter 5 worksheet |
| Secondary workloads | 1 real-time inference service, ~2 GB/s read BW during model refresh |
| PCIe slots | DGX H100 has 2 × front PCIe slots per GPU rail; typically 1 filled with compute NIC, 1 available for storage NIC |
| Budget | Fixed; +20% CapEx for dedicated overlay possible but requires VP sign-off |
| PFC-risk tolerance | High-sensitivity — the compute fabric cannot stall for storage reasons |

Commit the pod to a shape (dedicated / shared / hybrid) and defend the choice in a one-page memo.

## Requirements

### Section 1 — The one-page memo (deliverable)

The memo, strictly ≤ 1 page (approx. 500–700 words). It MUST contain:

1. **Pod identity** — one line.
2. **Decision** — Dedicated / Shared / Hybrid. State in the first paragraph.
3. **Key inputs** — four bullets:
   - Peak TC1 BW (uncoordinated + staggered).
   - Storage/compute BW ratio.
   - PFC-risk tolerance.
   - Budget constraint.
4. **Rationale** — three sentences max.
5. **TC1 policy commitment** — ETS weight, PFC + watchdog, DSCP / PCP.
6. **Oversubscription summary** — one or two numbers on per-leaf TC1 capacity vs. peak.
7. **Validation plan** — one sentence on three-storm testing before go-live.
8. **Escalation trigger** — one sentence on when the shape would be re-visited (e.g. "if peak TC1 exceeds 100 GB/s pod aggregate, re-evaluate for dedicated").

### Section 2 — Appendix: detailed reasoning (2–3 pages)

Everything the memo compresses. Specifically:

- **Decision matrix table** from Chapter 6, scored for this pod.
- **Cost math**: CapEx for shared vs. dedicated. Rough numbers; cite assumptions.
- **PFC blast-radius analysis**: on this specific silicon (Spectrum-4), what per-TC admission guarantees exist?
- **Vendor compatibility**: WEKA + shared TC1 vs. WEKA + dedicated. Any vendor-side constraint?
- **Hybrid option**: if you did NOT pick hybrid, show that you considered it. One paragraph on why hybrid is / isn't better than the shape you chose.
- **Three-storm validation plan**: concrete steps for TC1-storm, TC3-storm, dual-storm tests.
- **Escalation playbook**: what triggers the re-evaluation, what re-evaluation means (migration path).

### Section 3 — Open questions

A short list of questions for:

- The pipeline engineer (cadence staggering, prefetch factor assumptions).
- The storage vendor (their recommendation and any contractual constraints).
- The scheduler engineer (can the scheduler enforce cadence staggering?).
- Procurement (price delta on NIC + switch for the dedicated option).

## Starter guidance

- **Make the decision up front.** Don't wait until the end to pick. Fence-sitting in a decision memo is a smell; the memo exists so the decision can be reviewed.
- **The 3-of-3 Chapter 6 criteria** (pod size, BW ratio, PFC risk): if two or three favour one option, that option wins. Note the tie-breaker.
- **Shared is defensible** here because WEKA + shared TC1 is well-trodden. Dedicated is defensible because the pod has high PFC-risk tolerance. Hybrid is defensible if the storage farm sits in a specific physical location. Any of the three is a reasonable answer **as long as you justify it**.
- **Cite Chapter 1's failure mode 2** (slow-drain) in your PFC-risk analysis. If you choose shared, say concretely why the silicon mitigates it.
- **Keep the memo short.** One page means one page. Appendix carries the weight; the memo carries the decision.
- **Spell out the escalation trigger.** A quantitative threshold ("if peak TC1 > 100 GB/s or 25% of ETS slice, re-evaluate") is better than a qualitative one.
- **Don't invent cost numbers.** Approximate from the pod's actual NIC + switch count; cite the proxy. `<!-- needs-research: -->` for specific vendor prices.

## Acceptance criteria

You pass if `exercise-05/overlay-decision-memo.md` has **all** of:

- [ ] Section 1 is ≤ 1 page and includes all eight required subsections.
- [ ] A decision is clearly stated (dedicated / shared / hybrid), not deferred.
- [ ] Section 2 appendix includes the decision-matrix table from Chapter 6.
- [ ] Section 2 includes cost math with cited assumptions.
- [ ] Section 2 includes the PFC blast-radius analysis for the specific silicon.
- [ ] Section 2 includes a hybrid-option paragraph (even if you picked non-hybrid).
- [ ] Section 2 includes a three-storm validation plan with concrete steps.
- [ ] Section 3 lists at least five open questions directed at specific peers.
- [ ] Every cost or vendor claim is either cited or marked `<!-- needs-research: -->`.
- [ ] Memo ≤ 700 words; appendix 1,500–3,000 words.

## Stretch goals

- **Second-pod sensitivity.** Redo for a 4096-GPU pod. Does the decision change? Why?
- **Multi-year roadmap.** The pod is expected to grow to 2048 GPUs in 18 months. Does the shape need to change at scale? Produce a migration plan.
- **Multi-tenant angle.** Add "the pod hosts 3 isolated tenants, each with their own storage namespace." Does hybrid now become clearly better? Pair with `mod-110`.
- **Vendor swap scenario.** The storage vendor changes from WEKA to Lustre (DDN ExaScaler). Does the decision change? Rewrite the memo.
- **Procurement counter-proposal.** Procurement pushes back on the dedicated option. Write the "defending dedicated" rebuttal that makes the case to VP.

## Submission format

Commit to your paired solutions repo as `mod-108/exercise-05/`:

- `overlay-decision-memo.md` — the one-page memo (Section 1).
- `overlay-decision-appendix.md` — the appendix (Section 2).
- `open-questions.md` — Section 3.
- `(optional) decision-matrix.xlsx` — Chapter 6's matrix scored out.
- `(optional) migration-plan.md` — stretch-goal roadmap.
