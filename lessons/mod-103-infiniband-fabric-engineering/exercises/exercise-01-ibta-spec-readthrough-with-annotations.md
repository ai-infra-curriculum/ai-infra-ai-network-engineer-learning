# exercise-01: IBTA Spec Read-through with Engineering Annotations

**Estimated effort:** 2 hours

## Objective

Read targeted sections of the **IBTA InfiniBand Architecture Specification** and produce an **engineer's annotation document** — a short reading guide that maps spec sections to the AI-cluster concepts they define, with enough quote-and-annotate density that a colleague new to the module can follow your map instead of having to re-read the spec cold.

The goal is not to memorise the spec. The goal is to **know where things live** so that six months from now, when a counter name or a QP state field does not make sense, you can flip to the right section in 10 seconds.

## Prerequisites

- Chapter `01-ibta-architecture-spec.md` of this module.
- Access to the IBTA Architecture Specification Volume 1 (available via free download after a sign-up at [infinibandta.org](https://www.infinibandta.org/ibta-specifications-download/)) and the RDMA Verbs Specification.
- Optional: a running IB cluster where you can produce `ibv_devinfo` / `ibstat` output to anchor your reading against.

## Problem statement

Your new teammate joins the team on Monday. They have a networking background (BGP, EVPN) but no InfiniBand exposure. You want to give them **one document** — a reading-guide annotation — so that when they hit the spec they do not get lost. Write it.

Scope your reading to the sections below (page / section references may shift across revisions — treat them as topic pointers, not literal page numbers):

- Volume 1 Chapter 3 (Architectural Overview) — layer model, packet formats.
- Volume 1 Chapter 4 (Addressing) — LIDs, GIDs, GID ranges.
- Volume 1 Chapter 7 (Link Layer) — link packet format, VLs, flow control, LMC, MTU classes.
- Volume 1 Chapter 9 (Transport Layer) — service types (RC/UC/UD), queue-pair model, the state machine.
- Volume 1 Chapter 10 (Transport Semantics) — Memory Regions, CM, RDMA operations.
- Volume 1 Chapter 14 (Subnet Management) — SMPs, LFT, SM election.
- Volume 1 Chapter 16 (Subnet Management for Performance) — PortCounters, PerfMgr.
- Volume 1 Section 3.9 (Partitions) — pKey enforcement model.
- The RDMA Verbs Specification — chapter on service types and WR semantics.

## Requirements

Deliver one document (`annotations.md`), ~2000-3000 words, structured as follows:

### 1. The map

A table with at least one row per listed section, columns:

| Section | What it defines | Related tool / field | Why an AI-cluster engineer touches it |
|---|---|---|---|

Example row:
> **Vol 1, Ch 9 (Transport Layer)** — Defines the 4 QP service types and their state machines — Appears in `ibv_create_qp`, `ibv_modify_qp`, NCCL logs' `net_ib` messages — You touch this every time NCCL logs an `IBV_WC_*` error.

### 2. Five annotated quotes

Pick five specific paragraphs from the spec. For each, include:

- The exact quote (2-6 lines).
- The section reference.
- A 3-5 sentence annotation in your voice explaining why this paragraph matters for an AI cluster.

The five must cover: (a) a link-layer concept (VL, MTU, LMC, or LID), (b) a transport-layer concept (RC state machine, retry, or MR), (c) a subnet management concept (sweep, LFT, or SM election), (d) a counter definition from Chapter 16, and (e) the pKey enforcement model from Section 3.9.

### 3. Three "when you see X, read Y" rules

Three if-then pairs mapping a symptom an engineer sees to the spec section that defines the primitive. Example:
> *When you see* `IBV_WC_RETRY_EXC_ERR` in a NCCL log *read* Volume 1 Chapter 9 Section on RC retry behaviour and timeouts.

### 4. One confusing-point writeup

Pick one concept you personally found genuinely confusing on the first read. Write a 200-300 word "what tripped me up and how I resolved it" paragraph. Candidate topics: LMC vs. adaptive routing, limited vs. full pKey membership, service types vs. operation types, GID vs. GUID vs. LID, PortCounters vs. PortCountersExtended wrap behaviour.

## Starter guidance

- Begin with the *table of contents* of Volume 1, not the body. The TOC is three pages and gives you the whole layering.
- When you see a term you don't recognise, grep the Volume 1 index first; most definitions are one paragraph long.
- Anchor the reading to a real `ibv_devinfo` output if you can. Put the output at the top of your document and reference its fields when quoting the spec.
- Resist the urge to quote at length. The exercise rewards *selection* — "these five paragraphs matter most".
- For the counter definitions in Chapter 16, tie each quoted definition to the symptom it would cause when ticking — Chapter 6 of the lecture is the bridge.

## Acceptance criteria

You pass this exercise if your annotations document meets **all** of:

- [ ] The map table has at least 10 rows covering the listed sections.
- [ ] Each of the five annotated quotes has a correct section reference (verify against the spec; do not paraphrase the section numbering).
- [ ] At least three annotations connect to a specific tool output (`ibv_devinfo`, `perfquery`, `ibstat`, `ibdiagnet`, `mlxlink`, or similar) — show the field name and what it maps to.
- [ ] The three if-then rules each name a *symptom* that an engineer could observe in a log or tool output, and a *section* that is the authoritative definition.
- [ ] The confusing-point writeup is specific and honest; a reader can tell you actually confronted the concept, not just summarised it.
- [ ] Your document does not invent terminology — every IB-specific term appears either in the spec or in this module's lecture chapters.

## Stretch goals

- **Second-vendor cross-reference.** Pick one spec section and compare the *implementation* in `rdma-core` (upstream, [github.com/linux-rdma/rdma-core](https://github.com/linux-rdma/rdma-core)) to an alternative stack (e.g., an older Mellanox OFED branch, or an Omni-Path reference). Note where behaviour diverges from the spec.
- **Vendor-extension read.** Mellanox's Dynamically Connected Transport (DCT) is an extension beyond the IBTA service types. Read NVIDIA's DCT programming reference and add a paragraph on how it extends the spec and why NCCL does not use it.
- **Diff across spec revisions.** The IBTA has published multiple revisions; many AI-era features (XDR rates, SHARP service levels) landed in later revisions. Diff two major revisions and summarise what was added that matters for current AI clusters.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-103/exercise-01/`:

- `annotations.md` — the document.
- `ibv_devinfo.txt` — the anchor output if you had one (fine to omit if you did not).
- `sources.md` — the spec version read (Volume number + revision), plus any other cited URLs.
