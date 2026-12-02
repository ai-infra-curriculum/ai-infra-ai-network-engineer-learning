# exercise-02: IB vs RoCEv2 vs UEC Decision Drill

**Estimated effort:** 2 hours

## Objective

Practice defending an inter-node fabric decision across three distinct customer scenarios. Produce **three one-page decision memos** (one per scenario) using the ten-question rubric from `04-ib-vs-rocev2-vs-uec.md`. Each memo picks one of InfiniBand, RoCEv2, or UET; cites the trade-offs explicitly; and would survive a hostile architecture-review question.

This is the single most common deliverable you will be asked to produce in your first six months in this role.

## Prerequisites

- Chapters `02-reference-architectures.md`, `04-ib-vs-rocev2-vs-uec.md`, and `05-market-direction.md` of this module.
- The [UEC Specification v1.0](https://ultraethernet.org/specifications/) overview; you do not need to have read the full spec cover-to-cover, but you should know what it changes relative to RoCEv2.

## Problem statement

You are a consulting AI Network Engineer. Three customers brief you in the same week. For each, produce a one-page decision memo.

### Scenario A — "FrontierBio" (enterprise pharma)

- 512 H200 GPUs on-prem, growing to 1024 in 12 months.
- Workload: fine-tuning small (7B–13B) models on proprietary molecular data; occasional multi-node inference for research tooling. No pre-training of frontier models.
- Operator profile: Fortune-500 pharma. The NetOps team is small and Ethernet-only; the HPC team has one InfiniBand-literate person.
- Time horizon: must be in production within 6 months.
- Budget constraint: medium; CFO wants vendor-integrated turnkey and will *pay* to avoid operational risk.
- Non-functional: strong audit requirements, hard tenant isolation between internal business units.

### Scenario B — "CirrusAI" (neocloud, ambitious start-up)

- 4096 H200 GPUs in year one, roadmap to 16K across two sites within 24 months.
- Workload: multi-tenant GPU rental for training and inference. Must support both pre-training and fine-tuning customers, with customers of varying message-size profiles.
- Operator profile: 12-person networking team, mostly ex-hyperscaler Ethernet backgrounds; already running SONiC in a non-AI part of the DC.
- Time horizon: first paying customer at 90 days; 16K buildout 18 months out.
- Budget constraint: aggressive; margin is the business. Favour open components and multi-vendor options.
- Non-functional: UEC-member board member is pressuring for "UEC story in the deck". Customer-facing marketing values the ability to say "Spectrum-X" or "RoCE" for SEO.

### Scenario C — "Lab-X" (national HPC centre)

- 8192 B200 GPUs as part of a broader mixed HPC + AI system in the next procurement cycle.
- Workload: mixed — climate simulation, molecular dynamics, materials-science HPC, plus a growing AI-training partition (foundation-model partners want time on the system).
- Operator profile: 30-year InfiniBand operational history; large MPI user community; staff with IB expertise. Also familiar with Slingshot from a previous system.
- Time horizon: procurement issued 18 months ago; delivery in 12 months. The fabric is already partially spec'd.
- Budget constraint: government procurement, multi-year contract. Vendor-lock-in trade-offs are politically fraught.
- Non-functional: strict acceptance-test criteria (MLPerf HPC, HPL, HPCG, OSU microbench); formal vendor hand-back required.

## Requirements

Each memo (one per scenario, so three total) must be exactly **one page** (letter or A4, ≤ 650 words), structured as:

1. **Decision.** One sentence: "We recommend <IB | RoCEv2 | UET> for <scenario>."
2. **Rubric table.** Fill the ten-question rubric from Chapter 4, one row per question, with the scenario's answer and a half-sentence justification.
3. **The runner-up.** One short paragraph: "If we had picked <other option>, these two things would have been better and these three things would have been worse."
4. **Risks.** A bulleted list of three to five risks associated with your choice (vendor lock-in, UET timing, DCQCN tuning cost, SHARP dependency, etc.).
5. **Follow-up.** One sentence: the first thing you would validate in a PoC (`mod-112` drills these).

## Starter guidance

- Use the ten-question rubric **in order**. Do not re-order. The order is the rubric; shuffling it is how people miss the "time horizon" or "existing operational model" questions.
- You are expected to pick different fabrics for different scenarios. Picking IB three times is probably wrong; so is picking UET three times. If you find yourself giving the same answer every time, re-read Chapter 4.
- Anchor each memo to at least one public reference (SuperPOD, Spectrum-X, Meta RoCE, UEC v1.0, Slingshot) and name it.
- Do **not** quote invented numbers. If you do not know the exact Spectrum-4 switch radix, write "switch radix: see Spectrum-X datasheet" rather than guessing.
- Keep the tone appropriate for a technical executive audience — enough depth to be defensible, not so much it reads like a handbook.

## Acceptance criteria

You pass if **all three memos** satisfy:

- [ ] Decision is stated in one sentence at the top.
- [ ] Ten-question rubric is filled and the answers reflect scenario specifics (not a generic rubric).
- [ ] At least one public reference is cited per memo.
- [ ] The runner-up paragraph names both sides of the trade (why it would have been better; why worse).
- [ ] Risks list has no fewer than three items and no more than five.
- [ ] Follow-up PoC sentence names a concrete test (e.g. "run nccl-tests all_reduce_perf at the pod scale and compare tail latency against the SuperPOD acceptance band").
- [ ] Across the three memos, **at least two different fabric choices** are made (one memo must pick something other than the other two).

## Stretch goals

- **Reverse the scenarios.** Argue the *opposite* fabric choice for one of the three memos, on one page, and see which argument you believe more. This is how you prepare to defend a choice in hostile architecture review.
- **Add a build-vs-buy annex** for Scenario B (the neocloud). One-page BOM sketch comparing Spectrum-X vendor-integrated vs. Arista + Cisco mix, drawing from `mod-104`'s NOS comparison.
- **Write the UEC migration plan** for Scenario B: if the 16K buildout at 18 months lands on UET instead of RoCEv2, what breaks in the operational model? (Drawing forward from `mod-104` and `mod-113`.)

## Submission format

Commit to `mod-101/exercise-02/` in the paired solutions repo:

- `scenario-A.md`, `scenario-B.md`, `scenario-C.md` — the three memos.
- `references.md` — one URL list shared across the three memos.
- (Stretch) `scenario-B-reverse.md`, `scenario-B-bom.md`, `scenario-B-uet-migration.md`.
