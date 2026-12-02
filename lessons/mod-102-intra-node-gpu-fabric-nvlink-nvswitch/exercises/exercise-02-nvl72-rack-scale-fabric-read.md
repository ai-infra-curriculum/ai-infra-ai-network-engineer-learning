# exercise-02: NVL72 Rack-Scale Fabric Read

**Estimated effort:** 2 hours

## Objective

Produce a **one-page rack-scale fabric read** of a GB200 NVL72 rack: the physical layout (compute trays, NVLink switch trays, copper NVLink harness), the per-GPU and per-rack NVLink bandwidth budget, and the explicit boundary between NVLink (intra-rack) and the inter-node compute fabric (inter-rack). Compare against an HGX-H100 node to make the "the rack is the node" shift concrete.

This exercise locks in the Chapter 2 shift from chassis-scale to rack-scale scale-up domains. A workload planner on your team will ask "what tensor-parallel degree can I hide inside the fast fabric on NVL72?"; you should be able to answer and defend it.

## Prerequisites

- Chapter `01-nvlink-and-nvswitch-topology.md` and `02-nvl72-and-nvlink-switch-system.md` of this module.
- [NVIDIA GB200 NVL72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/) datasheet and architecture overview. Primary source for every number in this exercise.
- If you touched `mod-101-ai-cluster-network-position-and-fundamentals/02-reference-architectures.md`, the NVL72-shaped SuperPOD reference. Not required.

## Problem statement

A workload-planning peer (level 30 training-pipeline-engineer) asks you three questions in a design review:

1. "If I run a 70B dense model with TP=16, PP=4, how much of the collective traffic stays on NVLink in an NVL72 rack vs. an HGX-H100 pod?"
2. "What is the single-rack failure domain for NVLink-related issues, and how does that change the burn-in checklist from what we do on HGX-H100?"
3. "If I want to use NVLS (in-switch SHARP reduction) for my AllReduce, is it a 72-GPU operation or still bounded at 8?"

Your deliverable answers all three, with the rack diagram and the bandwidth budget as supporting evidence.

## Requirements

Your deliverable is **one page** (print-friendly) containing:

### 1. The rack diagram

Show the NVL72 rack's physical layout:

- 18 compute trays (each with 2 GB200 superchips = 2 Grace + 4 B200).
- 9 NVLink switch trays (each with 2 NVSwitch-4 ASICs).
- The copper NVLink harness connecting compute trays to switch trays.
- The rack-exit path: BlueField / ConnectX NICs on the compute trays facing the inter-rack IB / RoCE fabric.

The diagram does not need to be mechanically precise — you are not drawing the chassis BOM. You are drawing the *fabric domains*: everything inside the dashed line is one 72-GPU NVLink domain; everything outside is inter-rack.

### 2. The per-rack bandwidth budget table

| Item | Value | Source |
|---|---|---|
| GPUs per rack | 72 | GB200 NVL72 datasheet |
| Per-GPU NVLink-5 bidirectional | 1.8 TB/s | |
| Per-GPU NVLink-5 unidirectional | 0.9 TB/s | |
| Published rack all-to-all NVLink bandwidth | ~130 TB/s | |
| NVSwitch-4 ASICs per rack | 18 (9 trays × 2) | |
| Per-GPU inter-rack NIC bandwidth (typical) | | |

Fill the "per-GPU inter-rack NIC bandwidth" row from your chosen scale-out fabric (NDR-400 or XDR-800). Cite the NIC spec sheet.

### 3. The three answers

Write out the answers to the three design-review questions directly, in order:

1. **TP=16, PP=4 on 70B.** Do the arithmetic. TP=16 fits in one NVL72 (since 16 ≤ 72); on an HGX-H100 pod TP=16 crosses the chassis boundary at every AllReduce. State the per-step byte-count that stays on NVLink on each platform, and which fabric carries the inter-node remainder. One paragraph.
2. **Rack-scale failure domain.** Compare a GPU-level NVLink failure on HGX-H100 (blast radius: one 8-GPU node) vs. an NVSwitch tray failure on NVL72 (blast radius: potentially partition of the 72-GPU domain, depending on remaining tray count and redundancy). Name two burn-in checks that NVL72 adds vs. HGX-H100. One paragraph.
3. **NVLS at rack scale.** State whether NVLS / in-switch SHARP reduction is available across the full 72-GPU domain on NVL72, with a citation. Compare to its scope on HGX-H100 (one baseboard). One paragraph.

### 4. The one-sentence "what changes about `mod-106`" note

Chapter 2 claims that on NVL72, the rack *is* the node in rail-optimised design. Write one sentence that gives your rail-planning peer the headline change.

## Starter guidance

- Begin with the bandwidth budget table. The 72 GPUs × 1.8 TB/s per-GPU → 130 TB/s all-to-all number is the single most important fact in this exercise; derive it in one line in the table caption.
- Treat the "NVLS at 72 GPUs" answer carefully. Cite the NVIDIA documentation explicitly; do not hand-wave. If the documentation is less specific than you want, record exactly what it says and note the gap.
- For the burn-in-checklist question, read Chapter 2's "the rack is a failure domain" section and translate it into concrete checks (switch-tray health, cable harness integrity, per-GPU topology validation at the 72-GPU scale).
- Avoid making up numbers. If a number is not in the vendor datasheet, write `<!-- needs-research: ... -->` and move on.

## Acceptance criteria

You pass if:

- [ ] The rack diagram shows the 18 compute trays, 9 switch trays, the harness, and the rack-exit NIC path, with a clear boundary drawn between the 72-GPU NVLink domain and the inter-rack fabric.
- [ ] The bandwidth budget table is complete, with cited sources, and the 130 TB/s all-to-all number has a visible derivation.
- [ ] All three design-review answers are directly stated, with arithmetic where arithmetic applies and citations where citations apply.
- [ ] The failure-domain answer names at least two burn-in checks that NVL72 adds that HGX-H100 does not need.
- [ ] A reader can hold this page next to the Chapter 2 content and verify every number.

## Stretch goals

- **GH200 single-superchip contrast.** Add a side-by-side diagram of a GH200 Grace-Hopper node. Show the NVLink-C2C link (900 GB/s cache-coherent CPU↔GPU) and note that per-node GPU count on GH200 designs varies — a dual-Grace-Hopper box has two GPUs on one baseboard, not eight. Call out two design decisions (data-loader staging, KV-cache offload) that change on GH200 vs. HGX-H100.
- **NVL72 power / cooling / rack density caption.** Add a short note on the rack's per-rack power draw and the liquid-cooling implications. This is `project-101` territory and you do not need to be deep here; the goal is to know that the rack-scale NVLink domain has non-trivial facilities constraints.
- **Two-rack NVLink coupling.** NVIDIA has discussed larger-than-72 NVLink domains in future generations. Write a one-paragraph note on what your diagram changes *if* two NVL72 racks are coupled into one NVLink domain. Keep it hypothetical; mark the sentences as speculative.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-102/exercise-02/`:

- `diagram.{png,svg,mmd}` — the rack diagram.
- `README.md` — the budget table, the three answers, and the `mod-106` note.
- `sources.md` — every URL cited.
