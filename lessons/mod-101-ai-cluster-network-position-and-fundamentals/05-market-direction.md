# Reading the Market — Hyperscaler, Neocloud, Enterprise, HPC

A fabric decision made in a vacuum ages badly. A fabric decision anchored to **what operators like you are actually shipping** ages well. This chapter is the market scan — four operator segments, what they are deploying today, where they are heading, and what each one tells you about your own build.

The segments:

1. **Hyperscalers** — AWS, Microsoft Azure, Google Cloud, Oracle Cloud, Meta.
2. **Neoclouds** — CoreWeave, Lambda, Crusoe, Nebius, Lepton, Scaleway, Nscale, and their peers.
3. **Enterprise** — the Fortune 1000, G-SIB banks, pharma, automotive, retail with their own GPU capacity.
4. **HPC centres** — national labs (ORNL, ANL, LANL, LLNL), the European exascale sites, academic supercomputers.

Each segment has a different cost function, risk tolerance, time horizon, and vendor politics, and each lands on a different fabric default.

> Factual claims below reference **public** vendor references, engineering blogs, and standards bodies. Where a specific number is not in the public record at authoring time, it is marked with `<!-- needs-research: ... -->` rather than guessed.

## Hyperscalers — Ethernet-family consensus at the top

The public pattern is clear: **above ~10K GPUs the hyperscaler consensus is Ethernet-family, not InfiniBand.**

- **AWS.** EFA (Elastic Fabric Adapter) with the SRD transport ([ICPP 2020 paper](https://ieeexplore.ieee.org/document/9150418)). UltraCluster scales into the tens of thousands of GPUs on P5 / P5e / later generations. NCCL on AWS plugs in through [`aws-ofi-nccl`](https://github.com/aws/aws-ofi-nccl) → libfabric → SRD. The transport is custom; the wire is Ethernet.
- **Microsoft Azure.** The NVIDIA-GPU AI supercomputers are InfiniBand — each [ND H100 v5](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ndh100v5-series) and ND H200 v5 VM has 8× 400 Gb/s ConnectX-7 adapters on Quantum-2 NDR for 3.2 Tb/s per VM, and the [ND GB200 v6 / GB300 NVL72 clusters for OpenAI](https://blogs.nvidia.com/blog/microsoft-azure-worlds-first-gb300-nvl72-supercomputing-cluster-openai/) ride NVIDIA Quantum-X800 800 Gb/s InfiniBand. Separately, Microsoft's [RDMA-for-Azure-Storage work (NSDI 2023)](https://www.microsoft.com/en-us/research/publication/empowering-azure-storage-with-rdma/) documents DCQCN-tuned RoCEv2 for the storage back-end, and the custom Maia accelerator fabric uses an Ethernet-based packet-spraying transport — but the headline NVIDIA GPU training fabric is InfiniBand.
- **Google Cloud.** Google's datacenter fabric is [Jupiter / Aquila](https://research.google/pubs/aquila-a-unified-low-latency-fabric-for-datacenter-networks/) at the DC-wide layer; A3 and A3-mega GPU instances use TPU-adjacent custom networking patterns. Google does not sell IB at the public cloud layer; the pattern is custom Ethernet + custom transport.
- **Oracle Cloud Supercluster.** RoCEv2 at scale, Spectrum-X alignment and vendor partnerships. Supercluster scales into the tens of thousands of GPUs and hosts frontier-lab workloads.
- **Meta.** The 2024 [*RDMA over Ethernet for Distributed AI Training at Meta Scale*](https://engineering.fb.com/2024/08/05/data-center-engineering/roce-network-distributed-ai-training-at-scale/) post describes the 24K-GPU RoCEv2 fabric and its sibling IB cluster. Meta is the single most-public hyperscaler evidence that RoCEv2 at hyperscaler scale is engineerable. Meta is also a visible member of the UEC.

**What this tells you.**

- At hyperscaler scale, the fabric is strategic, not just technical: the operator wants control of the transport, the switch silicon, and the pace of innovation. That is why custom transports (SRD, Aquila, UET) exist alongside RoCEv2.
- Every hyperscaler is a public **UEC member or sympathetic to UEC.** Expect UET-capable builds through the latter half of the decade.
- InfiniBand retains a role in **internal research clusters and specialised partitions** (Meta RSC started on IB), but new-build hyperscaler production fabrics are Ethernet-family.

## Neoclouds — Spectrum-X and vendor-integrated RoCE dominate

Neoclouds (CoreWeave, Lambda, Crusoe, Nebius, Lepton, Scaleway, Nscale, and a growing cohort) are "GPU-first clouds" selling training and inference capacity, usually at hyperscaler-adjacent scale but with less of their own networking engineering team.

- The prevailing pattern is **vendor-integrated turnkey**, biased toward NVIDIA Spectrum-X RoCEv2.
- Some neoclouds also offer **InfiniBand** SKUs for buyers who insist on it (particularly frontier-lab-adjacent customers who want SuperPOD-style predictability).
- Deployment timelines are tight; neoclouds live or die on how fast they can turn new GPU generations into revenue. This favours **vendor-integrated stacks** — there is no time to build DCQCN tuning cookbooks from scratch per generation.
- Public references include NVIDIA case studies for CoreWeave, Lambda, Crusoe, and others, plus each cloud's own architecture blog posts and reference-design pages.

**What this tells you.**

- Expect your neocloud customer to be running Spectrum-X on Blackwell / Hopper, often alongside an IB SKU for the picky customers.
- The build-vs-buy question tilts toward **buy** (vendor-integrated) because the neocloud's engineering edge is scheduling + utilisation + GTM, not fabric differentiation.
- UET-capable neocloud builds will appear as soon as the vendor-integrated UET stacks are available.

## Enterprise — DGX SuperPOD dominates, Spectrum-X for Ethernet shops

Enterprise buyers (banks, pharma, automotive, media, retail) buy GPUs to train internal models or run production inference for internal products. They are the lowest-tolerance for operational risk.

- **DGX SuperPOD (InfiniBand)** is the dominant reference. [SuperPOD](https://docs.nvidia.com/dgx-superpod/) is sold as a vendor-integrated solution with sizing / cabling / qualification scripts. Base Command Manager is the canonical cluster manager for this segment.
- **Spectrum-X** is the Ethernet alternative for enterprises that insist on an Ethernet operating model (because the rest of the DC is Ethernet, the NetOps team runs BGP/EVPN, and the organisation is not willing to staff a separate IB skillset).
- **Rolling your own** on an open RoCEv2 stack is rare in enterprise unless the organisation has unusual networking depth. A G-SIB bank building a captive training cluster is a plausible exception.

**What this tells you.**

- Enterprise design reviews default to IB SuperPOD unless the customer cannot operate IB. Be prepared with the deferral-contract argument from Chapter 3 if asked why.
- UET adoption in enterprise is **slow** — enterprise buyers want vendor-integrated turnkey, so they will adopt UET when NVIDIA / Arista / Cisco / Juniper sell them a UET-capable DGX-POD-equivalent, not before.

## HPC centres — InfiniBand and Slingshot

National labs and university HPC centres are a parallel universe. Their scope overlaps with AI but their workload mix is broader — climate, physics, bio, chem, MD, and AI.

- **InfiniBand** (HDR, NDR, XDR; Quantum or Mellanox-predecessor) is still the default for AI-adjacent HPC partitions.
- **[HPE Cray Slingshot](https://www.hpe.com/psnow/doc/a50002677enw)** is the proprietary Ethernet-based interconnect for the exascale systems — Frontier (ORNL), El Capitan (LLNL), Aurora (ANL; uses a different interconnect within the Intel-GPU partition). Slingshot predates UEC's vendor-neutral path but shares many of the same ideas (adaptive routing, lossless Ethernet without classical PFC, packet spraying).
- Public documentation is strong — vendor spec sheets, SC (SuperComputing) conference papers, and the TOP500 / Green500 lists are the reference.

**What this tells you.**

- HPC centres are **comparatively conservative on fabric**; they will not chase every hyperscaler trend. But they are also the largest public installations of alternative fabrics (Slingshot).
- The **UET transition is not a given** in HPC. HPC centres lock into a multi-year procurement cycle; if the procurement for the next generation went out in 2023–2024, the fabric is pre-UET.
- HPC-centre methodology — formal acceptance testing, MLPerf HPC, HPL / HPL-MxP, HPCG, OSU microbench — is a template for *every* segment. Even an enterprise or neocloud should steal the acceptance-test discipline (`mod-112`).

## Side-by-side

| Segment | Fabric default | Alternative | Vendor relationship | Risk tolerance | UET on horizon? |
|---|---|---|---|---|---|
| Hyperscaler | Ethernet (RoCEv2 or custom) | IB on research partitions | Builder — co-design with vendors | High — "we'll fix bugs in the switch firmware ourselves" | Yes, actively |
| Neocloud | Spectrum-X RoCEv2 | IB SKU option | Buyer — vendor-integrated | Medium — margin pressure | Yes, on next NIC generation |
| Enterprise | DGX SuperPOD IB | Spectrum-X for Ethernet shops | Buyer — turnkey | Low — "just make it work" | Slow — follows vendor product |
| HPC centre | InfiniBand or Slingshot | — | Procurement — multi-year contracts | Low — proven path | Depends on next procurement cycle |

## The time-horizon read

Put the segments on a time axis of fabric adoption:

- **2020–2024.** InfiniBand dominates AI clusters. Hyperscalers quietly begin building RoCE and custom-transport alternatives.
- **2024.** Meta publishes the 24K-GPU RoCE post, giving the industry a credible public proof-point. Spectrum-X launches. Enterprises keep buying SuperPOD.
- **2025.** UEC Specification v1.0 ratified (June 2025). First UET-capable NICs and switches announced.
- **2026–2027.** First production UET builds emerge, led by hyperscaler members. Neoclouds begin offering UET SKUs. Enterprise still on DGX SuperPOD IB in bulk.
- **2028+.** UET expected to be the default vendor-neutral path across new builds. InfiniBand continues as a strong niche (SuperPOD, SHARP-dependent workloads).

That is a *rough* trajectory; it is not a guarantee. The only way to stay honest is to re-check the public evidence each quarter (see `resources.md`).

## Reading the posting / role market

The last objective of this module is to **read job postings** and know which titles map to this role's scope and which belong to adjacent tracks.

**Maps to this role (level 35, AI Network Engineer).**

- *AI Network Engineer* — the clearest match.
- *AI/ML Network Engineer* — same role, slightly different phrasing.
- *GPU Cluster Network Engineer* — direct match.
- *HPC Network Engineer* when the posting is for an AI / mixed-AI centre. Pure HPC with no AI emphasis is adjacent but still largely covered by this track.
- *Datacenter AI Fabric Engineer* — direct match.
- *InfiniBand Engineer* — partial match, strongly if the scope is AI-cluster InfiniBand. If the scope is enterprise-DC storage-only IB, it is thinner.
- *RDMA / RoCE Fabric Engineer* — direct match.
- *Collective Communication Engineer* — direct match; this is a rare, specialised title.
- *Interconnect Engineer* — direct match at hyperscalers.
- *AI Supercomputing Network Engineer* — direct match at the hyperscalers (AWS / Microsoft / Oracle flavour).

**Adjacent — belongs to a peer track.**

- *ML Infrastructure Engineer* / *AI Infrastructure Engineer* (generalist, no specific interconnect depth) → `ai-infra-senior-engineer` (level 30) or `ai-infra-engineer` (level 20).
- *Inference Infrastructure Engineer* / *LLM Serving Engineer* → `ai-infra-inference-engineer` (level 35).
- *GPU Performance Engineer* / *CUDA Kernel Engineer* → `ai-infra-performance` (level 35).
- *ML Platform SRE* / *AI Reliability Engineer* → `ai-infra-sre` (level 35).
- *Training Infrastructure Engineer* / *Distributed Training Engineer* → `training-pipeline-engineer` (level 30), *unless* the posting emphasises the fabric slice, in which case it is this role.

**Hard No — not this family.**

- *Network Engineer* (generic, campus/DC/SD-WAN, no AI emphasis) — classical DC networking, assumed at level 20 as a prerequisite.
- *Wireless Network Engineer*, *SD-WAN Engineer* — unrelated.
- *Hardware Field Engineer* / *Solutions Architect* at NIC/switch vendors with no IC engineering scope — supplementary evidence only, not the role.

When you read a posting, look for the signals:

1. Does it mention InfiniBand, RoCEv2, NCCL, SHARP, or GPUDirect by name? (If yes → this role.)
2. Does it talk about "GPU clusters", "AI supercomputers", "training fabric", "ML scale"? (Often this role.)
3. Does it emphasise vLLM / SGLang / TensorRT-LLM / Dynamo / KV-cache? (That's the inference peer, not you.)
4. Does it emphasise CUDA kernel writing / Nsight-Compute / fused kernels? (That's the performance peer.)
5. Does it emphasise SLO / incident command / error budgets / chaos? (That's the SRE peer.)
6. Does it emphasise adversarial ML / prompt injection / model-weight supply chain? (That's the security peer.)

If the posting says "Network Engineer" but the stack is AWS campus VPC routing with no RDMA mention, it is a level-20 role dressed up with "AI" because of market demand. If the posting says "Infrastructure Engineer" but the stack is NCCL + ConnectX + SHARP + DCQCN + nccl-tests, it is this role regardless of the title.

## Summary

- **Hyperscalers:** Ethernet-family (RoCE or custom). UET on the horizon.
- **Neoclouds:** Spectrum-X RoCEv2 dominates; IB SKU optional.
- **Enterprise:** DGX SuperPOD IB; Spectrum-X for Ethernet shops.
- **HPC centres:** InfiniBand or Slingshot.
- **UET ratified June 2025; expect a 2027+ inflection** — not a 2026 build-today default.
- **Posting titles:** AI Network Engineer / GPU Cluster Network Engineer / RDMA/RoCE Fabric Engineer / Interconnect Engineer / Collective Communication Engineer map cleanly to this role. "ML Platform SRE", "GPU Performance Engineer", "Inference Engineer", generic "Network Engineer" do not.
- Exercise 02 (decision drill) and exercise 04 (reference-architecture comparative read) in this module practice both the fabric decision and the market read side-by-side. Do them.
