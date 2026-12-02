# exercise-01: Clos Fat-Tree Parameter Derivation

**Estimated effort:** 2 hours

## Objective

Produce a **parameter-derivation worksheet** for four target cluster sizes on two different switch generations, from first principles. The output is a one-page design document you could defend in a design review: leaf count per rail, spine count per rail, super-spine count where relevant, bisection bandwidth, approximate transceiver count, and one-sentence per-row justification. End state — you can rebuild Chapter 1's worked example without looking, and you can do the same math for a cluster size NVIDIA has not already published a reference for.

## Prerequisites

- Chapter `01-clos-and-fat-tree-first-principles.md` (the core derivation).
- Chapter `03-scaling-units-pods-and-superpods.md` (for the super-spine math).
- Access to NVIDIA Quantum-2 (QM9700/QM9790) and Quantum-X800 (Q3200/Q3400) data sheets from [nvidia.com/en-us/networking/infiniband-switching](https://www.nvidia.com/en-us/networking/infiniband-switching/).
- A calculator or spreadsheet.

## Problem statement

Your platform-engineering team is sizing four new AI clusters for next year's roadmap. They want you to produce the fabric parameters for each, on both the current Quantum-2 (NDR 400G) generation and the Quantum-X800 (XDR 800G) generation, so procurement can decide the generation per cluster.

### The four target clusters

| Cluster | GPUs | Server shape | Workload profile |
|---|---|---|---|
| A — "Inference pod" | 512 H100 | 8 GPUs/server, 400 Gb/s per GPU | Mixed inference, latency-sensitive |
| B — "Standard training pod" | 1024 H100 | 8 GPUs/server, 400 Gb/s per GPU | LLM training, AllReduce-dominated |
| C — "Multi-SU training" | 2048 H100 | 8 GPUs/server, 400 Gb/s per GPU | LLM training; cross-pod jobs allowed |
| D — "SuperPOD" | 4096 B200 | 8 GPUs/server, 800 Gb/s per GPU | Mixed large-scale training |

For each cluster compute, on **both** NDR (Quantum-2, `k=64`, 400 Gb/s per port) and XDR (Quantum-X800, radix per datasheet, 800 Gb/s per port):

1. **Rail count** (`R`). Chapter 2's one-rail-per-GPU rule.
2. **Servers** (`N = G / g`).
3. **Leaves per rail.** `ceil(N / (k/2))` at 1:1 oversubscription.
4. **Total leaves.** `R × leaves_per_rail`.
5. **Spines per rail.** `ceil(leaves_per_rail / 2)` (or the fuller "one spine port per leaf" accounting — show both if different).
6. **Total spines.** `R × spines_per_rail`.
7. **Does this need a super-spine?** If yes, compute super-spines per rail and total.
8. **Bisection bandwidth** (`(G × b_gpu) / 2` at 1:1).
9. **Rough transceiver count** for the compute fabric (both ends of every inter-switch link). Separate DAC/AOC (intra-rack / in-row) from pluggable optics (inter-row / inter-building) — assume server-to-leaf links are DAC and leaf-and-above are pluggable, which is a rough but defensible first approximation.
10. **One-sentence justification** of the oversubscription ratio you chose. (Hint: Chapter 1 says 1:1 default; justify only if you deviate.)

Document each cluster on both generations — eight scenarios total (four clusters × two generations).

## Requirements

Deliver `fabric-parameters.md` containing:

1. **The eight-scenario table**, columns as above, one row per `(cluster, generation)`.

2. **The per-generation summary** (300 words max). What breaks differently on NDR vs. XDR? Where does the 800G generation obviate a super-spine? Where does it change the optics mix?

3. **The two notable derivations shown long-form** — one two-tier (e.g. Cluster B on NDR) and one three-tier (e.g. Cluster D on NDR) — with every variable named, every formula applied, every intermediate result shown. Reviewer should be able to audit the derivation without the source.

4. **An explicit "picks" page** — for each cluster, which generation would you recommend to procurement and why? Three considerations: cost, operational familiarity (NDR is known-good; XDR is newer), and future-proofing (does buying NDR today force a replacement in 3 years?). Not required to be objectively right — required to be defensible.

5. **A "gotchas I hit" page** — at least three observations from working through the derivation. Examples: "super-spine triggered sooner than I expected on Cluster D because `S` grew with `P`"; "XDR's higher radix collapses Cluster C to two-tier where NDR needs three"; "transceiver count shifted meaningfully between pluggable and DAC depending on physical-floor assumption."

## Starter guidance

- **Work per rail first, multiply by rail count at the end.** Trying to work in total-leaves directly is the fastest way to miscount by 8×.
- **Show units.** `(G × b_gpu) / 2` with `G=1024` and `b_gpu=400 Gb/s` is `204.8 Tb/s` — write the units at every step, catches factor-of-8 errors immediately.
- **Switch radix is the single most consequential input.** QM9700 is 64-port NDR. Quantum-X800 silicon is higher radix at 800G; check the data sheet for the exact SKU you are modelling (Q3200 vs. Q3400 vs. Q3400-RA). Chapter 3 gives representative numbers but you must cite the data sheet for your BOM-defensible derivation.
- **The super-spine triggers when `leaves_per_rail > k`** in a two-tier fabric. Check this cleanly for each row.
- **For the transceiver count**, you're estimating, not auditing. Assume: server→leaf = 1 DAC per NIC; leaf→spine = 2 pluggable transceivers per link (one each end); spine→super-spine = same. Spare ratio 5%.

## Acceptance criteria

You pass if `fabric-parameters.md` has **all** of:

- [ ] Table with eight scenarios (4 clusters × 2 generations), all ten columns filled.
- [ ] One two-tier and one three-tier derivation shown long-form.
- [ ] Per-generation 300-word summary.
- [ ] Explicit per-cluster generation recommendation with 2-sentence justification.
- [ ] At least three "gotchas" observations.
- [ ] Switch data-sheet citations (NVIDIA Quantum-2 and Quantum-X800 product pages / datasheet revision).
- [ ] 1:1 oversubscription assumption stated explicitly (or deviation justified) for every row.
- [ ] Bisection bandwidth reported in Tb/s AND as a ratio to aggregate NIC bandwidth (sanity check: should be 0.5 for 1:1).

## Stretch goals

- **Oversubscription sensitivity.** For Cluster A (inference), re-derive with 2:1 and 3:1 oversubscription. Report the super-spine / leaf / spine deltas and the bisection change. Argue when 2:1 would be defensible for an inference pod.
- **Alternative GPU shape.** Replace Cluster D's 8-GPU B200 server with GB200 NVL72 racks (72 GPUs per rack, 800 Gb/s per GPU). Re-derive. The rack-as-node change has non-trivial consequences for per-rail leaf count — show them.
- **Mixed-generation fabric.** Design a fabric where the compute layer is XDR (Quantum-X800) but the storage/management plane is NDR (QM9790). Derive both layers. Where does the mixing appear in the cable BOM?
- **Spare-port budget.** For Cluster B on NDR, reserve 4 ports per switch for spare / management / breakout. Re-derive. How many additional switches does this force?

## Submission format

Commit to your paired solutions repo as `mod-106/exercise-01/`:

- `fabric-parameters.md` — the deliverable.
- `derivations/` — one spreadsheet or long-form worksheet per cluster-generation, for the two shown-in-full cases and whichever others you want to audit in detail.
- `references.md` — cited NVIDIA data-sheet versions, published reference-architecture URLs, and any assumption sources.
