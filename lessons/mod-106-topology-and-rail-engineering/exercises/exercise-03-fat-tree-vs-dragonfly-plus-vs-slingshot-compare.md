# exercise-03: Fat-Tree vs. DragonFly+ vs. Slingshot — Comparison Brief

**Estimated effort:** 2 hours

## Objective

Produce a **decision brief** your platform-engineering team could hand to procurement — a structured comparison of **rail-optimised fat-tree** (default), **HPE Cray Slingshot / DragonFly+**, and (optionally) **Google Jupiter with OCS** or **Meta's rail-switched Ethernet** — for three different hypothetical cluster missions. End state — you can read a vendor brief in a DragonFly+ context and give an informed "we'll go fat-tree because X, with the following caveats" or "DragonFly+ is actually right for us because Y."

## Prerequisites

- Chapter `04-alternative-topologies-dragonfly-slingshot-jupiter-meta.md`.
- Chapters 1–3 for fat-tree context.
- Access to the following primary sources:
  - Shpiner et al., *"Dragonfly+: Low Cost Topology for Scaling Datacenters"*, HiPINEB 2017.
  - De Sensi et al., *"An In-Depth Analysis of the Slingshot Interconnect"*, SC 2020.
  - Singh et al., *"Jupiter Rising"*, SIGCOMM 2015; Poutievski et al., *"Jupiter evolving"*, SIGCOMM 2022.
  - Meta Engineering blog, *"Building Meta's GenAI Infrastructure"* (March 2024).
  - NVIDIA *DGX H100 SuperPOD Reference Architecture*.

## Problem statement

Your organisation's roadmap includes three new AI clusters, each with a different mission:

**Mission α — "LLM training factory."** 4096 H100 or B200 GPUs. The dominant workload is large-model data-parallel training. The step time is AllReduce-dominated. Procurement wants the cheapest cluster that meets the AllReduce target.

**Mission β — "Mixed HPC + AI research cluster."** 2048 nodes (mix of GPU and CPU). Workloads span CFD, computational chemistry, HPC MPI codes, and AI training. Procurement is evaluating HPE Cray EX and a reference NVIDIA SuperPOD as options.

**Mission γ — "Hyperscale inference + MoE training."** 24,576 B200 GPUs across multiple pods. Dominant workloads: inference and MoE training (lots of AllToAll). Not every job spans the whole cluster. Procurement wants to know whether the design should look like the published Meta GenAI cluster, a stock SuperPOD, or something in between.

For each mission, produce a **comparison matrix** across the four relevant topology families (rail-optimised fat-tree, DragonFly+/Slingshot, Jupiter+OCS perspective, Meta rail-switched Ethernet) on the four axes from Chapter 4:

1. **Cost per bit of bisection.** (Qualitative: high / medium / low.)
2. **Bisection bandwidth symmetry.** (Qualitative.)
3. **Locality sensitivity.** (Does this workload benefit from locality-aware topology?)
4. **Fault-domain shape.** (What's the blast radius of a leaf / spine / group / global-link failure?)

Then for each mission, write a **1-page recommendation** stating:

- The chosen topology family.
- Two topology families explicitly considered and rejected, with reasoning.
- The primary risk your recommendation carries.
- What qualification evidence would change your mind.

## Requirements

Deliver `topology-comparison.md` containing:

1. **The 3×4 comparison matrix** per mission — three missions × four axes = 12 cells, each with a 1–2 sentence comparative verdict. For each cell, the four topology families appear as a sub-list.

2. **Three one-page mission-recommendation sections** (one per mission). Each section:
   - Executive summary (3 sentences).
   - Chosen family and justification (150 words).
   - Alternatives considered and reasons rejected (100 words).
   - Primary risk (50 words).
   - Qualification evidence that would change the recommendation (50 words).

3. **A cross-mission reflection** (300 words). Which decisions were easy and which were hard? Which axis mattered most in each case? If the three missions changed hands (α to a DragonFly+ shop, γ to a fat-tree-committed shop), what would have to change?

4. **A citations list** — at minimum one primary reference per topology family (the papers / official docs above). Direct quotes acceptable for one-sentence provocative claims; cite everything else by section.

## Starter guidance

- **Do not treat fat-tree as the unqualified default.** The exercise is to examine *why* fat-tree wins or loses in each mission, not to confirm a prejudice.
- **AllReduce symmetry is the strongest fat-tree argument.** Mission α is where fat-tree should land; defend why cleanly.
- **Mission β is where DragonFly+ / Slingshot has a real argument** — mixed workloads, HPC-aware congestion control, a vendor ecosystem that is not NVIDIA-shaped.
- **Mission γ is deliberately ambiguous.** The real Meta design is public; the SuperPOD-at-scale design is public. Reasonable engineers disagree. Don't confuse the goal with "find the published answer" — the point is to use the decision axes to arrive at *your* defensible answer.
- **OCS at Jupiter scale is almost never a procurable recommendation today.** Note it as a 2–3-year future consideration, don't recommend it as a 2026 purchase.
- **Fault-domain shape is where fat-tree quietly wins** — the per-rail / per-leaf story is boring, repeatable, operable. DragonFly+ has a smaller diameter but a more complex incident-response surface.

## Acceptance criteria

You pass if `topology-comparison.md` has **all** of:

- [ ] A 3×4×4 matrix (3 missions × 4 axes × 4 topology families) fully populated with qualitative verdicts, no empty cells.
- [ ] Three one-page mission recommendation sections.
- [ ] Each recommendation names an alternative explicitly considered and the reason it was rejected.
- [ ] Each recommendation states the primary risk and the qualification evidence that would flip the decision.
- [ ] Citations to at least four primary references (one per topology family).
- [ ] Cross-mission reflection (300 words) covering decision ease and axis weight.
- [ ] Nothing hand-waved — every claim about "AllReduce is faster on X" is tied to a cited benchmark or an explicitly-labelled extrapolation.

## Stretch goals

- **Vendor-independent math**. For each mission, compute the three parameters from Exercise 01 (leaves per rail, spines per rail, bisection) on the chosen fat-tree option. Present those numbers in the mission recommendation to ground the discussion in BOM reality.
- **DragonFly+ sizing sketch**. For Mission β, sketch what a Slingshot DragonFly+ fabric would look like at 2048 nodes — group size, number of groups, global-link count. You will not get precise HPE Cray numbers (the vendor tooling computes them from product specs you may not have); approximate from Shpiner's paper.
- **OCS cost model (approximate)**. For Mission γ's super-spine, sketch how an OCS-based super-spine would change the optics BOM. Reference Chapter 6's optics cheat sheet and the Jupiter 2022 paper's cost discussion. Qualitative answer acceptable.
- **Devil's advocate mission**. Pick one mission and write a counter-recommendation. If you chose fat-tree for α, make the case for DragonFly+ for α. Must be internally consistent. Teaches you the shape of the opposition argument.
- **Operational cost appendix**. For each mission, rough estimate: facility power envelope, MTBF-per-link, approximate ops-staff count. Topology choice affects all three.

## Submission format

Commit to your paired solutions repo as `mod-106/exercise-03/`:

- `topology-comparison.md` — the deliverable.
- `citations.md` — the full citations list.
- `appendices/` (for stretch goals) — the devil's advocate, the OCS cost sketch, the operational cost appendix.
