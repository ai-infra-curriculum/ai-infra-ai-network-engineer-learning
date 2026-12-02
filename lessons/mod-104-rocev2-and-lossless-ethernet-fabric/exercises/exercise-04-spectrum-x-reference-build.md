# exercise-04: Spectrum-X Reference Build

**Estimated effort:** 3 hours

## Objective

Write a **Spectrum-X reference-build memo** for a 2048-GPU training pod: what the platform is, what it changes vs. a generic lossless-RoCE build, where the uplift comes from, and when **not** to pick it. The memo should be short enough that an architect or a technical VP could read it in 15 minutes and come away with an accurate mental model.

## Prerequisites

- Chapters 2, 3, and 4 of this module.
- NVIDIA Spectrum-X whitepaper (download from [nvidia.com/en-us/networking/spectrumx](https://www.nvidia.com/en-us/networking/spectrumx/)).
- NetQ documentation (one chapter is enough; you're learning the posture, not the CLI).
- Optional: the NVIDIA Spectrum-4 switch datasheet and the ConnectX-7 / ConnectX-8 adapter briefs.

## Problem statement

Your organisation is evaluating three fabric options for a 2048-GPU H200-class training pod expected to run NCCL all-reduce and all-to-all collectives at scale:

- **Option 1** — Generic RoCE: SONiC on Broadcom Tomahawk-5 + ConnectX-7 NICs. Standard DCQCN + PFC + WRED (Chapters 1–3 of this module).
- **Option 2** — Spectrum-X: NVIDIA Spectrum-4 + ConnectX-7 + Cumulus + NetQ.
- **Option 3** — InfiniBand Quantum-2 NDR with UFM + SHARP (`mod-103`).

Write the memo for Option 2. The audience knows that Options 1 and 3 exist; your memo focuses on explaining why Option 2 is in the race.

## Requirements

Deliver one document (`spectrum-x-memo.md`), ~1500 words, structured as:

### 1. What Spectrum-X is (one-page summary)

A paragraph naming the components (Spectrum-4 switch, ConnectX-7/-8, Cumulus/SONiC NOS option, NetQ telemetry, DOCA host side). One short paragraph on each of the two architectural features that matter: **adaptive routing with NIC reorder** and **in-fabric hardware CC**.

### 2. The deltas vs. generic RoCE

A table (and/or short sections) covering:

- Congestion control: DCQCN end-to-end vs. hardware CC in-band.
- Load balancing: static ECMP vs. per-packet adaptive routing.
- Reaction time: ~RTT vs. sub-μs.
- Telemetry: build-your-own gNMI stack vs. NetQ.
- Vendor coupling: mix-and-match vs. all-NVIDIA.
- Price per 400G port (ballpark; cite your source or label as rough-order).

### 3. Where the uplift comes from

Cite NVIDIA's published numbers (~1.6x on all-to-all collectives in the Spectrum-X whitepaper). Explain the physical mechanism: why does per-packet adaptive routing + in-band CC produce that uplift on all-to-all specifically, and why does it produce less on ring all-reduce? Reference Chapter 4 and, if you can, the specific workload in the NVIDIA benchmark.

### 4. Where Spectrum-X does *not* help

Three honest cases. Chapter 4 names two (storage traffic, pure single-node inference); you should add at least one of your own based on reading the whitepaper and docs.

### 5. Decision

A recommendation: given a 2048-GPU training pod, pick one of Options 1/2/3. Your recommendation does not need to be Option 2 — a well-reasoned "generic RoCE is sufficient for this workload, Spectrum-X isn't worth the premium" is a correct answer if argued well. Argue it.

## Starter guidance

- **The whitepaper is marketing-plus-engineering.** Read it for the architectural claims (adaptive routing on, hardware CC on, NetQ integration) and discount the benchmark numbers slightly — benchmarks are always on favorable workloads. The *shape* of the claim ("all-to-all-heavy uplift large, ring uplift modest") is what generalises.
- **Walk the stack top-down.** NetQ is not a congestion-control feature; adaptive routing is. Don't conflate observability with performance.
- **For the "where it does not help" section, read the technology carefully.** Per-packet routing helps when static ECMP polarises; it does not help when flows are inherently balanced.
- **Keep the memo short.** Fifteen hundred words is tight; prune anything that isn't a decision-maker's input.

## Acceptance criteria

You pass this exercise if your memo meets **all** of:

- [ ] Both architectural features (adaptive routing + hardware CC) are named and briefly explained.
- [ ] The comparison table has at least six rows and the entries are concrete (not "better").
- [ ] You cite at least one published number (benchmark, bandwidth, latency) from a primary source (NVIDIA whitepaper, Microsoft/Meta paper), with the source called out.
- [ ] The "where it does not help" section has three distinct cases and each is justified by workload characteristics, not vendor politics.
- [ ] The recommendation takes a position and is justified in at least three sentences.
- [ ] You do not invent benchmark numbers or performance claims. If a number is not in a cited source, do not include it.

## Stretch goals

- **Add a Spectrum-X vs. InfiniBand comparison section.** The three-way decision (Options 1, 2, 3) sits in a phase diagram. Produce the phase diagram with two axes: workload collective-dominance and vendor-ecosystem fit.
- **Draft the day-one config.** For the chosen option, draft a minimal Cumulus/NetQ config that turns on adaptive routing, hardware CC, and the baseline WRED profile on a Spectrum-4 leaf. Keep it under 30 lines.
- **Draft the day-zero procurement checklist.** For a 2048-GPU pod, what SKUs do you buy, in what quantity, with what LDU (long lead time) considerations? Call out what the switch vendor needs to deliver first.
- **Risk analysis.** Three risks of adopting Spectrum-X (vendor lock, firmware maturity, pricing exposure). Three mitigations.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-104/exercise-04/`:

- `spectrum-x-memo.md` — the memo.
- `sources.md` — every URL and whitepaper revision cited, with access dates.
