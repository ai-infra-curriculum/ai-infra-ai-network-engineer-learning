# Choosing the Inter-Node Fabric — InfiniBand vs. RoCEv2 vs. UEC

This is the decision you will be asked to defend in your first architecture review. There are three real options for the inter-node compute fabric of a modern GPU cluster:

1. **InfiniBand** (IBTA) — the HPC default, NVIDIA Quantum / ConnectX / UFM / SHARP.
2. **RoCEv2 on lossless Ethernet** (IBTA on IP/UDP) — NVIDIA Spectrum-X, Arista AI, Cisco Silicon One, Juniper QFX; also the Meta 24K-GPU and Oracle Supercluster pattern.
3. **Ultra Ethernet Transport (UET)** — the vendor-neutral successor path. [UEC v1.0](https://ultraethernet.org/specifications/) ratified in June 2025; silicon and NICs are shipping into 2026.

This chapter gives you a defensible rubric for picking between them. It is not "InfiniBand is always better" or "Ethernet won"; those are blog-post slogans. The right choice is a function of cluster size, workload mix, operator profile, time horizon, and the vendors you are willing to buy.

> `mod-103`, `mod-104`, and `mod-107` build the engineering depth behind the summary below. This chapter stays at **design-decision altitude**.

## Side-by-side — what they actually are

| Dimension | InfiniBand | RoCEv2 | Ultra Ethernet Transport (UET) |
|---|---|---|---|
| Standards body | IBTA | IBTA (frame format) + IEEE/IETF (Ethernet, UDP, PFC, ECN) | UEC (Ultra Ethernet Consortium) |
| Wire | Dedicated IB link | Standard Ethernet (400/800 GbE) | Standard Ethernet |
| Transport | IB verbs natively | IB verbs tunnelled over UDP/IP | UET native (no IB verbs tunnel) |
| Flow control | Credit-based, lossless by design | PFC (IEEE 802.1Qbb) + ECN (RFC 3168) | **No PFC dependency**; selective ACK + packet spraying + fast retransmit |
| Congestion control | Vendor (NVIDIA CC, adaptive routing, SHARP) | DCQCN / HPCC / Timely / Swift / vendor-specific | UEC CC (new, defined in the spec) |
| Subnet manager | OpenSM or UFM | n/a — standard Ethernet control plane | n/a — standard Ethernet control plane |
| In-network reduction | SHARP (mature) | SHARP-over-Ethernet variants emerging | In-network collectives in roadmap |
| Switch radix (today) | NVIDIA Quantum-2 / X800 | Spectrum-4 / Arista 7800 / Cisco G200 / Juniper PTX | Same silicon class as RoCE — UEC rides on top |
| Operator model | HPC-style, single-vendor stack | Ethernet NetOps model | Ethernet NetOps model |
| Known problem | Single-vendor lock-in; limited hyperscaler production evidence >32K GPU | PFC head-of-line blocking; DCQCN tuning fragility; vendor CC variance | **Early.** Immature tooling, small ecosystem, no large production proof-points yet at authoring time |

## The three decision axes

### Axis 1 — cluster size (number of GPUs)

- **≤ 1K GPU, single pod.** All three fabrics work. Choice collapses to operator preference. IB SuperPOD is lowest-friction; Ethernet lets you share a NetOps team with the rest of the DC.
- **1K–8K GPU, single pod or two coupled pods.** InfiniBand is still the lowest-risk choice if you have NVIDIA-stack skills; Spectrum-X is the equivalent lowest-risk Ethernet choice. Rolling your own RoCEv2 on an open vendor combination (Arista/Cisco/Juniper + SONiC/Cumulus, DCQCN tuned yourself) adds staffing cost but removes NVIDIA-only lock-in.
- **8K–32K GPU.** InfiniBand still works but the subnet-manager and cable-count realities push large builds to multi-SM or multi-island designs. All three recent hyperscaler public references at this scale (Meta, Microsoft Azure, Oracle Supercluster, AWS) are **Ethernet** (RoCE or custom). DGX SuperPOD reference architectures exist at 1K–1K-ish units of SU (Scalable Unit), chained to reach larger sizes.
- **≥ 32K GPU.** Hyperscaler territory. The largest publicly documented single-cluster InfiniBand installation is Microsoft's Eagle at ~14,400 H100 GPUs on Quantum-2 NDR ([Top500, November 2023](https://top500.org/site/50981/)); every public single-cluster reference above ~24K GPUs (Meta's 24K RoCE/IB siblings, AWS UltraCluster, xAI Colossus on Spectrum-X) is Ethernet-family (RoCEv2 or a cloud-custom transport like AWS SRD).

Rule of thumb: **IB is strongest where you want to build it fast and operate it like HPC. Ethernet (including UET on the horizon) is strongest where you must operate at hyperscaler scale with an Ethernet operational model.**

### Axis 2 — workload mix

- **Pre-training / large-model training.** AllReduce-dominant with large message sizes. In-network reduction (SHARP) is a genuine win here — IB has a lead. Pre-training is where the fabric choice bites hardest because every step is a cluster-wide collective.
- **Fine-tuning / LoRA / adapters.** Smaller jobs, often one or two nodes. The fabric choice is low-stakes; the intra-node NVLink fabric and dataloader are the usual bottlenecks.
- **Inference (single node).** Fabric mostly irrelevant — intra-node NVLink dominates.
- **Multi-node inference (disaggregated serving, tensor-parallel or expert-parallel).** Fabric latency matters for KV-transfer and expert routing. RoCEv2 and IB both work; message sizes are smaller than pre-training. Current hyperscaler disaggregated-prefill/decode designs are Ethernet-native.
- **HPC-adjacent (MPI jobs, OSU microbench, HPL).** InfiniBand is the historical default and the fewer-surprises path.
- **Mixed cluster** (pre-training + fine-tuning + inference on shared hardware). Favour the fabric your platform team can operate cleanly. In mid-2020s practice, this usually means Ethernet because of pKey / isolation complexity on IB when you want many small tenants.

### Axis 3 — operator profile

- **Hyperscaler.** You almost certainly build Ethernet. Fabric is amortised across many non-AI DC concerns, and at your scale a custom transport (or UET) is cheaper than ongoing IB vendor dependency. AWS, Meta, Microsoft Azure, Oracle Supercluster, Google — all Ethernet-family inter-node compute fabrics in their public documents.
- **Neocloud (CoreWeave, Lambda, Crusoe, Nebius, Lepton, Scaleway, Nscale, etc.).** Spectrum-X or vendor-mixed RoCEv2 is the dominant pattern. Fast time-to-market with a vendor-integrated stack. Some do offer IB SKUs for customers who need it. UET-capable NICs coming into procurement cycles in 2026+.
- **Enterprise.** DGX SuperPOD-class IB builds dominate. Risk-averse buyers want vendor-integrated turnkey. Spectrum-X is the Ethernet variant for enterprise buyers who insist on Ethernet operating model.
- **HPC centre (national lab, university, research centre).** InfiniBand or [HPE Cray Slingshot](https://www.hpe.com/psnow/doc/a50002677enw) (a parallel world — custom Ethernet-based interconnect for exascale systems). This track treats Slingshot as a compare-point in `mod-106` but the two most common HPC-centre buys are IB SuperPOD-style and Slingshot.

## The UEC question — "should we wait for Ultra Ethernet?"

Expect this question in every architecture review from now through at least 2028. The honest answer has three parts:

1. **UEC is real and on the way.** [UEC v1.0 was ratified in June 2025](https://ultraethernet.org/specifications/). Member list includes AMD, Arista, Broadcom, Cisco, Meta, Microsoft, Oracle, HPE, and many others. The transport solves the known RoCEv2 pain points — removes PFC dependency, adds modern CC, adds packet spraying — and is explicitly vendor-neutral.
2. **UEC is not yet broadly in production.** As of authoring (December 2026), [UEC v1.1 shipped in October 2026](https://ultraethernet.org/specifications/); UET-capable silicon and NICs are shipping in volume (AMD Pensando Pollara 400 GbE, Vulcano 800 GbE, Broadcom Tomahawk 6, Nokia UET-capable switches) but large public production clusters on UET are still early.
3. **"Wait for UEC" is rarely the right decision for a build you need now.** If you need a 4K-GPU cluster in the next 12 months, you either build on IB or RoCEv2 today and plan a UEC refresh on the next-generation rip. If you are planning a build 18–24 months out, UET is on the table for real and you should write both a UET and a RoCEv2 path into the build-vs-buy matrix (`mod-113`, `project-103`).

## A defensible decision rubric

When you are asked to defend a choice in a design review, answer these ten questions explicitly. The answer *is* your decision:

1. **Cluster size (GPU count, racks, pods).** → Shifts you across Axis 1.
2. **Dominant workload.** Pre-training? Inference? Mix? → Shifts you across Axis 2.
3. **Operator profile.** Hyperscaler, neocloud, enterprise, HPC centre? → Shifts you across Axis 3.
4. **Time horizon.** 6 months to ready? 24 months? → Longer horizons admit UET.
5. **Existing operational model.** Do you already have a NetOps team that runs BGP/EVPN on Arista or Cisco? → Strong pull to RoCEv2/UET. HPC/InfiniBand team on staff? → Strong pull to IB.
6. **Vendor latitude.** Can you buy from any vendor, or must you be NVIDIA-only? Must be multi-vendor? → NVIDIA-only accepts IB or Spectrum-X; multi-vendor pushes to open RoCEv2 or UET.
7. **SHARP / in-network reduction requirement.** Does your workload benefit measurably from SHARP on large AllReduce? → Pull to IB today.
8. **Tenant isolation requirement.** Multi-tenant pods, hard isolation? → Favours Ethernet pKey/VRF/VXLAN patterns you already know; IB pKeys work but the toolchain is thinner.
9. **Known cost envelope.** Switch + optic + NIC per port cost, including spare pool? → Build the BOM for all three and attach it (`mod-106`, `mod-113`).
10. **Known risk envelope.** Vendor dependency risk, commodity-market risk, re-architect risk if UET matures faster than expected? → Document explicitly.

A one-pager with those ten answers is the deliverable. Chapter 5 of this module (market direction) and Exercise 02 (the decision drill) force you to practice producing it.

## Common mistakes

- **"InfiniBand is dying."** No. It is still the lowest-friction way to stand up a working cluster at enterprise scale and it still has SHARP. It is losing hyperscaler share, not retiring.
- **"RoCEv2 just works."** No. Meta's 2024 blog documents the engineering cost of making lossless Ethernet work at scale. If you under-invest in DCQCN tuning (`mod-107`), telemetry (`mod-109`), and diagnostics (`mod-112`), RoCEv2 at 4K+ GPUs will bite you.
- **"UEC will solve everything."** Maybe, eventually. Do not stake a build on a protocol that does not yet have production proof-points at your scale.
- **"Ethernet wins because the market said so."** The market made a *hyperscaler* choice; it does not follow that your enterprise or neocloud build should copy it unquestioningly. The decision rubric is the answer, not the market share graph.
- **"We'll do it like Meta."** Meta publishes enough of its stack to make this tempting. Read their blog carefully — the operational investment implied is enormous. Imitate the *principles*, not the *scale*, unless you are at Meta's scale.

## Summary

- Three real options — IB, RoCEv2, UET. Each is strongest in a different cell of (size × workload × operator).
- Hyperscaler at ≥10K GPU: Ethernet family. Enterprise turnkey: IB SuperPOD still dominates. Neocloud: Spectrum-X or vendor-mixed RoCE.
- UET is the long-run vendor-neutral path but not yet a safe 2026 build-today default at scale.
- Produce a ten-question decision one-pager in architecture reviews. Exercise 02 of this module drills it.
- Chapter 5 (market direction) reads the hyperscaler / neocloud / enterprise / HPC-centre market so your decision is anchored to what operators actually ship.
