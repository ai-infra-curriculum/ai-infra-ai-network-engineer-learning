# exercise-01: AI-Cluster Fabric Stack Diagram

**Estimated effort:** 2 hours

## Objective

Produce a **single-page diagram and traffic-class table** for the fabric stack of a 1024-GPU AI training cluster. The diagram must clearly show all five fabrics covered in `01-the-ai-cluster-fabric-stack.md` — intra-node, inter-node compute, storage, management / OOB, and service / overlay — and annotate each one with its physical layer, dominant protocol, and the module where it is deep-dived.

This exercise is the baseline mental model for the rest of the track. If you cannot produce this diagram cold, the rest of the curriculum will slide off.

## Prerequisites

- Chapter `01-the-ai-cluster-fabric-stack.md` of this module.
- Prereq fluency with classical DC networking primitives (BGP / EVPN-VXLAN / VRFs / LACP — assumed from [`ai-infra-engineer`](../../../../ai-infra-engineer-learning/) if you need a refresher).
- Any diagramming tool you can share — draw.io, Excalidraw, Mermaid, OmniGraffle, or whiteboard-and-phone-camera.

## Problem statement

You are joining a neocloud as the AI Network Engineer for a new 1024-GPU pod:

- 128× 8-GPU H100 nodes.
- Rail-optimised fat-tree, one NIC per GPU.
- Target workload: pre-training and fine-tuning of 7B–70B models with occasional multi-node inference for internal product teams.
- Operator has an Ethernet-centric NetOps team.

Your tech-lead asks you for a one-pager by end of day: "I want the fabric stack on one page, everything labelled, so I can hand this to the capacity-planning team and the security team on Monday."

## Requirements

Your deliverable is **one diagram + one companion table**, together on a single page (letter or A4). The diagram and table must together cover:

### Diagram

1. **Intra-node fabric** — show a representative node with its 8 GPUs, NVLink / NVSwitch interconnect, PCIe path to the NICs, and the 8 rail NICs (one per GPU). Label the NVLink / NVSwitch aggregate bandwidth for your chosen GPU generation and cite your source.
2. **Inter-node compute fabric** — show rail-optimised leaf/spine topology with a notional count of leaves and spines appropriate for 1024 GPUs. Label the fabric type you chose (IB NDR, Spectrum-X RoCEv2, or another justified choice) and the per-link line rate.
3. **Storage fabric** — show whether you ran it dedicated or shared with the compute fabric, and the parallel-FS target (Lustre / WEKA / VAST / DAOS / CephFS / NFS-RDMA, pick one and defend it in the table).
4. **Management / OOB fabric** — show the BMC / IPMI / provisioning plane as a separate pod. Does not need line-rate detail.
5. **Service / overlay fabric** — show the CNI / service / tenant plane as a separate overlay. Does not need line-rate detail.

### Companion table

For each of the five fabrics, one row with these columns:

| Fabric | Physical layer | Dominant protocol / transport | Bandwidth per endpoint | Primary this-module reference | Deep-dive module |
|---|---|---|---|---|---|

Deep-dive modules are the mod-102 … mod-113 entries from this track. Fill the module slug (e.g. `mod-103-infiniband-fabric-engineering`) for each row.

### Written caption

A 150–300 word caption below the diagram that:

- Names the three non-fabric decisions a reader needs to interpret the diagram (operator profile, workload mix, cluster size).
- Flags the single fabric choice most likely to be contested in architecture review (and why).
- Points to the chapter / module reference for each fabric.

## Starter guidance

- Begin by **writing the five-fabric table first** and only then drawing the diagram. The table is the spec; the diagram is a visualisation of it.
- Use the ASCII diagram in `01-the-ai-cluster-fabric-stack.md` as a scaffold, but your version must be a proper diagram, not an ASCII copy.
- Vendor documents to anchor your diagram to:
  - [NVIDIA DGX SuperPOD reference architecture](https://docs.nvidia.com/dgx-superpod/) — IB variant.
  - [NVIDIA Spectrum-X AI Cloud reference](https://docs.nvidia.com/networking/display/spectrumxaicloud) — RoCEv2 variant.
  - [NVIDIA NVLink / NVSwitch product page](https://www.nvidia.com/en-us/data-center/nvlink/) — intra-node fabric.
  - [NVIDIA GPUDirect Storage overview](https://docs.nvidia.com/gpudirect-storage/) — storage fabric path.
- Do **not** invent line rates. Use the vendor spec sheet number and cite it.
- A single-vendor diagram (all-NVIDIA) is fine for this exercise; the vendor-mix variant is covered in `project-101`.

## Acceptance criteria

You pass this exercise if the diagram + table + caption together satisfy **all** of the following:

- [ ] Every one of the five fabrics is drawn and labelled.
- [ ] Rail-optimised structure is visible on the inter-node fabric (one NIC per GPU, leaves dedicated per rail).
- [ ] Per-endpoint bandwidth is cited with a source URL for at least the intra-node and inter-node compute fabrics.
- [ ] The chosen inter-node fabric (IB / RoCEv2 / UET) is declared in the caption with a one-sentence justification tied to operator profile, cluster size, and workload mix.
- [ ] The storage fabric decision (dedicated vs shared) is called out in the caption.
- [ ] The companion table has all five rows filled and points to the right mod-102..mod-113 for each.
- [ ] A naive reader (e.g. an application-team engineer) could use the diagram to find which module to read next for any given fabric question.

## Stretch goals

- Produce the **same diagram for a 32K-GPU hyperscaler build** and sit it side-by-side with your 1024-GPU neocloud design. Call out at least three concrete differences (topology oversubscription, number of pods, storage overlay, tenant isolation strategy).
- Add a **failure-domain colouring** to the diagram — one colour per blast radius (one NIC, one rail, one leaf, one pod, one cluster). You will use this in `mod-109` and `mod-112`.
- Extend the caption to a **one-page "fabric strategy memo"** with a build-vs-buy note and a UET-horizon note (`mod-113`).

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-101/exercise-01/`:

- `diagram.{png,svg,mmd}` — the diagram file.
- `README.md` — the companion table and the written caption.
- `sources.md` — URLs for every cited number.
