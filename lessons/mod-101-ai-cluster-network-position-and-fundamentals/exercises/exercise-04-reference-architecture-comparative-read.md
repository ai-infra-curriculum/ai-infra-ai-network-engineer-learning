# exercise-04: Reference-Architecture Comparative Read

**Estimated effort:** 2 hours

## Objective

Read the public documentation for the five reference architectures covered in `02-reference-architectures.md`, pull out the five decisions each one makes, and render the result as a comparative table backed by **direct citations**. Then pick a sixth, non-covered reference (your choice — e.g. [HPE Cray Slingshot](https://www.hpe.com/psnow/doc/a50002677enw), [Google Cloud A3 / A3-Mega](https://cloud.google.com/compute/docs/accelerator-optimized-machines), the [Azure NDv5 reference](https://learn.microsoft.com/en-us/azure/virtual-machines/ndv5-series), or a published national-lab system) and slot it in.

This is the "read primary sources" skill in miniature. Everything you write for the rest of the track depends on your ability to read a vendor reference and extract the five fabric decisions from it cleanly.

## Prerequisites

- Chapters `01-the-ai-cluster-fabric-stack.md` and `02-reference-architectures.md` of this module.
- Enough time to actually open and skim six vendor / research references. **Don't try to do this exercise from memory.**

## Problem statement

Your tech-lead is preparing a brown-bag talk — "What hyperscalers and HPC labs actually ship for AI fabrics" — and asks you to produce the backing comparative table. They want it accurate enough to defend under a public Q&A; they want every cell cited with a URL.

## Requirements

Produce **one document** (Markdown, 2–4 pages) containing:

### Part 1 — The comparative table (required)

Six columns, one per reference architecture, in this order:

1. NVIDIA DGX SuperPOD (InfiniBand variant).
2. NVIDIA Spectrum-X AI Cloud (RoCEv2 variant).
3. Meta 24K-GPU RoCE fabric (2024 Meta Engineering blog).
4. AWS UltraCluster / EFA / SRD.
5. Oracle Cloud Supercluster.
6. **Your pick** — a sixth reference architecture, named explicitly at the top of the column.

Rows (one per decision):

1. **Compute fabric type** (InfiniBand / RoCEv2 / UET / custom).
2. **Switch silicon family** (Quantum-2 / Spectrum-4 / Arista 7800 / Broadcom Tomahawk / Cisco Silicon One / HPE Rosetta / vendor custom).
3. **NIC family** (ConnectX-7/8 / BlueField-3 SuperNIC / EFA / vendor NIC).
4. **Rails per GPU** / NIC-to-GPU ratio.
5. **Subnet manager or Ethernet control plane** (OpenSM / UFM / BGP+EVPN / vendor control plane).
6. **In-network reduction** (SHARP / Ethernet-SHARP variant / none).
7. **Congestion control** (IB CC + adaptive routing / DCQCN / HPCC-family / UEC CC / vendor-specific).
8. **Storage fabric strategy** (dedicated or shared; parallel-FS target).
9. **Scheduler / platform** (Slurm / K8s / cloud-native).
10. **Target operator profile** (enterprise / neocloud / hyperscaler / HPC centre).

Every cell must link to a **primary source** — vendor reference doc, engineering blog, product page, or research paper. Secondary sources (news articles, analyst reports) do not count.

### Part 2 — The three sharp observations (required)

Below the table, write **three short paragraphs** (120–180 words each) answering:

1. **Where do the five+ architectures agree?** Name a shared pattern that cuts across all of them (e.g. "one NIC per GPU rail", "intra-node NVLink dominates", or whatever your reading surfaces). Cite at least two architectures.
2. **Where do they most sharply disagree?** Name the single biggest axis of disagreement across the set, and defend your pick with specific citations.
3. **Where is the public evidence weakest?** Name one row of the table where the public record is thinnest or ambiguous, and cite a specific claim you could not verify. This is a research-hygiene check: do not let the exercise push you into inventing facts.

### Part 3 — Your sixth-reference note (required)

A 150–250 word note explaining **why** you picked the sixth reference and **what it adds** to the table (does it reinforce the Ethernet-at-hyperscaler consensus? is it a counter-example? does it illustrate Slingshot / custom-fabric territory?).

## Starter guidance

- The five references you must cover are documented in `02-reference-architectures.md`'s "Primary reference" links. Start there.
- Primary-source priority:
  - Vendor reference-architecture docs (NVIDIA docs.nvidia.com, AWS docs, Oracle docs.oracle.com) — strongest.
  - Engineering blogs from the operator themselves (Meta Engineering, Microsoft Research) — strong.
  - Research papers from SIGCOMM / NSDI / ICPP where the operator describes the fabric — strong.
  - Product pages — acceptable, confirm the specific claim is on the page.
  - News articles or analyst reports — avoid unless primary sources are silent; if used, mark the cell with `<!-- needs-research: ... -->`.
- You **will** find cells where the public record is ambiguous. **Do not invent.** Fill `<!-- needs-research: ... -->` with the specific question you could not answer.
- A spreadsheet-style table in Markdown is fine; prettified is better but not required.

## Acceptance criteria

- [ ] Table has all six columns and all ten rows filled or explicitly marked `<!-- needs-research: ... -->`.
- [ ] Every filled cell has a URL citation to a primary source (vendor doc, engineering blog, paper).
- [ ] Sixth reference is clearly named at the top of the column and justified in Part 3.
- [ ] Part 2 has three sharp observations in the stated structure; each cites at least one specific architecture / document.
- [ ] No cell silently invents a number. Where a specific metric could not be confirmed from a primary source, the cell is marked `needs-research`.
- [ ] The document is readable by a technical peer who has not read Chapter 2 of this module.

## Stretch goals

- **Add a seventh column** for a UET-based production cluster. As of authoring, large production UET proof-points are early; fill `<!-- needs-research -->` rows where appropriate, and call out what would move the industry from "UEC ratified" to "UET in production".
- **Produce the five-minute brown-bag speaker notes** that walk the table from left to right, one slide per column.
- **Cross-reference each row with the module that deep-dives it** — this is how Chapter 2 points forward into the rest of the curriculum, and this exercise is a good forcing function for cementing the map.

## Submission format

Commit to `mod-101/exercise-04/` in the paired solutions repo:

- `comparative-read.md` — the full document (table + three observations + sixth-reference note).
- `sources.md` — the deduplicated URL list, one entry per primary source actually used.
- (Stretch) `brown-bag-notes.md`.
