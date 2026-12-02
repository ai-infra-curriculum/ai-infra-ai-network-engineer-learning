# exercise-05: SRD / Aquila / UET Comparative Read

**Estimated effort:** 3 hours

## Objective

Produce a **build-vs-buy decision brief** on the three alternative transports — AWS SRD, Google Aquila (and Falcon), and UEC's Ultra Ethernet Transport v1.0. End state: a one-page executive summary plus a four-page technical appendix that a procurement committee would use to decide between (a) sticking with DCQCN/RoCE on Spectrum-X for the next generation, (b) running EFA on AWS for a specific workload, and (c) committing to UEC-compliant hardware in 2026–2027.

The audience is one step above the engineer — an architect or a procurement director. The output must be defensible under their questions.

## Prerequisites

- Chapter `05-alternative-transports-srd-aquila-uet.md` (the chapter).
- Chapter `01-cc-family-research.md` (so the IRN / EQDS / HPCC lineage is in head).
- The three primary papers / specs from Chapter 5's references:
  - AWS SRD / EFA: the IEEE Micro / ICPP 2020-era paper by Shalev et al. and the current AWS EFA User Guide.
  - Google Aquila (Gibson et al., NSDI 2022) and Falcon (Addanki et al., USENIX ATC 2024).
  - *UET v1.0 Specification* (UEC, June 2025) — at minimum the architecture overview chapters.
- The UEC public whitepapers (ultraethernet.org).
- A reading afternoon.

## Problem statement

Your organisation is deciding on the compute-fabric technology for the next AI pod generation (planned production go-live mid-2027). Three options are on the table:

- **Option A** — Stay on DCQCN + RoCE on NVIDIA Spectrum-X. Already deployed, well understood, two years of operational experience. Next-gen means Spectrum-4/5 + ConnectX-8.
- **Option B** — Commit to AWS EFA for the training workload. Move from on-prem to cloud.
- **Option C** — Commit to UEC-compliant hardware. Likely a mix of Broadcom + NVIDIA UEC-mode + perhaps Intel.

Google Aquila / Falcon is not procurable, but its design is cited by several vendors; it is a reference you must read to understand the design envelope.

The procurement committee needs a 1-page executive summary and a 4-page technical appendix by end of this quarter.

## Requirements

Deliver `transport-decision.md` structured as follows.

### Part 1 — Executive Summary (1 page, ~500 words)

- **One-sentence recommendation.** "Choose Option X for 2027 production; evaluate Y as a pilot."
- **Three-bullet rationale.** Operational maturity, procurement posture, future-proofing.
- **Three-bullet risk register.** What breaks if we're wrong.
- **One-paragraph decision timeline.** What happens when — pilot start, decision checkpoints, production.

### Part 2 — Technical Appendix

**Section 2.1 — Design-comparison matrix.** The full comparison matrix from Chapter 5, re-stated for this decision. Every cell filled. Add a column for your own evaluation ("Fit for us").

**Section 2.2 — Per-option deep-read.**

For each of SRD, Aquila/Falcon, and UET v1.0, produce:

- **Citation.** Authors, venue, year, DOI/URL. For UET: the spec version, publication date.
- **One-paragraph problem statement.** What pathology did the designers set out to attack?
- **Four-pillar extract** — every option has four architectural choices that matter most. Pull them out of the paper/spec into a numbered list with one-sentence summaries.
- **Hardware preconditions.** What silicon do you need? What is the earliest version that supports it?
- **Software preconditions.** What libraries, what driver versions, what application changes?
- **Operational cost.** Tuning burden, debugging burden, library maturity, training gap for the team.
- **Benchmarks published by the designer.** One or two headline numbers with full citation.
- **Independent benchmarks or critiques.** If any exist (e.g., De Sensi's Slingshot analysis is an example of the genre). Be explicit when none exist.

**Section 2.3 — The five-question decision framework.**

Apply Chapter 5's five-question framework to this specific decision:

1. Where will the workload run? (On-prem is the organisation's answer; show the implication.)
2. What generation is the silicon? (Current ConnectX-7 / Spectrum-4; show the implication for Option A vs. C.)
3. How risk-averse is the organisation? (You need to pick — justify from what you know.)
4. What is the collective-library runway? (NCCL 2.26, UEC provider state, RCCL status; cite.)
5. What is the operational story for PFC? (Mature? Painful? New?)

Each answer is a paragraph with explicit reasoning.

**Section 2.4 — Position vs. each of the three options.**

For each option, a position paragraph (300–400 words) answering:

- Under what conditions would this be the right choice for *us*?
- What specifically is attractive?
- What specifically is a dealbreaker or a risk?
- What is the migration / commitment cost?

**Section 2.5 — Three vendor-pitch cross-examination questions per option.**

For each of SRD, Aquila/Falcon, and UET, three questions you would ask the vendor (AWS / Intel / UEC member) in a vendor review. Format: question + what answer would reassure you + what answer would raise a red flag. Chapter 5's "hand-wave to avoid" section gives examples; yours should be sharper.

**Section 2.6 — Decision record.**

The formal output. A one-page decision record in this format:

```
Decision: We recommend Option __ for the 2027 production pod.
Pilot: We recommend piloting Option __ on a smaller, non-critical scope starting Q__.
Rejected: We are not pursuing Option __ in this generation because __.

Evidence: [bulleted list of 5-8 pieces of evidence, citing sections above]
Risks: [3-5 risks, with mitigations]
Decision deadline for revisiting: [date]
Author: [you]
Reviewer: [architect peer]
```

This section is deliberately mechanical. The decision should be recoverable from Sections 2.1–2.5.

## Starter guidance

- **Read the UET v1.0 spec at the architecture level, not clause-by-clause.** The spec is hundreds of pages; the overview chapters are ~40 pages and sufficient for a procurement brief. Note where you are in doubt — `<!-- needs-research: ... -->`.
- **Aquila's paper is the most self-contained read.** Start there. It gives you the vocabulary ("hardware transport," "cell-based switching") that the other two will echo.
- **SRD's primary source is a mix of the IEEE Micro paper and the AWS re:Invent recordings.** The re:Invent videos (available via AWS official channel) are the fullest description; cite both.
- **Don't be neutral in Part 1.** Procurement will not act on "it depends." Pick an option, defend it. The reviewer's job is to question your choice; your job is to have a defensible one.
- **The UET option's biggest risk is maturity** (less than a year of production experience as of 2026). Be explicit; don't pretend otherwise.
- **The SRD option's biggest risk is organisational** (moving to AWS is a cloud-vs-on-prem decision, not a transport-vs-transport decision). Call that out.
- **The Spectrum-X option's biggest risk is future-proofing** (DCQCN + PFC remain the operational burden; the ecosystem is moving elsewhere). Don't underplay it.
- **Cite everything.** This is a procurement document. Hand-wavy "industry consensus" without a source is a red flag.

## Acceptance criteria

You pass if `transport-decision.md` has **all** of:

- [ ] Part 1 fits on a single printed page (~500 words).
- [ ] Part 1 states a clear primary recommendation and names a pilot option.
- [ ] Part 2 has sections 2.1 through 2.6 in that order.
- [ ] Section 2.1's matrix has every cell filled.
- [ ] Section 2.2 covers SRD, Aquila/Falcon, UET — each with all 8 sub-items.
- [ ] Each of the three options has three vendor-pitch cross-examination questions (Section 2.5).
- [ ] Section 2.6's decision record has evidence, risks, deadline, author, reviewer.
- [ ] Every claim about an option is cited (DOI, URL, AWS re:Invent session number, UEC spec section, etc.).
- [ ] At least one `<!-- needs-research: ... -->` marker is tolerable if a claim can't be verified — do not fabricate.
- [ ] Total length 4,500–8,000 words.

## Stretch goals

- **A four-arm tournament.** Include a fourth option: **Spectrum-X with in-fabric CC** as a middle-ground between Option A (classical DCQCN) and Option C (full UEC). How does the matrix look with a fourth column?
- **Interoperability plan for Option C.** If UEC commits are made, how do you phase in UEC-compliant hardware while keeping existing RoCE pods operational? Draw the migration diagram.
- **Economic model.** Attach a per-GPU cost model (CapEx + 3-year OpEx) for each option. Use publicly available switch/NIC price points as rough estimates. Flag any assumption.
- **Interview the vendors.** Write the actual emails/questions you would send to AWS, NVIDIA, Broadcom, Intel to run down Section 2.5's cross-examination. Format as outbound text.

## Submission format

Commit to your paired solutions repo as `mod-107/exercise-05/`:

- `transport-decision.md` — the main deliverable.
- `reading-notes/` — (optional) your notes while reading each of the three sources.
- `benchmarks/` — (optional) a bibliography of any independent benchmarks you found.
