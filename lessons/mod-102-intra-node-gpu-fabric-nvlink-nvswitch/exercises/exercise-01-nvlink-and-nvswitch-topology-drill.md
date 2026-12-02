# exercise-01: NVLink and NVSwitch Topology Drill

**Estimated effort:** 2 hours

## Objective

Produce a **one-page topology read** of an HGX-H100 (or HGX-B200) baseboard: the physical NVLink / NVSwitch wiring, the per-GPU bandwidth budget, the expected output of `nvidia-smi topo -m`, and a worked AllReduce bandwidth budget on 8 GPUs.

The goal is to make the Chapter 1 numbers real. Memorising "900 GB/s per H100" does not help if you cannot translate it into "what should an 8-GPU ring AllReduce of a 1 GiB bf16 tensor finish in on this baseboard".

## Prerequisites

- Chapter `01-nvlink-and-nvswitch-topology.md` of this module.
- Chapter `02-nvl72-and-nvlink-switch-system.md` for the Blackwell / rack-scale variant (optional for the base exercise, required for the Stretch Goal).
- Access to an NVIDIA HGX / DGX reference document or vendor whitepaper. [NVIDIA NVLink / NVSwitch](https://www.nvidia.com/en-us/data-center/nvlink/) and the DGX architecture references in `resources.md` are enough. If you have shell access to a real HGX node, run the commands and include the raw output; if not, the exercise is a reference-reading exercise.
- Any diagramming tool: draw.io, Excalidraw, Mermaid, OmniGraffle, or clear hand-drawing.

## Problem statement

You have joined a neocloud operator as the AI Network Engineer. Your tech-lead points at a rack of eight HGX-H100 nodes and says: "Walk me through what is inside one of these boxes. I want to know how the eight GPUs talk to each other, what the per-GPU ceiling is, and what I should expect `nvidia-smi topo -m` to look like on a healthy one. One page."

Pick **one baseboard generation** to answer for — HGX-H100 is the canonical choice; HGX-B200 is acceptable if you want to work on current silicon. State the choice up front and stick with it.

## Requirements

Your deliverable is **one page** with the following four sections:

### 1. The topology diagram

A diagram that shows:

- The 8 GPUs on the baseboard.
- The NVSwitch ASICs (4 on HGX-H100, 2 on HGX-B200).
- The NVLink connections from each GPU to the NVSwitch mesh — the visual should make clear that each GPU splits its 18 NVLinks across all NVSwitch ASICs, so that every GPU-pair sees the full per-GPU bandwidth.
- A label on each NVLink bundle showing the link count and the per-link bandwidth.
- A caption cell with the per-GPU aggregate (900 GB/s on H100, 1.8 TB/s on B200) and a link to the primary source.

### 2. The expected `nvidia-smi topo -m` output

Reproduce the expected output on a healthy baseboard, with:

- An `NV18` entry between every pair of GPUs.
- Correct NUMA affinities / CPU affinities for a representative dual-socket layout.
- A one-sentence caption that names what you would see on an *unhealthy* baseboard and what it would mean.

### 3. The per-GPU bandwidth ceiling table

A small table listing:

| Metric | Value | Source |
|---|---|---|
| Per-link bandwidth (each direction) | | |
| Links per GPU | | |
| Per-GPU bidirectional NVLink aggregate | | |
| Per-GPU unidirectional NVLink aggregate | | |
| NVSwitch count on the baseboard | | |

### 4. The worked AllReduce budget

For an 8-GPU ring AllReduce of a **1 GiB `bfloat16` tensor** on your chosen baseboard:

- The algorithmic bytes per GPU formula and value.
- The theoretical floor in milliseconds, using the per-GPU **unidirectional** ceiling.
- A plausible range for the measured `nccl-tests` `algbw` and `busbw` on this exact workload, as a factor of the ceiling. (Chapter 1 cites 300–380 GB/s busbw on H100 as realistic; use that as your anchor.)

## Starter guidance

- Begin with the ceiling table — it is the anchor for every other section.
- For the diagram, resist the urge to draw all 72 NVLinks explicitly. Group them as four 18-link "half-bundles" or similar — clarity over completeness.
- If you have shell access to a real node, include the raw `nvidia-smi topo -m` output as an appendix. Confirm all pairs show `NV18`.
- Do **not** quote NVLink line rates from memory. Cite the vendor spec sheet.
- Keep the AllReduce math honest — the unidirectional per-GPU ceiling, not the bidirectional one, is the correct denominator for a single-direction ring hop.

## Acceptance criteria

You pass this exercise if the one-pager satisfies **all** of:

- [ ] The diagram clearly shows 8 GPUs, the NVSwitch count for the chosen baseboard, and the NVLink wiring between them with link-count labels.
- [ ] The ceiling table has the correct per-link, per-GPU, and NVSwitch numbers for the chosen generation, each with a cited source URL.
- [ ] The `nvidia-smi topo -m` sample shows `NV18` all-pairs plus a short note on the unhealthy case.
- [ ] The AllReduce worked example has the algorithmic byte formula, the theoretical floor, and a plausible measured range, with the floor derivation in two or three lines of arithmetic.
- [ ] An application engineer reading your page can answer "what is the biggest tensor-parallel degree that keeps the AllReduce on NVLink on this baseboard?" without any further input from you.

## Stretch goals

- **Blackwell variant.** Produce the same one-pager for HGX-B200 *and* for a GB200 NVL72 rack. The rack version is Chapter 2; use its 72-GPU, 130 TB/s number and reason about a 72-GPU ring AllReduce budget.
- **PCIe-form-factor H100 contrast.** Add a second diagram for a two-GPU PCIe-form-factor H100 node with an NVLink bridge. Call out explicitly why 8-way all-to-all does not exist on that platform.
- **Degraded-baseboard scenario.** Draw the matrix for a baseboard with one GPU's NVLink down. How does the diagram change? What does `nvidia-smi topo -m` show for that GPU? What is the collective impact if NCCL keeps this GPU in the ring?

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-102/exercise-01/`:

- `diagram.{png,svg,mmd}` — the baseboard diagram.
- `README.md` — the ceiling table, the sample `nvidia-smi topo -m`, and the worked AllReduce budget.
- `sources.md` — every cited URL.
