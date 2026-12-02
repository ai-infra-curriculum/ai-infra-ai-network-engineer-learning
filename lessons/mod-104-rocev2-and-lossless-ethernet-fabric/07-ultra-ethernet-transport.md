# Ultra Ethernet Transport: What UEC v1.0 Standardises

RoCEv2 is a 2014 protocol built on an IB transport designed for the mid-2000s. DCQCN is a 2015 congestion-control scheme. The PFC-plus-ECN model you learned in Chapter 2 works, but it is held together by careful tuning and the PFC watchdog, and it does not elegantly scale to the all-to-all collectives of trillion-parameter models.

The **Ultra Ethernet Consortium (UEC)** is the industry's answer. Formed in 2023 under the Linux Foundation, it has produced the **Ultra Ethernet Specification v1.0** (June 2025) — a comprehensive stack defining link-layer, transport-layer, and in-network-collective behaviours purpose-built for AI and HPC workloads on Ethernet.

This chapter frames **what UEC changes**, **what carries over** from RoCEv2, **who has committed**, and **when you will care operationally**. The goal is not to teach the protocol — the specification is public and runs to hundreds of pages. The goal is to let you reason about the transition when your next fabric generation is quoted with "UET support" or "UEC-compliant" in the datasheet.

Primary source: the UEC specification v1.0, downloadable from [ultraethernet.org](https://ultraethernet.org/). The [UEC whitepaper (July 2023)](https://ultraethernet.org/wp-content/uploads/sites/20/2023/10/23.07.12-UEC-1.0-Overview-FINAL-WITH-LOGO.pdf) is the readable orientation; the spec itself is the operational reference.

## What's wrong with RoCEv2 that UEC is trying to fix

Five structural problems:

1. **Static ECMP + long-lived RoCE flows = hash polarisation.** Chapter 1's UDP src-port diversity trick is a workaround. Per-packet spraying is the structural fix, but RoCE transport (IB RC) demands in-order delivery, so the fabric cannot spray without the HCA re-ordering. Spectrum-X (Chapter 4) does this with proprietary extensions; UEC standardises it.
2. **End-to-end ECN is slow.** One RTT for a congestion signal to reach the source is ~10–50 μs on a two-tier fabric — comparable to the duration of a single NCCL chunk at 400 Gb/s. The controller is always chasing.
3. **PFC is a fragile fallback.** Every production RoCE fabric has PFC storms in its post-mortems. The industry would prefer PFC to be an edge case, not the safety net.
4. **IB BTH ordering constraints are inherited from a mid-2000s fabric assumption.** Modern AI workloads do not actually require strict per-packet ordering on every flow; they require per-message completion. Separating those concepts frees the transport to deliver packets out of order and only commit messages in order.
5. **No in-network collectives on commodity Ethernet.** IB's SHARP (`mod-103` Chapter 4) does in-network reductions; Ethernet has had no standard equivalent. Spectrum-X has partial support; the UEC specifies **in-network collectives (INC)** as a transport-layer primitive.

UEC's thesis: all five are solvable if you redesign the transport, and the physical Ethernet layer underneath is fine.

## The five pillars of UEC v1.0

UEC v1.0 defines the **Ultra Ethernet Transport (UET)** as a new transport layer, taking the place that IB's transport (with RoCEv2's UDP wrapper) occupies today. The five headline features:

### 1. Packet spraying with out-of-order delivery

Every packet of a UET message can take a different path through the fabric. The destination's **packet reception engine** (PRE) buffers received packets and delivers the *message* to the application only when all packets have arrived and the message is complete. The fabric is free to use any load-balancing strategy — ECMP, per-packet, adaptive, random — without the transport needing in-order delivery guarantees per packet.

Generalises Spectrum-X's adaptive routing into a standard. Every UEC-compliant NIC must implement the PRE.

### 2. Flexible ordering semantics

UET distinguishes **message order** (completions within a connection are delivered in order to the application) from **packet order** (packets on the wire). Applications that only need message-level ordering (most AI collectives) get the fabric-side freedom to spray. Applications that need strict ordering (some RDMA READ patterns, atomic operations) can request it per-message.

### 3. Receiver-driven credit flow control

Instead of the IB-style fabric-wide credit (IB) or PFC backpressure (RoCE), UET uses **end-to-end receiver credit**: the receiver tells the sender how many packets it is willing to accept. The sender cannot send more than that credit allows. Congestion control becomes a function of receiver state + in-band telemetry rather than switch-side ECN.

This is functionally similar to HPCC's window-based approach (Chapter 5) and to InfiniBand's end-to-end credit, generalised for the Ethernet fabric.

### 4. In-band telemetry and congestion signalling

UET packets carry telemetry fields that each switch can update with its local queue state. The receiver synthesises telemetry across all hops into a per-flow congestion estimate and feeds back to the sender via the credit scheme. Reaction time is **sub-RTT** (no round trip; the telemetry is in-band).

Replaces the DCQCN end-to-end loop with a precision in-band mechanism.

### 5. In-network collectives (INC)

UET defines a **switch-side collective primitive**: the switch can execute a reduction operation (add, min, max, reduce-scatter fragments) on in-flight packets and emit the result. The semantics are modelled after IB's SHARP but defined in the Ethernet / UET context.

Not every UEC-compliant switch will implement INC (it's an optional feature of the spec), but the spec defines the wire protocol so that compliant switches can interoperate.

## What carries over from RoCEv2 (and what doesn't)

The UEC is deliberately a **replacement for the RoCE transport**, not a replacement for the Ethernet stack. What the UEC preserves:

- Standard 802.3 Ethernet physical / link layer (you can use the same cables, optics, and ASIC MACs).
- Standard 802.1Qbb PFC available as a safety net (not the primary mechanism).
- Standard IP routing and ECMP — the switch forwarding plane is mostly unchanged.
- DSCP / ECN marking retained for coexistence with non-UET traffic on the same fabric.
- BGP / EVPN control plane and multi-tenant overlays unchanged.

What the UEC replaces:

- The transport layer. UET ≠ IB BTH. New headers, new opcodes, new state machine.
- The congestion-control scheme. No DCQCN. UET defines its own CC.
- The reordering model. UET expects out-of-order; RoCE does not.
- The collective primitive. INC is a first-class feature.

What this means operationally: a UET-capable NIC and a UET-capable switch can run UET natively. A UET-capable NIC talking to a non-UET switch must fall back to RoCEv2 for interoperability — the UEC specification defines this fallback mode. You will likely spend 2026–2027 running **mixed fabrics** where some traffic is UET and some is RoCE, and the engineering work is to configure both cleanly on the same ports.

## Who has committed

Public UEC membership (from [ultraethernet.org/members](https://ultraethernet.org/members/)) spans the key vendors and end users. As of the v1.0 publication:

- **Steering members**: AMD, Arista, Broadcom, Cisco, Eviden/Atos, HPE, Intel, Meta, Microsoft, NVIDIA, Oracle.
- **Contributor and adopter rosters** include most tier-1 ASIC vendors, major server OEMs, and hyperscalers.

The two that matter for engineering reality:

- **Microsoft Azure** has been public about building toward UET for the next-generation RDMA fabric.
- **Meta** co-authored key parts of the specification, especially the in-network collectives sections.

Vendor-shipping-today status (end of 2026):

- Broadcom has shipping Tomahawk-5-AI silicon with UEC-aligned features.
- NVIDIA's Spectrum-X / BlueField roadmap aligns with UEC primitives even as Spectrum-X continues to exist as a proprietary stack; expect convergence.
- Arista, Cisco, Juniper all have UEC-compliant switch SKUs on their 2026-2027 roadmaps.
- UET-capable NICs: Broadcom's and NVIDIA's AI-focused HBAs are leading; others coming.

The pragmatic engineer's read: **UEC is the next generation of AI-Ethernet fabrics, shipping in volume in 2026–2027**. Your next build (2027+) will likely be UET-native with RoCEv2 fallback. Your current build (2024–2026) is RoCEv2.

## What ratification v1.1+ is adding

Public roadmap items under consideration for the next spec revisions (from UEC statements of direction):

- **Security primitives.** Line-rate encryption on the transport (beyond MACsec at the link layer), tenant isolation at the UET layer.
- **Multi-pathing refinements.** Better flow-affinity heuristics for workloads that benefit from some stickiness.
- **Collective extensions.** More INC operations beyond reductions (e.g., all-gather, broadcast primitives).
- **PFC-free operation.** Fully credit-based lossless without any 802.1Qbb assistance. This is the ambition; v1.0 still allows PFC as a belt-and-braces.

The ambition over the spec's lifetime is that PFC becomes legacy — like IB's link-layer credits, UET's end-to-end credit model is intended to make link-layer PAUSE unnecessary. This is a decade-scale transition.

## What an engineer should take away today

Three operational implications now, even while most of your fabric is RoCEv2:

1. **Buy UEC-capable silicon in new refreshes.** Even if you run RoCEv2 today, the ASIC and NIC generation you buy in 2026 should be UEC-capable so you can migrate when your workload or scheduler supports it.
2. **Keep the fabric-congestion-control knobs legible.** When UET ships into your fabric, you will want to reason about DCQCN running on some flows and UET CC on others. Observability per protocol (which TC carries which transport) is the operational prep.
3. **Watch the NCCL / RCCL / MSCCL backends.** The collective libraries are where UET adoption lands in user workloads. NCCL's roadmap (public GitHub issues) includes UET transport backends; follow the dev list. Until the collective library supports UET, the fabric feature is invisible to the workload.

## Where the risks are

Four honest risks to UEC adoption, in order of likelihood:

1. **Vendor fragmentation.** v1.0 has a wide optional surface (INC is optional, encryption is optional, PFC-free is permitted not required). Early implementations will subset the spec differently; interop pain will dominate the first 18 months of shipping.
2. **NIC complexity.** The PRE and credit-state tracking are considerably more NIC state than RoCEv2 needs. Early UET-capable NICs will be expensive; firmware will be immature. Expect 12–24 months of firmware churn.
3. **Workload readiness.** NCCL's integration is on the roadmap but not production-ready as of this writing. Until the frameworks ship UET-enabled, the ASIC capability is idle.
4. **The "good-enough" problem.** RoCEv2 + Spectrum-X works. Teams that have invested in tuning their current fabric will not migrate aggressively. Adoption will be driven by greenfield builds, not retrofits.

None of these kills UEC; all of them slow it. The engineer's posture is "track it closely, do not deploy prematurely."

## Positioning: UEC vs. RoCEv2 vs. InfiniBand

A compact table for Chapter 8's boundary discussion:

| Dimension | InfiniBand (NDR/XDR) | RoCEv2 (today) | UET (UEC v1.0, 2027 target) |
|---|---|---|---|
| Lossless mechanism | Link-layer credit | PFC + ECN + DCQCN | End-to-end credit + in-band CC (PFC optional) |
| Multipathing | Static SM-driven LFT (per QP) or AR on Quantum-2+ | Static ECMP + src-port diversity; adaptive on Spectrum-X | Packet-spraying with in-NIC reorder, standardised |
| Congestion control | AR-based + QCN (rare) | DCQCN (ConnectX fw) | In-band telemetry + receiver credit |
| In-network collectives | SHARP (mature) | Spectrum-X partial; no standard | INC (optional feature, standardised) |
| Vendor ecosystem | NVIDIA-dominated | Broad (Broadcom/NVIDIA/Arista/Cisco) | Broad (every major vendor committed) |
| Operational maturity | High (25 years) | High (10+ years at hyperscale) | Early |
| Workload integration | NCCL/UCX/MPI mature | NCCL/UCX/MPI mature | NCCL integration in progress |

Chapter 8 uses this table to draw the specific inference-vs-training boundary.

## Summary

- **UEC v1.0 (June 2025)** standardises a successor transport for AI-training Ethernet fabrics. Core features: packet spraying + out-of-order delivery, flexible ordering, receiver-driven credit, in-band telemetry CC, and in-network collectives.
- UEC keeps the Ethernet physical/link layer and the IP/BGP/EVPN control plane. It **replaces** the RoCEv2 transport, DCQCN, and the reliance on PFC-as-safety-net.
- **Steering members** include AMD, Arista, Broadcom, Cisco, HPE, Intel, Meta, Microsoft, NVIDIA, Oracle, and more. Both hyperscaler axes (Azure, Meta) have publicly committed.
- Shipping silicon aligned with UEC is in market or on near-term roadmaps (Broadcom Tomahawk-5-AI, NVIDIA Spectrum generation, Arista/Cisco/Juniper SKUs). **Collective-library integration (NCCL/RCCL/MSCCL) is the critical dependency** for user workloads to benefit.
- The engineer's posture for 2026: run RoCEv2 well, buy UEC-capable silicon in refreshes, follow NCCL's UET roadmap, plan for a 2027–2028 greenfield-driven migration.
- UEC does not kill RoCEv2 overnight. Expect a 3–5 year coexistence window where both transports share fabrics.

Chapter 8 draws the boundary line: when is this (or RoCEv2, or UET) the right fabric choice, and when is InfiniBand still the correct answer — specifically for the `ai-infra-inference-engineer` peer role.
