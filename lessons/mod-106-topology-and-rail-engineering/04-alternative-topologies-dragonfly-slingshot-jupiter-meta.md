# Alternative Topologies — DragonFly+, Slingshot, Jupiter, Meta Rail-Switched

Rail-optimised fat-tree is the default (Chapters 1–3), and most AI clusters you will touch will be exactly that. But three other topology families show up in production — **DragonFly+** (classically HPC, now in HPE Cray Slingshot), **Google's Jupiter / Aquila** (data-center-scale with optical circuit switching), and **Meta's rail-switched Ethernet** (hyperscale AI, two-plane rail architecture). Each addresses a specific weakness of plain fat-tree. This chapter gives you enough of the picture that you can read a vendor brief, name the topology family, and defend "we chose fat-tree because X and these alternatives are Y" in a design review.

The goal is **informed comparison**, not switching the module's default. You do not need to engineer a DragonFly+ fabric from this chapter — that is a specialised skill set for Cray-shop engineers. You need to recognise the family, read its data sheets, and know the tradeoffs.

Primary references:

- Shpiner, Haramaty, Eiger, Zahavi, Gabbay, Talpey, *"Dragonfly+: Low Cost Topology for Scaling Datacenters"*, HiPINEB 2017 — [doi.org/10.1109/HiPINEB.2017.11](https://doi.org/10.1109/HiPINEB.2017.11). Origin of DragonFly+ as a cost-optimised Dragonfly with group-local Clos.
- Kim, Dally, Scott, Abts, *"Technology-Driven, Highly-Scalable Dragonfly Topology"*, ISCA 2008 — [doi.org/10.1145/1366192.1366221](https://doi.org/10.1145/1366192.1366221). Original Dragonfly.
- De Sensi et al., *"An In-Depth Analysis of the Slingshot Interconnect"*, SC 2020 — [doi.org/10.1109/SC41405.2020.00039](https://doi.org/10.1109/SC41405.2020.00039). Independent analysis of HPE Cray Slingshot.
- HPE *Cray Slingshot* product page — [hpe.com Slingshot resources](https://www.hpe.com/) (search "Cray Slingshot").
- Singh et al., *"Jupiter Rising: A Decade of Clos Topologies and Centralized Control in Google's Datacenter Network"*, SIGCOMM 2015 — [dl.acm.org/doi/10.1145/2829988.2787508](https://dl.acm.org/doi/10.1145/2829988.2787508).
- Poutievski et al., *"Jupiter evolving: transforming Google's datacenter network via optical circuit switches and software-defined networking"*, SIGCOMM 2022 — [dl.acm.org/doi/10.1145/3544216.3544265](https://dl.acm.org/doi/10.1145/3544216.3544265). Jupiter + OCS.
- Gibson et al., *"Aquila: A unified, low-latency fabric for datacenter networks"*, NSDI 2022 — [usenix.org/conference/nsdi22/presentation/gibson](https://www.usenix.org/conference/nsdi22/presentation/gibson). Google's low-latency scale-up fabric.
- Meta Engineering blog — *"Building Meta's GenAI Infrastructure"* (24k H100 clusters) — [engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure](https://engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/). Describes both a RoCE and a Quantum-2 cluster.
- Meta Open Compute Project (OCP) — rail-switched Ethernet talks ([opencompute.org](https://www.opencompute.org/)) for the public technical description of Meta's AI network.

## Where fat-tree is strong and where it is weak

Before the alternatives, state what fat-tree gets right and what it does not.

**Strengths.**

- Any-to-any, uniform bandwidth. Any permutation of host-to-host flows runs at line rate at 1:1 oversubscription. Perfect for AllReduce.
- Deterministic cabling. Rail diagram repeats mechanically; a technician can install a pod from a wiring sheet.
- Simple routing. ECMP / adaptive routing over up-and-down paths; not much to tune.
- Linear scaling in switch count with host count.

**Weaknesses.**

- Switch count scales linearly with host count. A 4k-GPU pod needs ~56 QM9700 switches (`4 × 8 = 32` leaves + `2 × 8 = 16` spines + a super-spine-scale amount; Chapter 3). A 100k-GPU cluster needs hundreds.
- Long cables. Every leaf connects to every spine; in a big pod, many of those runs are 30–100 m and need optical DAC/AOC/DR4 transceivers. Optics cost dominates the fabric cost.
- Fixed bisection. 1:1 bisection is nearly always more than any one workload needs *on average*, but exactly matches what AllReduce needs *at peak*. Over-provisioning costs money.
- Three tiers at scale. Multi-pod SuperPODs need a super-spine tier, which means more switches, more optics, and more hops.

Each alternative in this chapter trades one of those weaknesses for a different weakness. None of them is strictly better for AI; all of them are strictly different.

## DragonFly and DragonFly+

The **Dragonfly** topology was introduced by Kim, Dally, Scott, Abts at ISCA 2008 as a way to reduce the number of expensive long optical cables in a large interconnect. The idea:

- Build a **group** — a small internally-rich sub-network (originally a 1D flat router-set, in practice later variants use a Clos within the group).
- **Fully-connect every pair of groups** via global links — one or more direct cables from every group to every other group.
- Every host attaches to one router in its home group.

Dragonfly's magic is that most traffic is **two or three hops** — "my router → my group's exit router → remote group's entry router → remote host" — even in a very large fabric. The diameter does not grow with size the way it does in a fat-tree, because the group-to-group graph is a complete graph, not a tree.

### The Dragonfly trick: adaptive routing to Valiant intermediates

Dragonfly does not use shortest-path routing globally. If every flow took the shortest path, the single global link between group A and group B would be hammered by all A→B traffic while other global links sit idle. Instead, routes use **non-minimal adaptive routing**: a flow may *intentionally* go through a third group C — chosen randomly (Valiant load-balancing) — spreading load across all global links. This is where the fabric's characteristic complexity lives: the adaptive-routing logic.

### DragonFly+ — the cost-optimised variant

Shpiner et al.'s 2017 paper introduced **DragonFly+** specifically as a lower-cost reduction of Dragonfly suitable for data-centre-scale deployments:

- **Group** is a **two-level Clos** (fat-tree-ish), not a fully-connected router set. This drops the cost at the group level while keeping the between-group Dragonfly structure.
- **Global links** between group pairs — still fully-connecting the groups.
- **Routing** — Valiant load-balancing at the group level, oblivious ECMP inside the group.

DragonFly+ is what HPE Cray Slingshot (below) actually implements.

### DragonFly+ math (sketch)

Let `g` be the number of groups, `r` the number of routers per group, `p` the ports per router, and `h` the hosts per router. The scaling ratios (from Shpiner):

- Hosts per group ≈ `r × h`.
- Total hosts ≈ `g × r × h`.
- Global links per router pair of groups: typically 1 (the "canonical" DragonFly+).

Scaling is **sub-cubic in router radix**: a single-plane DragonFly+ on radix-64 routers can host hundreds of thousands of endpoints. Fat-tree would need the same radix to host `k^3/4 = 65536` endpoints, so DragonFly+ pulls ahead at very large scale.

### Where DragonFly+ wins

- **Cheaper at large scale**. Fewer switches, fewer long optical links, same or better average-case throughput.
- **Shorter diameter** (3 hops worst-case in a two-level DragonFly+, vs. 5 hops in a three-tier fat-tree SuperPOD).
- **Natural locality**. Traffic within a group stays in-group; good for workloads that can be laid out to match.

### Where DragonFly+ loses (for AI)

- **Not every workload has locality.** AllReduce treats every rank as equidistant; Valiant routing adds uncompensated latency because every two-group flow randomly stops in an intermediate third group.
- **Complex congestion control.** Adaptive routing + Valiant load-balancing + ECN / credit management is a large design surface. Getting it right for mixed workloads needs vendor involvement (Slingshot's Hot Potato flow control, Quantum-X800's adaptive routing).
- **Fault-domain shape is not rail-aligned.** A group is a fault domain; a global-link failure affects a fraction of inter-group traffic. Not the clean rail model from Chapter 2.
- **No canonical rail-optimised DragonFly+ for 8-NIC servers.** The model composes awkwardly with per-GPU-rail alignment. NCCL's PXN optimisation does not have an obvious DragonFly+ translation.

## HPE Cray Slingshot

**Slingshot** is HPE's Ethernet-with-HPC-extensions interconnect — the interconnect behind the Frontier, Aurora, and El Capitan exascale supercomputers. The current generation is Slingshot-11 (200 Gb/s per endpoint; the "Rosetta" switch ASIC has radix 64).

- **Topology**: DragonFly+.
- **Switch**: Cray "Rosetta" ASIC, 64 ports, 12.8 Tb/s. Each port is a Slingshot link (200 Gb/s).
- **Protocol stack**: Ethernet-compatible on the wire, with HPC-oriented congestion control (credit-based + Hot Potato), adaptive routing, and low-latency flow control. Can carry standard IP/TCP alongside the HPC traffic.
- **Fabric manager**: Cray's fabric management software.
- **End-host NIC**: Slingshot NIC on HPE/Cray nodes.

De Sensi et al.'s SC20 paper is the most useful independent analysis; it benchmarks latency, throughput, congestion response, and collective performance of Slingshot against competitors.

### Why Slingshot's DragonFly+ matters

- HPE Cray EX systems are a dominant platform for Top500-class supercomputers, which increasingly also run AI workloads (Frontier serves large-scale ML in its DOE missions).
- Microsoft Azure's HBv-series and NDv-series have published performance for Slingshot at some generations.
- A design-review mention of "Slingshot" usually means "we are on a HPE Cray EX" or "we are on a cloud SKU that uses Slingshot" — the topology family is DragonFly+, and the optics / NIC are HPE's.

### Where Slingshot is a better fit than fat-tree

- When the cluster must host **mixed workloads** — CFD, CFD-ML coupled, LLM training, inference — because DragonFly+ is a general interconnect, not specialised for AllReduce.
- When **procurement is through HPE Cray**. The vendor stack is vertically integrated and rail-optimised fat-tree simply is not an option.
- When **existing software** (HPC codes, MPI-first applications, libfabric) is already tuned for Slingshot.

For a standalone GPU-cluster build from first principles, fat-tree wins on grounds of "it is the thing NCCL / SHARP / PXN target first."

## Google Jupiter and Aquila

**Jupiter** is Google's data-centre-wide fabric, documented in two SIGCOMM papers (2015 and 2022). The 2015 paper describes a multi-generation Clos evolution (Firehose, Watchtower, Saturn, Jupiter) culminating in a very large fat-tree-like fabric. The 2022 paper is the pivot: **Jupiter adopts optical circuit switching (OCS)** at the spine, physically rewiring the topology on time-scales of minutes to match traffic patterns.

### OCS at the spine

The 2022 paper describes replacing the super-spine layer with a grid of **optical circuit switches (OCS)** — MEMS-based photonic switches with `O(ms)` reconfiguration time. An OCS is not a packet switch; it is a configurable optical patch panel. The control plane reconfigures the OCS to physically connect spine A to spine B when traffic demands it, and tears down the circuit when it doesn't.

Benefits:

- **Lower latency** (fewer packet-switching hops; an OCS adds microseconds, not the tens of microseconds of a packet-switching tier).
- **Lower cost per bit** at scale (an OCS port is cheaper than a packet-switch port).
- **Flexibility**: the fabric can be reshaped to match mega-workloads.

Costs:

- **Reconfiguration is slow by packet-switching standards** (ms). You cannot use OCS for per-flow load balancing.
- **Optical-circuit management is a complex control plane** — Google's SDN controller is a big system in its own right.
- **Not off-the-shelf**. OCS is a Google-internal technology at present; it is not something you buy and deploy without a large engineering investment.

### Aquila — low-latency scale-up fabric

**Aquila** (Gibson et al., NSDI 2022) is a different Google fabric, focused on *low-latency scale-up* — sub-microsecond, cluster-scale shared memory over a dedicated fabric. Aquila is a unified Ethernet+TPU fabric with aggressive trimming of packet-processing latency. It composes with Jupiter but serves different workloads.

### Why Jupiter / Aquila are reference points, not models to copy

Both are Google-internal designs leveraging Google-scale engineering (and Google-manufactured hardware in parts). They inform the **direction** of AI fabric evolution — expect OCS to appear in commercial AI designs; expect scale-up fabrics with shared memory semantics to become common — but you cannot deploy them off-the-shelf today.

Their direct influence on this module: **one future version of a 100k-GPU AI cluster will almost certainly use OCS at the super-spine tier.** NVIDIA has made public statements consistent with this direction; so has Lightmatter, Celestial AI, and other photonics vendors. For now, OCS is an exotic choice. In 2–3 cluster-generations, it will be standard.

## Meta's rail-switched Ethernet fabric

Meta publishes detailed descriptions of its AI networking at Open Compute Project and on its engineering blog. Two public cluster descriptions are especially relevant:

- The *Building Meta's GenAI Infrastructure* blog (March 2024) describes **two 24,576-H100 clusters**, one on NVIDIA Quantum-2 IB and one on Arista-based RoCE Ethernet with what Meta calls a **rail-switched Ethernet fabric**.
- OCP talks by Meta networking engineers describe the switch silicon, the cabling, and the TE / routing choices.

### What Meta's rail-switched design does differently

- **Two network planes per GPU**. Each H100 in the Meta AI cluster has one NIC on a **rail-switched plane** (for intra-pod / intra-fabric traffic) and one NIC on a separate **general-purpose plane** (for storage, management, cross-cluster traffic). These are physically distinct fabrics.
- **Rail switches** are the top-of-rack layer; the design still segregates per-rail traffic in the spirit of Chapter 2, but with Meta-specific wiring that treats rails as the primary cross-rack axis.
- **RoCE with per-packet ECMP and PFC**. Meta has publicly discussed the challenges with PFC head-of-line blocking at this scale (`mod-104` / `mod-107`).
- **Explicit separation of training traffic from the rest of the data-centre fabric**. The AI cluster lives behind its own border routers; it is not integrated with the general Meta data-centre network.

### Why Meta's design is useful to study

- It is a **documented hyperscale AI fabric** — public details beyond what most clouds publish.
- It compares the IB and RoCE choice on identical workloads.
- It demonstrates the **two-plane, rail-separated architecture** at 24k GPUs, which is a reference point for anyone doing a 10k+ GPU design.

### Caveats

- Meta's exact switch SKUs, routing protocols, and operational choices are specific to Meta's operational maturity. Do not copy without engineering judgement.
- The details evolve; some descriptions in blog posts are already superseded by newer internal designs.

## The decision table

A one-page summary you can take into a design review.

| Topology | Best at | Weakest at | Default choice when |
|---|---|---|---|
| **Rail-optimised fat-tree** (Chapters 1–3) | AllReduce-dominated AI training; pod-size up to several thousand GPUs | Switch and optics cost grow linearly; needs super-spine for multi-pod | NCCL-based training; NVIDIA reference stack (IB or Spectrum-X); fresh AI cluster build |
| **DragonFly+ / HPE Cray Slingshot** | Mixed HPC+AI workloads; very large (100k+ endpoint) fabrics; HPE-Cray procurement | Non-locality-aware AllReduce; complex adaptive routing; vendor lock-in | Buying an HPE Cray EX; integrating into an existing HPC estate |
| **Google Jupiter + OCS** | Hyperscale data-centre; mixed workloads; reconfigurable fabric | Not off-the-shelf; requires large SDN control plane | You are Google; or in a few generations when OCS is commodity |
| **Meta rail-switched Ethernet** | Hyperscale AI at 10k+ GPU; Ethernet-first organisational constraint | Specialised engineering; PFC stability at scale is non-trivial | Hyperscale AI with existing Ethernet operational culture |

## Tradeoff dimensions, explicitly

When you walk through "fat-tree vs. alternative" in a design review, name the four dimensions:

1. **Cost per bit of bisection.** Fat-tree at 1:1 is expensive; DragonFly+ is cheaper at a given host count; OCS cheaper still at the super-spine tier.
2. **Bisection bandwidth / symmetry.** Fat-tree 1:1 is the gold standard. DragonFly+ bisection is lower but not pathologically so if adaptive routing is working. Jupiter's OCS trades per-ms-bandwidth for average-case bandwidth.
3. **Locality sensitivity.** Fat-tree is locality-agnostic (every pair of leaves is equidistant). DragonFly+ has a group-level locality advantage for scheduler-aware workloads. OCS has reconfigurable locality.
4. **Fault-domain shape.** Fat-tree's fault domain is per-leaf or per-rail. DragonFly+'s fault domain is per-group or per-global-link. OCS's fault domain is per-OCS plus the backing packet-switching tier. The answer "what fails if this breaks?" is different in every family.

A design doc that writes a one-line answer per dimension for the chosen topology and the main alternative is a design doc that will survive review.

## What you own and what you don't

The module-wide boundary:

- You own **the decision for one pod / one cluster**. "This is a rail-optimised fat-tree because AllReduce dominates our workload and locality does not apply."
- You own **the literacy to evaluate vendor proposals**. When HPE Cray proposes a Slingshot EX, you can read their data sheet and derive the comparable fat-tree numbers; when NVIDIA proposes Quantum-X800, same.
- You do not own **choosing OCS or inventing a new topology family**. That is an `ai-infra-architect` or a research decision. If you believe OCS is the right call, you promote the question up; you don't ship it unilaterally.

## Summary

- **DragonFly+** (Shpiner 2017) reduces long-cable count by making the inter-group graph a complete graph. Trades fat-tree's symmetry for lower cost at scale and three-hop average diameter. HPE Cray Slingshot is its production implementation.
- **HPE Cray Slingshot-11** is the DragonFly+ Ethernet fabric behind Frontier / Aurora / El Capitan. Rosetta ASIC (radix 64, 200 Gb/s). Independent analysis in De Sensi SC20.
- **Google Jupiter** (SIGCOMM 2015 + 2022) is the data-centre fabric that pivoted to **optical circuit switching (OCS)** at the spine — reconfigurable topology on ms timescale. Preview of where commercial AI fabrics are heading.
- **Google Aquila** (NSDI 2022) is a separate low-latency scale-up fabric with shared-memory semantics.
- **Meta's rail-switched Ethernet fabric** is the hyperscale AI fabric documented for the 24k-H100 clusters. Two-plane per-GPU (rail-switched + general); RoCE + adaptive routing; a reference point for large AI builds.
- The **decision axes** are: cost per bit of bisection, bisection symmetry, locality sensitivity, fault-domain shape. Name all four when comparing alternatives.
- For a fresh AI cluster targeting NCCL AllReduce: **rail-optimised fat-tree is the default**; alternatives need an explicit justification.
- A credible design doc states "rail-optimised fat-tree chosen because X; DragonFly+/Jupiter/Meta alternatives considered and rejected because Y" with a one-line justification per dimension.
