# exercise-03: PCIe Gen5 / Gen6 Lane Budget

**Estimated effort:** 2 hours

## Objective

Produce a **PCIe lane-budget worksheet** for an AI node BOM: for a given generation (Gen5 or Gen6), lay out which PCIe lanes feed which devices (GPUs, NICs, NVMe, BMC), identify the critical GPU-to-NIC path for GPUDirect RDMA, and spot the places a mismatch (slot width, link generation, ACS policy) would silently halve throughput.

By the end you should be able to read `lspci -vv` on a strange node and say in one minute: "the NICs on this box are running at Gen5 x16 and have ACS P2P passing, so GPUDirect should work; the NVMe bay is Gen5 x4 per drive and is aggregated through a Microchip switch, which caps the data-loader at ~16 GB/s per drive".

## Prerequisites

- Chapter `03-pcie-lanes-switches-cxl.md`.
- Access to a Linux host with `lspci`, `dmidecode`, and (for the stretch goal) a real AI-server BIOS config export. Any modern dual-socket x86 workstation works for practising the `lspci` commands; the AI-specific layout is a paper exercise.
- Optional: an AI-server vendor datasheet showing the PCIe topology (Dell XE9680, Supermicro AS-8125GS-TNHR, Lenovo SR685a V3, or similar HGX-H100 OEM — all publish PCIe block diagrams).

## Problem statement

Your platform peer hands you the PCIe block diagram for a prospective HGX-H100 purchase from a new OEM. The diagram shows: dual-socket EPYC Genoa, 8× HGX-H100 GPUs, 8× ConnectX-7 NDR NICs (one per rail), 10× NVMe Gen5 x4 drives, a BMC, and a handful of Broadcom PEX89104 PCIe switches wired between the CPU root ports and the endpoints.

They ask: "Tell me whether this BOM can actually deliver line rate on the 8× 400 Gb/s NICs with GPUDirect RDMA from every GPU. If not, what is wrong and how do we fix it?"

Build the worksheet that answers this.

## Requirements

Your deliverable is **a single worksheet** (markdown or spreadsheet), with the following:

### 1. The lane budget

A table with one row per device, showing:

| Device | Count | Per-device PCIe link (gen × width) | Total lanes consumed | Expected bandwidth each direction |
|---|---|---|---|---|

Include every GPU, every NIC, every NVMe, and the BMC. Sum the lanes and compare against the total available CPU lanes for your chosen EPYC (or Xeon) generation. Cite the CPU spec sheet for the available lane count; cite the device spec sheets for the link widths.

### 2. The GPU-to-NIC path audit

For each GPU-NIC pair (rail 0 through rail 7), describe:

- Which PCIe switch (if any) each pair sits on.
- Whether the GPU and the NIC share the same root complex / switch.
- The required ACS P2P configuration on the downstream ports.

Call out any pair that is split across a CPU-CPU boundary and explain why that is a GPUDirect-RDMA problem.

### 3. The commands and expected output

Write out the exact `lspci` commands you would run on the live node to verify:

- Every GPU is `LnkSta: Speed 32GT/s, Width x16` (Gen5 x16).
- Every NIC is `LnkSta: Speed 32GT/s, Width x16` (Gen5 x16).
- The ACS state on the downstream ports between each GPU and its rail NIC.

For each command, show the output on a *healthy* node and on an *unhealthy* node (e.g. a Gen5 slot trained down to Gen4). Annotate what you would do for each outcome.

### 4. The bottleneck summary

A short section (one or two paragraphs) answering the tech-lead's question directly:

- Can this BOM deliver line rate on all 8 NICs with GPUDirect RDMA?
- If yes, state the configuration items (ACS, IOMMU mode, kernel command-line) that must be correct at boot time.
- If no, state exactly which slot / switch / policy is wrong and what the fix is.

## Starter guidance

- The ConnectX-7 NDR 400 Gb/s NIC needs Gen5 x16; a mislabelled "x16 slot" that is electrically x8 is a classic gotcha. Do not assume the vendor's block diagram is honest; the exercise is about learning to question it.
- EPYC Genoa publishes 128 lanes per socket with a specific split between on-package and inter-socket (xGMI). On a dual-socket build, inter-socket traffic eats bandwidth; any GPU-to-NIC path that crosses the socket boundary is suspect. Confirm from AMD's spec sheet, not from memory.
- `lspci -tv` shows the tree; `lspci -vv -s <bdf>` shows the capabilities and current state of one device. Both are needed for a real audit.
- For the ACS section: the key `ACSCtl` bits are `SrcValid`, `TransBlock`, and `P2P Request Redirect` / `P2P Completion Redirect`. P2P Request Redirect = `Enabled` is the usual "GPUDirect is silently off" case.

## Acceptance criteria

You pass if:

- [ ] The lane budget table is complete, with cited CPU lane count, device link widths, and a bottom-line sum.
- [ ] Each of the 8 GPU-to-NIC pairs is analysed for same-switch vs. cross-switch vs. cross-socket routing.
- [ ] The `lspci` commands produce (on paper) correct LnkCap/LnkSta and ACSCtl output, and the healthy vs. unhealthy annotation is present for at least two cases.
- [ ] The bottleneck summary answers the tech-lead's question with a clear yes / no and a specific action list.
- [ ] A reader could take this worksheet to the vendor and have a precise conversation about the BOM.

## Stretch goals

- **Gen6 / 800 Gb/s NIC.** Redo the entire worksheet assuming ConnectX-8 / Spectrum-X XDR-800 NICs on PCIe Gen6. Does the lane count still fit on a single socket? Does Gen6's FEC latency change any of your answers? Cite the [PCIe 6.0 spec](https://pcisig.com/pci-express-6-0-specification).
- **NVMe fan-out.** Pick a storage design: 10× NVMe Gen5 x4 drives on a single PCIe switch vs. distributed across two switches. Compute the aggregate storage bandwidth and identify the oversubscription point. Compare to the NIC-side bandwidth to find where a checkpoint flush would stall the data loader.
- **CXL.mem row.** Add one row for a hypothetical CXL.mem device on the same PCIe fabric. Does it compete for lanes with the NICs? Which switches does it attach to? What does its presence change about the IOMMU plan?

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-102/exercise-03/`:

- `lane-budget.md` (or `.xlsx` with a sibling `.md` summary) — the worksheet.
- `lspci-samples.md` — the sample healthy and unhealthy outputs.
- `sources.md` — URLs for all cited spec sheets.
