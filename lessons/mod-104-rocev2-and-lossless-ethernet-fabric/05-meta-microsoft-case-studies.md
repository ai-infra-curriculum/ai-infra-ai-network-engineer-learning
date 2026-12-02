# Hyperscaler Case Studies: Meta's RoCE AI Fabric and Microsoft's RDMA-at-Scale

Two public, peer-reviewed papers anchor the engineer's understanding of RoCEv2 AI fabrics at hyperscaler scale:

1. **Meta** — Gangidi et al., *"RDMA over Ethernet for Distributed Training at Meta Scale,"* SIGCOMM 2024. The deployment of RoCEv2 across Meta's AI training fabric, including Grand Teton / RSC clusters.
2. **Microsoft** — Guo et al., *"RDMA over Commodity Ethernet at Scale,"* SIGCOMM 2016 (the foundational Azure RDMA paper that introduced DCQCN into the mainstream, Zhu et al. SIGCOMM 2015 on CC specifically); and follow-on work including *HPCC* (Li et al., SIGCOMM 2019, from the Microsoft/Alibaba axis) and the ongoing Azure RDMA posture reported at OCP summits.

Both are **primary sources**. You should read them. This chapter is **not** a summary of either paper — it is an engineer's extract: the design choices that generalise, versus the ones that are organisation-specific; the pathologies that are operational folklore vs. the ones that are documented.

The guardrail: this chapter cites the papers and public talks. It does not invent numbers. Where a specific claim has not been publicly disclosed, I say so.

## The Meta paper — what to lift and what not to

### The fabric Meta built

From Gangidi et al. (SIGCOMM 2024), Meta's AI training fabric is a **two-tier rail-optimised Clos** on top of **RoCEv2 over commodity Ethernet switches**. The key design choices that the paper names:

- **Rail-based topology** (also the subject of `mod-106`). GPUs within a server have 8 NICs. The leaf tier is organised as **8 "rails,"** each rail aggregating one NIC per server. Collectives that require GPU-i-to-GPU-i communication (common in tensor-parallel) stay within a single rail, which stays within a single ToR when possible.
- **No oversubscription at the leaf** for the training fabric. Every rail uplink matches its downlinks 1:1.
- **BGP-unnumbered leaf-spine** underlay (confirmed in the paper).
- **PFC + DCQCN** for congestion control, with the Microsoft-style DSCP mapping.
- **PFC watchdog** enabled on every port.
- **NCCL** as the collective library; custom tuning for the Meta fabric.

Three choices that *generalise*:

1. **Rail-optimised topology for all-reduce / all-to-all.** The rail structure maps GPU communication patterns to the physical topology so that collective traffic rarely crosses rail boundaries. This is now a Meta-industry norm — NVIDIA's reference designs for 32k-GPU clusters all adopt a similar structure. Covered in detail in `mod-106`.
2. **No training-fabric oversubscription.** Every hyperscaler AI training build eventually arrives at 1:1 leaf-to-spine. Attempting oversubscription (common in conventional DC fabrics) collapses under all-to-all workloads.
3. **Bake the DCQCN parameters in, don't tune per-cluster.** Meta reports that per-cluster DCQCN tuning was **unnecessary** once a good set of defaults was chosen — a direct refutation of folklore that said "every cluster needs its own tuning."

Three choices that are *organisation-specific* and should be lifted cautiously:

1. **NCCL tuning values.** Meta's NCCL env vars are tuned for Grand Teton, PCIe topology, and ConnectX-7 NIC generations. Lift the *framework* (what to tune: `NCCL_IB_HCA`, `NCCL_IB_GID_INDEX`, `NCCL_IB_SPLIT_DATA_ON_QPS`), not the *values*.
2. **MTU and buffer specifics.** Meta runs a specific ASIC generation; buffer thresholds and MTU edge cases reflect that silicon.
3. **In-house NOS configuration.** Meta runs a modified SONiC build with Meta-specific features. The design pattern (SONiC on whitebox) is transferable; the custom patches are not.

### The elephant-flow problem — what Meta found

The paper documents two congestion patterns:

- **All-to-all with few QPs per peer** produces long-lived elephant flows that hash-polarise on ECMP. Meta's mitigation uses **per-QP src-port diversity** so that each QP takes a different ECMP path.
- **All-reduce ring** was observed to be remarkably well-behaved on static ECMP; the inherent flow dispersion (every GPU talks to two neighbours) distributes load naturally.

Operational lesson: **tune UDP src-port hashing before you reach for adaptive routing.** The simplest fix (vary src_port per QP) often closes much of the gap.

### What Meta's paper says about PFC

Meta reports that PFC watchdog saved the fabric multiple times. The paper does not disclose the exact storm frequency; what it does disclose is that **the watchdog's "drop" action was crucial** — the alternative "forward" action is useless because the fabric is already stuck when the watchdog fires. Set action to `drop` on PFC watchdog: this is a direct generalisable lesson.

### What Meta's paper says about hardware generations

Across the lifespan of the deployment, Meta rolled through ConnectX generations. The paper names the practical heterogeneity: a fabric spanning two NIC generations required careful **floor rate and initial rate** defaults so that the newer, faster NIC did not starve the older one on shared links. Generalisable: **cross-generation RoCE deployments require explicit CC floor tuning**, not default.

## The Microsoft paper(s) — the foundations the industry runs on

### Guo et al. 2016 — RDMA at Scale on Commodity Ethernet

This is the paper that made large-scale RoCEv2 happen. The claims that matter:

- **PFC is the only way to avoid loss on commodity switches**, because they do not have IB-style per-VL credits. Everything else (iWARP, RoCE with TCP-side fallback) is operationally worse.
- **PFC pathologies** — storms, deadlocks, pause propagation — are **real** and must be engineered around, not ignored. The paper documents the pathologies at a level of operational detail that no later paper has matched.
- **PFC watchdog** at the switch level is the solution to the storm problem. This is where the idea entered the industry's shared understanding.
- **Pause-pause deadlock** across cyclic routes is the second major pathology; strong routing hygiene is the mitigation.

Every subsequent AI RoCEv2 build is downstream of this paper's framing. Read it in full before building anything.

### Zhu et al. 2015 — DCQCN

The DCQCN algorithm as deployed on ConnectX firmware today. The paper's lasting contributions:

- The claim that **ECN + sender-side rate control** is both necessary and sufficient to keep queues shallow on commodity switches.
- The specific **AIMD scheme** (multiplicative decrease on CNP, additive recovery on timeout + byte-count) that ConnectX firmware implements.
- The **parameter tuning study** that produced the defaults ConnectX ships with (`rp_time_reset ≈ 300 μs`, `rp_byte_reset ≈ 10 MB`, decrease factor ≈ 0.98, etc.).

Generalisable lesson: **the defaults are good, and tuning them without controlled experiments produces worse behaviour than leaving them alone**.

### Li et al. 2019 — HPCC

HPCC (High Precision Congestion Control) is the direction *beyond* DCQCN that both Microsoft and Alibaba adopted. The core idea:

- Replace end-to-end ECN with **in-band telemetry (INT)** embedded in packet headers that reports queue depth per hop.
- The sender directly computes the window size from the hop-by-hop telemetry rather than from CNP-feedback estimation.
- Reaction is **sub-RTT** and more precise.

HPCC is not a protocol most AI network engineers configure today — it requires switch and NIC support that is only recently shipping — but it is the architectural precursor to Spectrum-X's hardware CC (Chapter 4) and to the UEC's congestion-control chapter (Chapter 7).

Lesson: the DCQCN era is ending. Even if you don't deploy HPCC or Spectrum-X today, your next fabric generation will be built on a descendant.

### Operational posture at Azure (public disclosures)

From OCP summit talks and Azure HPC-RDMA documentation (both cited in `resources.md`):

- Azure runs a **two-tier leaf-spine RoCEv2 fabric** for H100 / H200 class training clusters, with specific SKUs (ND H100 v5, ND H200 v5) that have published fabric characteristics.
- Azure's RDMA fabric for HPC VM SKUs has been battle-tested since 2017 — the longest-running production RoCEv2 deployment publicly disclosed.
- The DCQCN tuning used in production is close to the Zhu et al. 2015 reference, with Azure-specific refinements.

Lesson generalisable: **a cluster that has been running stably for years is a cluster that runs the reference parameters**. Novel tuning is usually a search for a local minimum that the next workload shift destroys.

## The design choices that generalise vs. the ones that don't

A compact list — the hard part of extracting a case study is drawing this distinction honestly:

### Generalises

- **Rail-optimised topology** for large AI training fabrics (Meta, confirmed by NVIDIA reference designs, Alibaba HPN paper).
- **BGP-unnumbered leaf-spine underlay** (Meta explicit; Microsoft Azure likely but less publicly detailed).
- **No training-fabric oversubscription** at the leaf tier.
- **Microsoft DSCP mapping** (26 for RoCE, 48 for CNP) — industry-wide convention now.
- **PFC watchdog on every port, action = drop** — industry consensus.
- **DCQCN with ConnectX firmware defaults** — Microsoft, Meta, NVIDIA reference, and Azure all converge.
- **UDP src-port diversity per QP** as the first-order mitigation for elephant-flow hash polarisation.
- **MTU 9000 B, IB path MTU 4096 B.**
- **Observability on: `pfc_tx`, `pfc_watchdog_storm`, `rx_prio3_discards`, `wred_marked`, `np_cnp_sent`, `rp_cnp_handled`.**

### Does not generalise

- **Specific NCCL env-var values.** Lift the framework, derive the values.
- **Specific buffer-threshold numbers.** Platform- and ASIC-generation-dependent.
- **Specific NIC driver versions / firmware revisions.** Always point-in-time.
- **Custom NOS patches / in-house NCCL plugins.** Lift the patterns, not the code.
- **Specific vendor SKUs.** The architecture survives SKU changes; the config does not.

### Still contested

- **Adaptive routing on by default.** NVIDIA says yes (Spectrum-X); some hyperscaler builds explicitly disable it; the UEC v1.0 standardises packet spraying. Industry is converging on yes-with-NIC-reorder, but the specifics are moving.
- **Hardware CC vs. DCQCN.** Transition in progress; DCQCN remains the stable default today.
- **In-network collectives on Ethernet.** IB has SHARP (shipping, mature). Ethernet has: UEC v1.0 defines it; Spectrum-X has partial support; most deployments do not use it today.
- **EVPN-VXLAN on top of the training fabric.** Required for multi-tenant AI clouds; optional for single-tenant training deployments. Meta's paper does not detail multi-tenant isolation; Azure's does (Azure's HPC VM SKUs isolate tenants by hypervisor + fabric-level ACLs, not by EVPN tenancy in the same way).

## Reading guide for the exercise

Exercise 05 asks you to read both papers (and at least one Azure OCP talk) and produce a one-page extraction document with the structure:

1. The design choice (as the paper names it).
2. The *why* the paper gives (motivation, constraint, prior failure).
3. Does it generalise to a non-hyperscaler fabric? (Yes / contingent / no.)
4. If contingent, on what?

The exercise is deliberately an **engineering reading comprehension** exercise — the hardest part of using these papers is not quoting them but separating the lesson from the setting.

## What the papers don't say — the gaps a practitioner has to fill

Neither paper is a complete deployment guide. The gaps a reader should notice:

- **Cable / optics specifics.** Neither paper discusses DAC vs. AOC vs. active optical cable vs. coherent, FEC settings, link-flap handling. Those are platform docs (NVIDIA DOCA / Arista / Cisco optics guides).
- **Firmware-upgrade procedure.** Neither paper documents how to upgrade NIC firmware across a live 32k-GPU fabric without stalling collectives. This is operational knowledge that lives in vendor SOWs and internal runbooks.
- **Pre-flight qualification.** Neither paper describes how to qualify a new leaf before it joins production. `mod-112` of this track is the full qualification + burn-in treatment.
- **SLI/SLO catalogue.** Neither paper publishes the SLIs Azure or Meta ops on. `mod-109` builds this.

A good engineer reads these papers alongside the specification + vendor docs + the operational modules in this track to assemble a complete picture. No single document gives it to you.

## Summary

- Two papers anchor the public understanding of production RoCEv2 AI fabrics: **Meta's SIGCOMM 2024 training-fabric paper** and the **Microsoft 2015–2019 series on DCQCN and HPCC**. Read them.
- The design choices that generalise: rail-optimised topology, BGP-unnumbered leaf-spine, DSCP 26 / 48 convention, PFC watchdog action = drop, DCQCN with ConnectX defaults, UDP src-port diversity for ECMP, MTU 9000 / IB MTU 4096, the standard counter set.
- The choices that **do not** generalise: specific NCCL env-var values, specific buffer thresholds, specific firmware pins, custom in-house patches.
- The choices **in transition**: adaptive routing (towards yes), hardware CC (towards yes, DCQCN still default), in-network collectives on Ethernet (towards yes via UEC), EVPN-VXLAN multi-tenancy (required for shared clouds).
- The **engineering extraction habit** is the asset: read any deployment paper and produce a three-column table of lesson / why / generalises-or-not. Exercise 05 drills this habit.

Chapter 6 picks up the multi-tenant thread that these papers underweight: how you build an EVPN-VXLAN overlay on top of this fabric so that multiple AI tenants can share it safely.
