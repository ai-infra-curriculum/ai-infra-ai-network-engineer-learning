# AMD Infinity Fabric and MI300X — The Second-Vendor Compare-Point

NVIDIA's NVLink is the dominant intra-node GPU fabric, but it is not the only one you will see in a production AI cluster. The AMD **Instinct MI300X** platform is the second-source credible competitor, and the fabric substrate underneath it — **Infinity Fabric**, extended off-die as **Infinity Fabric Link / xGMI** — is architecturally different from NVLink in ways that matter when you are sizing a collective or triaging a RCCL hang.

This chapter is the **compare-point**. It will not make you an AMD expert; it will make you fluent enough to read an MI300X node topology, translate a bandwidth number to the NVLink equivalent, and know where RCCL's behaviour differs from NCCL's. For depth beyond that, [AMD Infinity Hub documentation](https://www.amd.com/en/developer/infinity-hub.html) and the [ROCm documentation](https://rocm.docs.amd.com/) are the primary sources.

## Motivation: you will be asked about this in the first design review

Two concrete reasons to carry AMD fluency at this level:

1. **Procurement optionality.** Neocloud operators and some hyperscaler pods explicitly dual-source MI300X alongside H100/H200/B200 to manage GPU supply constraints and pricing leverage. Your fabric design needs to accommodate either in a given pod; the rail-optimised wiring is similar but the cable count, the host NIC placement, and the collective-library choice differ.
2. **RCCL ≠ NCCL on real workloads.** [RCCL](https://github.com/ROCm/rccl) is derived from NCCL's API and much of its code structure, but it tunes for Infinity Fabric and PCIe-dominant topologies rather than NVLink-SHARP-dominant topologies. Tuning knobs, default algorithms, and the environment variables that matter are *mostly* but not fully the same. If your runbook is NCCL-only, your MI300X pod runs at half speed and you will be blamed.

The role boundary applies as always: you own the fabric layer. The MI300X *kernel* / HIP / compiler stack is `ai-infra-performance` territory; the MI300X *inference engine* (vLLM-ROCm, TGI-ROCm) is `ai-infra-inference-engineer` territory. What you own is the fabric contract between the two, on AMD hardware.

## Infinity Fabric — a terminology key

AMD's branding is layered and the literature uses the terms inconsistently. Three distinctions matter:

- **Infinity Architecture / Infinity Fabric.** The overarching AMD interconnect design that spans on-die (between CCDs), on-package (between chiplets), and off-package (between sockets, between accelerators).
- **Infinity Fabric Link (IFL) / xGMI.** The *off-die* instantiation. This is what you talk about when you say "GPU-to-GPU bandwidth". xGMI ("eXternal Global Memory Interconnect") is the engineer-facing name on an MI-series spec sheet. It is the AMD counterpart to NVLink at the architectural level.
- **Infinity Fabric on the CPU side.** EPYC CPUs use Infinity Fabric between sockets and between CCDs; that is a classical CPU-fabric concern, not an AI-fabric concern. Mentioned only to disambiguate from the GPU-interconnect sense.

When the AMD product page says "128 GB/s Infinity Fabric per link" and you want to compare against NVLink, assume the context is xGMI unless stated otherwise.

## MI300X — the topology to memorise

The [AMD Instinct MI300X](https://www.amd.com/en/products/accelerators/instinct/mi300/mi300x.html) is the current data-center compare-point to the H100/H200 class of GPU. The platform building block you will meet in BOMs is the **MI300X 8-GPU OAM node** (Open Accelerator Module form factor on an Universal Baseboard, or **UBB**), which is the AMD analogue of an HGX-H100 baseboard.

Key facts you should carry:

- **Eight MI300X GPUs** on a UBB, fully-meshed via xGMI.
- **Seven xGMI links per GPU** — one to each of the other seven GPUs in the mesh. No NVSwitch-equivalent on the OAM baseboard; the mesh *is* the fabric.
- **Per-xGMI-link bandwidth** of 128 GB/s bidirectional. Seven links per GPU gives a per-GPU aggregate of **~896 GB/s bidirectional** (per AMD's published MI300X spec).
- **192 GB of HBM3 per GPU**, which is 2.4× the 80 GB of HBM on an H100. For some workloads (large-context inference, large-MoE expert storage) this HBM advantage dominates — the fabric comparison is only one part of the story.
- **PCIe Gen5 x16 host interface per GPU** — same host-side envelope as an HGX-H100 for NIC and storage.

The headline numerical comparison you will make most often:

| Metric | HGX-H100 (8 GPUs) | MI300X UBB (8 GPUs) |
|---|---|---|
| Intra-node GPU-GPU topology | NVSwitch mesh, 4× NVSwitch3 ASICs | GPU-to-GPU full mesh via xGMI (no switch) |
| Per-GPU interconnect, bidirectional | 900 GB/s | ~896 GB/s |
| Per-GPU HBM | 80 GB HBM3 | 192 GB HBM3 |
| Per-GPU host interface | PCIe Gen5 x16 | PCIe Gen5 x16 |
| In-switch SHARP / NVLS reductions | Yes (NVLS on H100/B200) | No equivalent at the hardware level |

The per-GPU interconnect totals are close enough to call equivalent. The *topology* is not: NVSwitch is a crossbar that gives you full all-to-all at the GPU's link bandwidth; the MI300X mesh gives you full all-to-all because *every* GPU-pair has its own xGMI link, but the bandwidth per pair is one-seventh of the per-GPU total. This changes the way AllReduce and especially all-to-all patterns use the fabric.

### What "full mesh" does and does not buy

On an HGX-H100, a ring AllReduce can have every GPU send to its ring-successor at the GPU's full 900 GB/s bidirectional — because the crossbar routes the traffic. An all-to-all pattern on an HGX-H100 can similarly saturate the switch cross-section.

On an MI300X UBB, a ring AllReduce uses only **one** of each GPU's seven xGMI links at a time — the one to its ring-successor. That link is 128 GB/s bidirectional. The practical per-GPU throughput is therefore constrained to one-link bandwidth for a ring, *not* the 896 GB/s aggregate.

RCCL's default algorithm choices are tuned around this: on MI300X, algorithms that use multiple xGMI links simultaneously (double-tree, tree-based all-to-all, or parallel rings) are more valuable than they are on NVLink, and some workloads see materially different busbw vs. NCCL on H100 of the same tensor size. Do not benchmark MI300X with "NCCL env vars translated 1:1 to RCCL"; the right knobs (`RCCL_` prefix, not `NCCL_`) are documented in the RCCL project README and tuning guide — see [RCCL](https://github.com/ROCm/rccl) and the [ROCm performance docs](https://rocm.docs.amd.com/).

## Host-side wiring — PCIe is still the GPU-to-NIC path

Everything in Chapter 3 about PCIe lane budgets, PCIe switches, and ACS applies to MI300X nodes identically. The usual Pattern B wiring (GPU + rail-NIC on the same PCIe switch) is still the GPUDirect-optimised topology. AMD's equivalent of GPUDirect RDMA is called **ROCm RDMA** (historically **ROCn RDMA**); it uses the same `peerdirect` interface that OFED exposes, and the same ACS gotcha applies.

Verification is similar:

```bash
# AMD's analogue of nvidia_peermem.
lsmod | grep -E 'amdp2p|amdkfd'

# rocminfo / rocm-smi for the GPU side.
rocm-smi --showtoponuma   # toplogy and NUMA

# PCIe link health — same lspci command as Chapter 3.
lspci -vv -s <bdf> | grep -E 'LnkCap|LnkSta'
```

The GPUDirect verification toolchain has an AMD counterpart: `rocm-bandwidth-test` (part of ROCm) covers the host-to-device and device-to-device paths analogous to `nvbandwidth`. `perftest`'s `--use_rocm` flag (recent OFED releases) does the same job as `--use_cuda` for the RDMA path. The *interpretation* against the ceiling is identical: measure, compare to NIC line-rate and PCIe x16 Gen5 limits, chase a path problem if you are below ~90 %.

## RCCL — the specific collective-library implications

RCCL diverges from NCCL in three places you will meet in triage:

1. **Environment variables.** RCCL honours `NCCL_`-prefixed variables for most knobs for compatibility, but the preferred, documented knobs use `RCCL_`. `RCCL_TOPO_FILE`, `RCCL_ALGO`, `RCCL_PROTO` — same ideas, slightly different defaults. See the RCCL README; do not assume NCCL defaults.
2. **No NVLS / SHARP in-switch reduction.** The MI300X mesh does not have an in-switch reducer. Collectives that would on H100 fall back to NVLS for tree-AllReduce run differently on MI300X, with more algorithmic bytes per GPU.
3. **Topology detection.** NCCL on NVIDIA GPUs reads an NVIDIA-authored topology file; RCCL on AMD GPUs reads a ROCm-authored topology file. If `rocm-smi --showtoponuma` is wrong — because of a BIOS or UBB firmware mismatch — RCCL picks the wrong ring and everything else is downstream of that. A healthy MI300X node should show the eight-GPU mesh as one single NUMA-aware group; a split topology is a hardware or firmware ticket.

At the rack scale, AMD does **not** currently have a shipped equivalent to NVL72's single 72-GPU NVLink domain. Multi-node MI300X clusters scale out through the inter-node IB or RoCEv2 fabric starting at the 8-GPU UBB boundary. For workload-plan purposes: assume the "biggest fast fabric" on MI300X is 8, like Hopper, not 72 like Blackwell. <!-- needs-research: AMD has publicly discussed Infinity Fabric extensions and future rack-scale products; keep this to shipped hardware and link to AMD's roadmap announcements in resources.md when a specific product lands. -->

## How to run a comparison properly

If your organisation is dual-sourcing — and many are — the fabric team will be asked to produce apples-to-apples comparisons. Guidance:

1. **Compare at the same per-GPU bandwidth first, not at the same cluster count.** An MI300X UBB and an HGX-H100 have broadly equivalent per-GPU interconnect; the topology difference changes which collectives benefit.
2. **Use `nvbandwidth` on NVIDIA and `rocm-bandwidth-test` on AMD for the raw physical measurement.** They cover analogous paths. Cross-vendor framework-level benchmarks (MLPerf, Hugging Face benchmarks) are higher-level and layer kernel differences on top of fabric differences; keep those in a separate column.
3. **Use `nccl-tests` on NVIDIA and `rccl-tests` on AMD.** Both projects exist at [NVIDIA/nccl-tests](https://github.com/NVIDIA/nccl-tests) and [ROCm/rccl-tests](https://github.com/ROCm/rccl-tests). Match the collective, the datatype, and the message size.
4. **Report the busbw, not just the algbw.** `busbw = algbw × 2(N-1)/N` for AllReduce — it normalises for the ring algorithm so a 16-GPU H100 busbw is comparable to a 16-GPU MI300X busbw. Both test harnesses print both numbers.
5. **Separate the fabric answer from the HBM answer.** If a workload fits in 80 GB on NVIDIA and in 192 GB on AMD without sharding, the HBM capacity lets the AMD system avoid cross-node traffic entirely; this is a *workload* win, not a *fabric* win. Say which it is in the comparison.

## When AMD is the wrong fit

AMD MI300X is the right second source in many designs. There are workloads and operator profiles where it is not:

- **Workloads that depend on SHARP-accelerated AllReduce** (very-large training with aggressive reduction trees) see a bigger NVIDIA win because the switch-side reducer is unique to NVLink.
- **Operators with a mature NCCL-tuned stack** will see a tuning-time cost to re-validate on RCCL. The fabric is capable; the knowledge isn't yet transferred. Plan for that cost.
- **Dense-MoE expert-parallel designs** that exploit the NVL72 72-GPU scale-up do not have an AMD-side equivalent today; a two-UBB (16-GPU) AMD build is not the same thing as a 72-GPU NVLink domain.

Say so in your design memo. The role is to tell the truth about the fabric, not to campaign for a vendor.

## How this connects to the chapters around it

- **Chapter 1 and 2** give you NVIDIA's intra-node and rack-scale fabric model. This chapter inverts it for AMD.
- **Chapter 3** (PCIe / CXL) is vendor-agnostic and applies unchanged to MI300X nodes.
- **Chapter 4** (GPUDirect RDMA) applies with `peerdirect` + ROCm substituting for `nvidia_peermem` + CUDA.
- **`mod-105`** (collectives) picks up RCCL depth; this chapter is the fabric-side *boundary conditions* that RCCL's tuning knobs work within.

## Summary

- MI300X UBB is the AMD counterpart to HGX-H100. Eight GPUs, full xGMI mesh, per-GPU ~896 GB/s bidirectional interconnect. No crossbar switch — the mesh *is* the fabric.
- Ring algorithms on MI300X see per-link bandwidth (128 GB/s), not per-GPU aggregate. RCCL's defaults reflect this; do not port NCCL env vars 1:1.
- PCIe lane planning, GPUDirect verification, and the ACS / IOMMU disciplines of Chapters 3 and 4 apply unchanged to AMD nodes.
- There is no MI300X rack-scale "NVLS equivalent" shipping in 2026. Scale-out starts at the 8-GPU UBB boundary.
- Produce fair comparisons: same per-GPU bandwidth, same collective, same message size, same reporting of busbw.
