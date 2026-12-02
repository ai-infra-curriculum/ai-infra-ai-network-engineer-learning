# NVLink at Rack Scale — NVL72 and the NVLink Switch System

Chapter 1 ended inside the 8-GPU HGX baseboard. This chapter steps outside the chassis. The boundary between "intra-node" and "inter-node" used to be the baseboard; on Blackwell it is the rack. The **NVLink Switch System** (NVLS, sometimes written "NVLink Switch System" in product material and reused as the "NVLink SHARP" acronym at the collective-communication layer — they are two different things) turns a full rack of 72 Blackwell GPUs into a single all-to-all NVLink domain at 1.8 TB/s per GPU. Similarly, the Grace Hopper **NVLink-C2C** chip-to-chip link makes the CPU and the GPU memory-coherent partners rather than DMA peers.

If you are reading a GB200 NVL72 bill-of-materials or a GH200 cluster design, you will meet both. This chapter teaches you to read them.

## Motivation: the rack becomes the fault domain

An HGX-H100 node is one baseboard, one 8-way NVLink domain. The inter-node fabric starts the moment a byte leaves that baseboard. A **GB200 NVL72** rack is one 72-GPU NVLink domain — the inter-node fabric starts the moment a byte leaves the *rack*. That is a different world:

- The tensor-parallel degree you can hide inside the fast fabric jumps from **8** to **72**. A 70B-class model previously *had to* exit NVLink for any TP > 8; on NVL72 it does not.
- The failure domain for an NVLink-switch fault grows from "one node, 8 GPUs" to "one rack, 72 GPUs". You now have rack-scale blast radius inside a fabric that used to be chassis-scale.
- The NVLink switch itself leaves the baseboard and lives in dedicated **switch trays** inside the rack. Cabling matters. Optics vs. copper matters. Power and cooling matter.
- The mental map at `mod-106` (topology engineering) changes: the "node" in rail-optimised topology is now the rack, and the inter-rack fabric is the "scale-out" fabric sitting *above* NVLS.

This is what the industry calls "scale-up" (NVLink Switch System, ICI on TPU pods, Infinity Fabric on an OAM tray — single-fabric large-GPU domains) vs. "scale-out" (InfiniBand / RoCEv2 across pods). Your job starts to care about *both* axes.

## GB200 NVL72, by the numbers

A single **GB200 NVL72 rack** is the rack-scale product that shipped as the reference build for the Blackwell generation. The high-level parts list (per [NVIDIA GB200 NVL72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/)):

- **72 Blackwell GPUs.** Each is one half of a GB200 "superchip" package (two B200 GPUs + one Grace CPU per package; 18 packages per rack).
- **36 Grace CPUs.** One per GB200 package.
- **18 compute trays.** Each tray is two GB200 packages (so 2× Grace + 4× B200).
- **9 NVLink switch trays.** Each tray contains **two NVSwitch-4 ASICs**, for **18 NVSwitch-4 ASICs per rack** total.
- **A copper NVLink cartridge / cable harness** connecting the compute trays to the switch trays over the rack backplane.

The bandwidth claim NVIDIA publishes for the rack is **130 TB/s of all-to-all NVLink bandwidth** inside the 72-GPU domain. That number is derived cleanly from the parts list: 72 GPUs × 1.8 TB/s per GPU bidirectional, converted and halved to an all-to-all bisection number, gives you the published figure. [NVIDIA GB200 NVL72 datasheet](https://www.nvidia.com/en-us/data-center/gb200-nvl72/) is the primary source; `resources.md` has the links.

### What "all-to-all" buys you, in collectives terms

Inside the 72-GPU NVLink domain every pair of GPUs sees the full per-GPU NVLink-5 bandwidth, routed through the NVSwitch-4 mesh in the switch trays. For collective-communication purposes:

- **Tensor-parallel groups of up to 72** fit inside one NVLink domain. This is the single biggest workload-plan change the industry has seen since DGX-2. Mixture-of-experts expert-parallel groups and larger pipeline stages likewise.
- **A ring AllReduce on 72 Blackwell GPUs** has 71 ring hops but each hop at the full 1.8 TB/s per GPU, inside NVLS. The algorithmic byte-count is `~2 × 71/72 × S` per GPU; the floor is still "1.75 S / per-GPU-unidirectional-ceiling" — and the per-GPU unidirectional ceiling is now 900 GB/s one direction on NVLink-5 (half of the 1.8 TB/s bidirectional).
- **NVLS-accelerated collectives** (SHARP-in-NVSwitch, surfaced to NCCL as `NCCL_ALGO=NVLS` and `NVLSTree`) can push the effective bytes-per-GPU below the ring baseline by doing the reduction inside the switch. The exact boundary is `mod-105` territory; here, just note that the hardware now supports it at rack scale, not just on the 8-GPU baseboard.

### What NVL72 does *not* change

- **Inter-rack traffic still goes out an RDMA NIC.** Each GB200 compute tray hosts BlueField / ConnectX NICs that face the IB or Spectrum-X RoCE fabric to the next rack. A 72-GPU rack is *one node* to the inter-node compute fabric; `mod-103` / `mod-104` depth still applies the moment you cross the rack boundary.
- **The rack is a failure domain.** One NVSwitch tray outage can degrade the all-to-all property; two can partition the NVLink domain. Treat NVL72 switch-tray redundancy and hot-swap behaviour as a P0 reliability topic, not a nice-to-have.
- **Cable BOM becomes material.** The NVL72 copper NVLink harness is a non-trivial piece of mechanical engineering with its own validated bend radius, pull tension, and insertion-force budget. If the design is wrong the fabric is wrong. `project-101` revisits this.

## GH200 — the superchip and NVLink-C2C

The other NVLink-shaped product you will meet is the **GH200 Grace Hopper Superchip** (and by extension the Grace-Grace and GB200 Grace-Blackwell variants). Here the NVLink technology is applied at a different scale: inside one package, between the CPU and the GPU. Primary source: [NVIDIA Grace Hopper Superchip whitepaper](https://resources.nvidia.com/en-us-grace-cpu/nvidia-grace-hopper) and the GH200 product page.

- **NVLink-C2C (chip-to-chip).** A dedicated **900 GB/s bidirectional** link between the Grace CPU and the Hopper GPU in a single package. Seven times the bandwidth of a PCIe Gen5 x16 slot, and — the key point — **cache-coherent**. The GPU and the CPU share an address space that the memory subsystem understands, not just an IOMMU-mapped DMA region.
- **Address-translation implications.** With NVLink-C2C the GPU can access CPU memory (LPDDR5X on Grace) with coherent semantics; the CPU can access GPU HBM. `cudaMalloc` and `malloc` coexist meaningfully for the first time in a datacenter product.
- **What it does *not* buy.** It does not change the inter-node fabric story. A GH200 cluster still needs an RDMA NIC per GPU and still uses NCCL on top of InfiniBand or RoCE to talk to the next node. NVLink-C2C is strictly a host/accelerator boundary feature.

### How NVLink-C2C changes fabric reasoning

Three concrete effects you should know:

1. **GPUDirect-style patterns can simplify.** Classic `cudaMemcpy` host-to-device goes over PCIe. On GH200 the equivalent coherent access goes over NVLink-C2C at 7× the bandwidth. Data-loader design that used to pre-pin host staging buffers into pinned CUDA memory can now in principle do coherent access instead — the staging strategy is a `training-pipeline-engineer` (level 30) decision, but the fabric budget changed and you own that budget.
2. **CPU-memory tier for KV-cache and offload becomes viable.** FSDP full-shard offload, long-context inference KV offload to CPU, and large-MoE expert memory (which used to be prohibitively slow across PCIe) have a realistic bandwidth path on GH200. Whether to use it is an inference-engineer / training-pipeline-engineer decision; whether the budget *allows* it is your read.
3. **GH200 single-superchip nodes are a distinct SKU.** A GH200 "node" can be one superchip (one GPU) or a dual-Grace Hopper box; it does *not* auto-translate to an 8-GPU HGX pattern. When you read a GH200 cluster diagram, confirm the per-node GPU count before you reason about intra-node NVLink — in many GH200 designs there is no NVSwitch at all, and multi-GPU scale is entirely the IB/RoCE problem.

## Scale-up vs. scale-out — the taxonomy you need

A GB200 NVL72 rack is a **scale-up** fabric: one tightly-coupled NVLink domain, 72 GPUs, 130 TB/s bisection, rack-scoped. An inter-rack InfiniBand or RoCEv2 fabric is **scale-out**: looser coupling, O(10³–10⁴) GPUs, 400–800 Gb/s per endpoint, cluster-scoped.

Three rules to apply the taxonomy:

1. **The scale-up domain sets the biggest *fast* parallel group.** On Hopper that is 8 (one HGX baseboard). On Blackwell NVL72 that is 72 (one rack). On a future NVL288-class product that will be larger. The workload planner's first decision is what fits inside this domain; your job is to tell them where the domain ends.
2. **The boundary between scale-up and scale-out is where the collective algorithm changes.** NCCL's hierarchical algorithms — ring-of-rings, two-tree, PXN — exist to let intra-domain traffic use NVLink and inter-domain traffic use IB/RoCE. The hop count changes at this boundary; the byte-count changes; the latency jumps by one to two orders of magnitude.
3. **The scale-up fabric's failure mode is different.** A degraded NVLink inside a rack is a hardware ticket; the training job will usually complete but slower. A degraded link on the inter-rack fabric can cause PFC storms, head-of-line blocking, or NCCL hangs that stall thousands of GPUs. You care about both, but the *symptoms* read differently — Chapter 5 of `mod-109` is where this depth lives.

## Future direction — NVL288 and the trend line

NVIDIA has publicly discussed larger NVLink domains beyond NVL72 (rack-scale and multi-rack scale-up). The *shape* of the trend — that scale-up domains keep growing, that more TP / EP / PP fits inside the fast fabric, that the inter-rack fabric's role shrinks on each generation — matters more than the exact number of the moment. <!-- needs-research: specific NVL288 or "Rubin" rack-scale product details beyond the Blackwell generation are vendor roadmap items; keep to publicly-announced docs and avoid committing to specific port counts / GPU counts here. -->

Two-rack-coupled NVLink domains (NVL72-pair variants) and the eventual multi-rack scale-up are the direction, and your fabric design should budget cable density and power for a rack that is a "node" in every meaningful sense.

## How to read an NVL72 / GH200 topology, operationally

The tooling is a superset of Chapter 1's:

- **`nvidia-smi topo -m`** still works — on an NVL72, every pair of the 72 GPUs should report full NVLink-5 connectivity through the switch trays.
- **BMC / switch-tray health.** Each NVLink switch tray exposes BMC-reachable health (link counters, temperature, power draw). This is the rack-scale equivalent of the baseboard-level diagnostic; a rack-scale operator will have a vendor-supplied dashboard for the 18 NVSwitch-4 ASICs in each NVL72.
- **NVLS SHARP state on switch.** The in-switch SHARP tree state is NCCL's view, not purely a fabric view. If `NCCL_DEBUG=INFO` shows NVLS enabled but the switches report no SHARP sessions, the fabric is up but SHARP is not being used — which is a `mod-105` tuning question. You own the "is the fabric healthy?" half of that.

## Boundary with `mod-103` / `mod-104` / `mod-106`

- **`mod-102` (this module).** NVLink Switch System inside the rack; NVLink-C2C inside the superchip. Rack-scale reads at the triage level.
- **`mod-103` (InfiniBand).** The inter-rack fabric on an NVL72 build. Each NVL72 rack hosts BlueField / ConnectX NICs that face a Quantum-X800 or Spectrum-X spine; that fabric's engineering is there, not here.
- **`mod-104` (RoCEv2).** Same boundary if the operator chose Ethernet for scale-out.
- **`mod-106` (topology engineering).** Rail-optimised design at the inter-rack layer, including rack-as-node reasoning on NVL72. The cable-count BOM and rail planning lives there; the "how many GPUs can I put in one fast domain" answer is here.

## Summary

- The scale-up fabric moved from the baseboard to the rack in the Blackwell generation. NVL72 is one 72-GPU NVLink domain at 1.8 TB/s per GPU and roughly 130 TB/s bisection.
- GH200 and GB200 bring NVLink-C2C — 900 GB/s cache-coherent CPU–GPU — to the host/accelerator boundary; the data-loader and KV-offload strategies that used to be PCIe-bound are now NVLink-C2C-bound.
- Scale-up (NVLink domain) sets the ceiling on the fastest parallel group. Scale-out (IB/RoCE between racks) sets the ceiling on cluster size. Every collective algorithm choice sits on that boundary.
- Rack-scale NVLink means rack-scale fault domains and rack-scale cabling. Project 101 will ask you to design against both.
