# exercise-05: Meta and Microsoft Case Study Extract

**Estimated effort:** 3 hours

## Objective

Read the two canonical hyperscaler RoCE deployment papers — **Meta's SIGCOMM 2024 training-fabric paper** and the **Microsoft 2015/2016/2019 DCQCN / RDMA / HPCC series** — and produce an **engineering extraction document** that separates design choices that generalise to any AI fabric from choices that are organisation-specific.

The exercise is reading comprehension at engineering depth. The hard part is not quoting; it is deciding what lesson applies to your next build and what was a Meta-only or Azure-only answer.

## Prerequisites

- Chapters 1, 2, 3, and 5 of this module.
- The papers (free downloads):
  - Gangidi et al., *"RDMA over Ethernet for Distributed Training at Meta Scale,"* SIGCOMM 2024 — [dl.acm.org/doi/10.1145/3651890.3672233](https://dl.acm.org/doi/10.1145/3651890.3672233).
  - Guo et al., *"RDMA over Commodity Ethernet at Scale,"* SIGCOMM 2016 — [dl.acm.org/doi/10.1145/2934872.2934908](https://dl.acm.org/doi/10.1145/2934872.2934908).
  - Zhu et al., *"Congestion Control for Large-Scale RDMA Deployments,"* SIGCOMM 2015 — [dl.acm.org/doi/10.1145/2785956.2787484](https://dl.acm.org/doi/10.1145/2785956.2787484).
  - (Optional but helpful) Li et al., *"HPCC: High Precision Congestion Control,"* SIGCOMM 2019 — [dl.acm.org/doi/10.1145/3341302.3342085](https://dl.acm.org/doi/10.1145/3341302.3342085).

Budget at least 1.5–2 hours for reading alone.

## Problem statement

You are the AI Network Engineer at an organisation building a new 4096-GPU training pod. You have the Meta and Microsoft papers as public references. Your director asks: "What from these papers should we lift directly, what should we adapt, and what should we ignore?"

Write the answer.

## Requirements

Deliver one document (`case-study-extract.md`), ~2500 words, structured as:

### 1. Three-column table: Design choice / Why / Generalises?

At least **15 rows**. Each row is one specific design choice from one of the papers. Columns:

| Design choice (as paper names it) | Why (motivation / constraint / prior failure) | Generalises? (Yes / Contingent / No, with 1-sentence justification) |

Example:
> **Meta — PFC watchdog action = drop** — PFC storms observed during early RoCE scaling; "forward" action is useless because the fabric is already paused — **Yes**, applies to any PFC-backed RoCE build.

Cover at least these topics across your 15 rows:
- The DSCP / PFC class convention (should appear once).
- PFC watchdog behaviour (at least one row).
- DCQCN parameter choices (at least one row — note Zhu et al. defaults).
- Rail-optimised topology (Meta-specific; call out Alibaba HPN as cross-reference).
- No-oversubscription at the leaf (should appear once).
- BGP-unnumbered underlay (Meta explicit; discuss generality).
- NIC firmware pinning / cross-generation CC floor rate (Meta-specific lesson).
- HPCC in-band telemetry (cite Li et al.; call out as "direction of travel" not deployed-today).
- A Microsoft-specific operational choice.
- A Meta-specific operational choice.

### 2. Operational pathologies section

A ~500-word section on **PFC storms**: what the papers report, what the mitigations are, what you will do about it in your 4096-GPU build. Cite Guo et al. 2016 (storm documentation), Meta 2024 (watchdog action = drop), and Hu et al. 2016 (deadlocks in datacenter networks). Include a one-paragraph monitoring plan.

### 3. The "lift / adapt / ignore" summary

A compact bullet list:

- **Lift directly** (3–5 items): choices you will copy without modification.
- **Adapt** (3–5 items): choices you will modify because your scale, vendor mix, or workload differs.
- **Ignore** (2–4 items): choices that are hyperscaler-specific and don't apply to you.

### 4. What the papers don't cover

A short section (~200 words) on what the papers *don't* tell you that you'll have to figure out yourself. Chapter 5 of the lecture names some gaps — qualification procedure, firmware upgrade in-flight, SLI catalogue, cable / optics choices. Add at least one gap of your own that's specific to your 4096-GPU build (e.g., your vendor is not NVIDIA, your scheduler isn't Slurm, your traffic mix is 60% inference).

## Starter guidance

- **Read the Meta paper end-to-end first.** It's the shortest and most recent; its design is close to a 2026 greenfield build.
- **Read Guo et al. 2016 second.** It is older but it set the industry's shared vocabulary. Many Meta decisions explicitly reference it.
- **Zhu et al. 2015 is for parameters.** Skim the first half; read the parameter sweep in detail.
- **HPCC (2019) is for direction.** You won't deploy it today; you need to know it exists.
- **Use the table structure first — fill rows, then write prose.** The table is the engineering asset. The prose is explanation.
- **Separate "paper claim" from "my interpretation."** Quote when the paper makes a specific claim; interpret when you're adding context.

## Acceptance criteria

You pass this exercise if your document meets **all** of:

- [ ] The three-column table has at least 15 rows, each row names a specific design choice from a specific paper, and each "generalises" column is justified.
- [ ] At least 5 rows reference the Meta paper; at least 5 reference one of the Microsoft papers; the rest can come from either.
- [ ] The "generalises" column has a mix of **Yes / Contingent / No** — not all one answer.
- [ ] The PFC storms section cites three papers and names a specific monitoring strategy (counter name + threshold + what you do when it fires).
- [ ] The lift / adapt / ignore list has bullets that would guide a build decision, not platitudes.
- [ ] You have not invented numbers — every quantitative claim is either in a paper or explicitly labelled as "my estimate."
- [ ] Your 4096-GPU build context is referenced at least three times (e.g., "at 4096 GPUs the Meta rail-optimised pattern gives us 32 rails of 128…").

## Stretch goals

- **Fourth paper.** Add Alibaba HPN (SOSP 2024) as a fourth source. Compare and contrast its design to Meta's.
- **Cross-reference the UEC v1.0 spec.** For each Meta / Microsoft pain point in your extraction, note whether the UEC spec addresses it, and how.
- **Risk-weighted recommendation.** For each "lift directly" item, score it 1–3 on how safely it generalises. Explain the scoring.
- **The failed experiment column.** In your 15-row table, flag at least two things one of the papers explicitly abandoned or rolled back. These are the most instructive rows.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-104/exercise-05/`:

- `case-study-extract.md` — the document.
- `annotations/` — optional: your per-paper annotation notes, PDF highlights, etc. Useful for verifying claims.
- `sources.md` — paper revisions / DOIs / access dates.
