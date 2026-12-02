# PCIe Gen5 / Gen6, PCIe Switches, and the CXL Perspective

NVLink gets the dense bandwidth. **PCIe** carries everything else — the NIC, the NVMe storage, the BMC, the management interfaces — and PCIe is where the collective's byte path to the inter-node fabric actually lives. GPUDirect RDMA (Chapter 4) is explicitly "NVLink-domain memory **via PCIe** to the NIC"; a misplanned PCIe topology silently halves your inter-node bandwidth even if the NVLink fabric is flawless.

This chapter teaches you to read a PCIe tree on an AI node, size the lane budget for a GPU-to-NIC path, know what a Broadcom or Microchip PCIe switch adds, and keep one eye on where CXL takes the picture next generation.

## Motivation: PCIe is the forgotten critical path

A typical H100 HGX server with 8 GPUs and 8 ConnectX-7 NICs carries, on paper, 400 GB/s of inter-node bandwidth (8 × 50 GB/s per direction per NIC). On *this generation* that number is sized to roughly match one PCIe Gen5 x16 slot per NIC — 64 GB/s per direction — with headroom for control traffic. But the tree between the GPU and the NIC matters:

- If the GPU and the NIC are on **different PCIe root complexes** (different CPU sockets, or different IOH / host-bridge domains), GPU-to-NIC traffic may have to traverse the inter-socket link (UPI / Infinity Fabric), and in some IOMMU configurations it is forced through CPU memory as a bounce buffer. GPUDirect RDMA performance collapses.
- If the server uses a **PCIe switch** (Broadcom PEX / Microchip Switchtec) to fan out one root port into multiple downstream devices, the switch's internal queueing and the peer-to-peer ACS policy (Access Control Services) determine whether a GPU-to-NIC DMA hairpins back to the host or takes a direct peer-to-peer path.
- If the slot is physically **x16 but electrically x8**, a common BOM mistake, the NIC loses half its bandwidth and you will not see it in the switch counters.

The point: a healthy NVLink topology is *necessary but not sufficient* for a healthy intra-node fabric. The PCIe side matters, and it matters at a different depth than classical DC design — because the traffic class on AI nodes is GPU-initiated DMA at near-line-rate, not CPU-initiated small transfers.

## PCIe line rate and lane budget — the numbers

PCIe doubles its line rate every two generations as a rule of thumb. The per-lane and per-slot numbers you must memorise, from the [PCI-SIG specifications](https://pcisig.com/specifications):

| Generation | Encoding | Per-lane raw (each direction) | Per-lane effective | x16 slot, each direction | x16 slot, bidirectional |
|---|---|---|---|---|---|
| PCIe Gen3 | 8b/10b | 8 GT/s | ~0.985 GB/s | ~15.75 GB/s | ~31.5 GB/s |
| PCIe Gen4 | 128b/130b | 16 GT/s | ~1.969 GB/s | ~31.5 GB/s | ~63 GB/s |
| PCIe Gen5 | 128b/130b | 32 GT/s | ~3.938 GB/s | ~63 GB/s | ~126 GB/s |
| PCIe Gen6 | PAM4 + FLIT + FEC | 64 GT/s | ~7.563 GB/s | ~121 GB/s | ~242 GB/s |
| PCIe Gen7 | PAM4 + FLIT + FEC | 128 GT/s | ~15.125 GB/s | ~242 GB/s | ~484 GB/s |

Three practical consequences:

1. **A ConnectX-7 NDR 400 Gb/s NIC is PCIe Gen5 x16.** 50 GB/s per direction (400 Gb/s / 8) fits comfortably inside a Gen5 x16 slot's ~63 GB/s. A Gen4 x16 slot cannot carry a 400 Gb/s NIC at line rate — the NIC will not deliver its full bandwidth even if every other piece of the system is perfect.
2. **ConnectX-8 / Spectrum-X XDR 800 Gb/s requires PCIe Gen6 x16.** 100 GB/s per direction (800 Gb/s / 8). Gen5 x16 at 63 GB/s cannot carry it; a split x16 at Gen6 can.
3. **An NVMe Gen5 x4 drive delivers ~16 GB/s per direction.** Data-loader pipelines that assumed "100 GB/s per node of NVMe" need either multiple drives or careful lane planning; a PCIe switch between the CPU and the NVMe bay routinely halves the practical number via aggregation.

Gen6 is the generation that matters for AI nodes in 2025–2027. [PCIe 6.0 (2022)](https://pcisig.com/pci-express-6-0-specification) brings PAM4, FLIT-mode, and FEC (forward error correction), which changes the latency profile: PCIe 6.0 has a small but non-zero FEC-induced latency bump. On a GPUDirect RDMA path the bump is in the tens of nanoseconds and does not meaningfully move the budget; for operators planning a strict latency envelope it is worth checking the vendor's published latency numbers.

## The PCIe tree on an AI node — what you must know

A modern dual-socket AI node has, per CPU socket, O(80–128) PCIe lanes directly out of the CPU. These lanes land on:

- **Root ports** on each CPU — the top of the PCIe tree for that socket.
- **Host bridges** or **IO hubs** — in some SKUs a Gen5/Gen6 x16 bundle leaves the root port, hits a bridge, and fans down.
- **PCIe switches** (Broadcom PEX, Microchip Switchtec) — explicit crossbar ASICs that take one upstream x16 and fan out to multiple downstream slots or endpoints.
- **Endpoints** — GPUs, NICs, NVMe drives, BMC, storage HBAs.

Three topology patterns dominate AI-server BOMs:

### Pattern A — direct-attached slots, no PCIe switch

Each GPU and each NIC lands on its own CPU-rooted x16 slot. Clean, low latency, but lane-count constrained — a dual-socket Gen5 CPU gives you roughly 128 lanes per socket, so 8 GPUs + 8 NICs + storage + management saturates the tree. Most HGX-H100 baseboards split this pattern across two sockets.

```text
CPU0 ─ x16 ─ GPU0       CPU1 ─ x16 ─ GPU4
     ─ x16 ─ GPU1            ─ x16 ─ GPU5
     ─ x16 ─ GPU2            ─ x16 ─ GPU6
     ─ x16 ─ GPU3            ─ x16 ─ GPU7
     ─ x16 ─ NIC0            ─ x16 ─ NIC4
     ─ x16 ─ NIC1            ─ x16 ─ NIC5
     ─ x16 ─ NIC2            ─ x16 ─ NIC6
     ─ x16 ─ NIC3            ─ x16 ─ NIC7
```

### Pattern B — PCIe switch per GPU-NIC pair

A PCIe switch (e.g. Broadcom PEX89104 or Microchip Switchtec) takes one upstream x16 from a CPU root port and fans out to one GPU and one NIC. This is the canonical **GPUDirect-RDMA-optimised** topology: the GPU and the NIC are **peer endpoints on the same PCIe switch**, so GPU-to-NIC DMA stays local to the switch without touching the CPU or inter-socket link. This is the physical foundation of rail-optimised design (`mod-106`).

```text
CPU0 ─ x16 ─ [PCIe switch] ─ x16 ─ GPU0
                           ─ x16 ─ NIC0 (rail-0)

CPU0 ─ x16 ─ [PCIe switch] ─ x16 ─ GPU1
                           ─ x16 ─ NIC1 (rail-1)
...
```

### Pattern C — Grace Hopper / GB200 single-socket

A Grace Hopper package has the CPU, the GPU, and NVLink-C2C in one device. The CPU side still hosts PCIe root ports — for the BlueField / ConnectX NICs and the NVMe — but the CPU↔GPU traffic is NVLink-C2C, not PCIe. The PCIe tree is lighter (no CPU-to-GPU lanes needed), which frees lanes for more NICs or more NVMe.

## PCIe switches — why they exist on AI nodes

PCIe switches do three things that matter for AI:

1. **Fan out a lane budget.** One CPU x16 → two or four downstream x16 slots. Necessary when the CPU's lane budget is less than the sum of the endpoints.
2. **Peer-to-peer routing without CPU involvement.** Two devices on the same switch can DMA to each other — "PCIe P2P" — as long as the switch allows it. This is what makes a GPU-to-NIC path *not* go through host memory.
3. **ACS and segmentation knobs.** The switch exposes **ACS (Access Control Services)** per downstream port. ACS can *prevent* peer-to-peer routing — which is desirable for IOMMU isolation in multi-tenant VMs, and *un*desirable for GPUDirect RDMA on a single-tenant AI node.

The two primary silicon vendors you will meet in BOMs:

- **Broadcom PEX series** — the dominant supplier for high-port-count AI PCIe switches. See the [Broadcom PCIe switches](https://www.broadcom.com/products/pcie-switches-retimers/pcie-switches) product line.
- **Microchip Switchtec** — second-source with strong presence in storage-dense and server-dense SKUs. See the [Microchip Switchtec](https://www.microchip.com/en-us/products/interface-and-connectivity/pcie-switches) product line.

You do not need to memorise part numbers. You *do* need to know that the PCIe switch is a programmable device: its ACS, its hot-plug behaviour, its DPC (Downstream Port Containment), and its peer-to-peer routing can all be misconfigured. Chapter 4 and Exercise 04 drill the ACS / IOMMU / P2P verification steps.

### ACS and the GPUDirect gotcha

A canonical GPUDirect RDMA failure mode: the GPU and the NIC are on the same PCIe switch, GPUDirect is enabled in software, but ACS peer-to-peer redirection is **enabled** on the downstream ports. Every GPU-initiated DMA to the NIC gets reflected up to the root complex, bounced through system memory, and sent back down to the NIC. The link looks healthy. The counters look healthy. The bandwidth is 4–8× lower than it should be and nobody can see why.

The [NVIDIA GPUDirect RDMA developer docs](https://docs.nvidia.com/cuda/gpudirect-rdma/) explicitly flag this. Known-good configuration is ACS **disabled** on the downstream ports in the GPU-to-NIC path (or configured to pass peer-to-peer without upward redirection). On Linux this is typically done at boot via a kernel command-line option or a PCIe post-init script. Exercise 04 asks you to verify it.

## The NVLink vs PCIe balance — what traffic goes where

In a modern GPU node, the fabric split is:

| Traffic | NVLink / NVSwitch | PCIe |
|---|---|---|
| GPU ↔ GPU (same baseboard / rack) | **Yes** — primary path | PCIe P2P fallback, rare on HGX |
| GPU ↔ NIC | No | **Yes** — GPUDirect RDMA path |
| GPU ↔ NVMe storage | No | **Yes** — GPUDirect Storage path |
| GPU ↔ CPU memory (non-GH200) | No | **Yes** — classical `cudaMemcpy` path |
| GPU ↔ CPU memory (GH200 / GB200) | **NVLink-C2C** — cache-coherent | PCIe is the fallback, rarely used |
| CPU ↔ NIC | No | **Yes** |
| CPU ↔ storage | No | **Yes** |

Two rules follow:

1. **Any path involving the NIC or storage *will* traverse PCIe.** Tuning NVLink while ignoring the NIC's PCIe path is a common mistake. A ConnectX-7 running in a Gen4 slot is a ConnectX-5. A GPUDirect RDMA path with ACS-redirect on is CPU-bounce. Check the physical link width and link speed with `lspci -vv`.
2. **The PCIe lane budget is the *bottleneck of the slow fabric*.** The GPU-to-NIC bandwidth ceiling is `min(PCIe link bw, NIC line rate)`. In Gen5 with a 400 Gb/s NIC these match up; in Gen6 with an 800 Gb/s NIC they match up only if the slot is Gen6; in any mismatch the lower one wins.

### lspci quick-reference — reading the tree

```bash
# List the PCI devices with hierarchy. Each GPU and each NIC should appear.
lspci -tv

# For a specific device, read the link capabilities and the trained link status.
lspci -s 0000:17:00.0 -vv | grep -E 'LnkCap|LnkSta'
# LnkCap: Speed 32GT/s, Width x16   ← what the device can do
# LnkSta: Speed 32GT/s, Width x16   ← what it is actually doing

# Find the ACS state on a bridge / switch upstream of a GPU-NIC pair.
lspci -s 0000:15:00.0 -vv | grep -E 'ACSCap|ACSCtl'
```

If `LnkSta` is lower than `LnkCap` — Width x8 when Cap is x16, or Speed 16 GT/s when Cap is 32 GT/s — something retrained the link down. This is a hardware or BIOS issue; the symptom in a benchmark is a "bandwidth is 50 % of ceiling" number with no obvious cause. Exercise 03 teaches you to find these.

## CXL 3.x and the next-generation picture

**CXL (Compute Express Link)** is a cache-coherent protocol layered on the PCIe physical layer. Three device "types" are specified; the two that matter to this role in the medium term are:

- **CXL.io** — the PCIe discovery and configuration layer, present on every CXL device.
- **CXL.cache** — accelerator caching of CPU memory, cache-coherent.
- **CXL.mem** — the host (or accelerator) accessing a remote memory tier as if it were local memory, cache-coherent.

CXL 2.0 (2020) added memory pooling. **CXL 3.0 (2022)** and **CXL 3.1 (2023)**, see [CXL Consortium specifications](https://computeexpresslink.org/resources/), add:

- **Multi-level switching** — CXL fabrics, not just CXL devices on a PCIe root.
- **Global fabric-attached memory (GFAM)** — tiered memory pools at rack scale, accessible with CXL semantics.
- **Peer-to-peer across the CXL fabric** — devices can address each other coherently.

CXL 3.x runs on the **PCIe 6.0 PHY**, so the physical lane budget we just sized for PCIe is also the CXL lane budget. From your perspective in this role, four claims are worth internalising:

1. **CXL is not NVLink.** NVLink is a GPU-vendor proprietary intra-system fabric. CXL is a cross-vendor industry memory-and-accelerator fabric. They compete and complement in different ways; today they do not interoperate.
2. **CXL.mem is primarily a CPU-memory tiering story on this generation of AI nodes.** Host-memory pools backed by CXL.mem let the CPU see large shared pools; the GPU does not directly address them in production yet. Hyperscaler memory-pooling papers (see `resources.md`) are the current state of the art.
3. **CXL 3.x's GFAM is on the horizon for data-loader and parameter-server patterns.** A shared, coherent memory pool accessible from multiple compute nodes is a plausible substrate for very-large-MoE expert storage, parameter-server-style training, and distributed KV-cache. None of this is mainstream yet in 2026; expect vendor pilots.
4. **For the fabric engineer, CXL mostly shows up as PCIe-plus-protocol.** The lane planning, the switch BOM (Broadcom and Microchip now also do CXL switches), and the IOMMU / ACS discipline are the same discipline you apply to PCIe — with a new coherence layer on top.

The [CXL 3.1 specification](https://computeexpresslink.org/resources/) is the primary source. `mod-113` revisits CXL from a vendor-engagement and roadmap angle.

## How this connects to the chapters around it

- **Chapter 1 and 2** set the intra-node NVLink side of the fabric.
- **Chapter 3 (this chapter)** sizes the PCIe side — the critical path for *every GPU-to-NIC byte and every GPU-to-storage byte*.
- **Chapter 4** uses this to verify GPUDirect RDMA end-to-end — NVLink to PCIe to NIC to the inter-node fabric.
- **`mod-106`** reuses the Pattern B (switch-per-GPU-NIC-pair) wiring to justify rail-optimised leaf/spine design.
- **`mod-108`** reuses the same lane-counting discipline for GPUDirect Storage and NVMe tiers.

## Summary

- PCIe generation and lane width set the GPU-to-NIC and GPU-to-storage ceilings. A 400 Gb/s NIC needs Gen5 x16; an 800 Gb/s NIC needs Gen6 x16. Mismatches silently halve the bandwidth.
- The PCIe tree matters. A GPU and a NIC on the same PCIe switch, with ACS peer-to-peer configured to pass, is the GPUDirect-RDMA happy path. A GPU and a NIC on different root complexes, or ACS blocking P2P, is the slow path.
- Broadcom PEX and Microchip Switchtec are the two PCIe-switch silicon vendors you will meet in BOMs; the ACS and peer-to-peer routing knobs on them are a P1 configuration item on every build.
- `lspci -vv` is the first command to read the tree. Confirm `LnkSta` matches `LnkCap` on every GPU, every NIC, every NVMe.
- CXL 3.x reuses the PCIe 6.0 PHY, extends into memory pooling and fabric-attached memory, and is the next-generation topic — but on 2026-vintage AI nodes it is still mostly a CPU-memory tiering feature, not an accelerator-fabric feature.
