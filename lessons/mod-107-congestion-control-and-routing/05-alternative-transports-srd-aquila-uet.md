# Alternative Transports: SRD, Aquila, UET

DCQCN-on-RoCE (Chapters 2 and 4) is the default and will remain so for several years. But three *alternative transports* are either already deployed at hyperscale (AWS SRD, Google Aquila) or shipping as a standards-body spec (UEC UET v1.0, June 2025), and understanding them is a role competency. If you are briefing procurement or an architecture review on next-generation fabric, these three are the alternatives you must be able to characterise.

This chapter reads each as a design document — what problem it solves, what the authors chose to spend design effort on, what it costs, and what the build-vs-buy decision actually looks like. The aim is not to pick a winner (there isn't one, uniformly) but to give you the vocabulary to reason about *which* transport fits *which* workload and procurement posture.

Primary references:

- Shalev et al., *"A Cloud-Optimized Transport Protocol for Elastic and Scalable HPC,"* IEEE Micro (ICPP 2020-era) — AWS Scalable Reliable Datagram (SRD). The authoritative AWS paper is Shalev, Ayoub, Bshara, Sabbag, *"Supercomputing in the Cloud with Elastic Fabric Adapter,"* AWS re:Invent and the follow-on public papers. [ieeexplore.ieee.org/document/9105080](https://ieeexplore.ieee.org/document/9105080) (and the AWS re:Invent recordings).
- Gibson, Hare, Fornell, Fox, Ganly, Grobler, Hassan, Lai, Lin, Mistry, Monaghan, Roy, Sheth, Stansbury, Vahdat, *"Aquila: A unified, low-latency fabric for datacenter networks,"* NSDI 2022 — [usenix.org/conference/nsdi22/presentation/gibson](https://www.usenix.org/conference/nsdi22/presentation/gibson). Google's low-latency scale-up fabric.
- Addanki et al., *"Falcon: Reliable, Low Latency Hardware Network Transport,"* USENIX ATC 2024 — Google's post-Aquila hardware transport. [usenix.org/conference/atc24/presentation/addanki](https://www.usenix.org/conference/atc24/presentation/addanki). Context for where Aquila evolved to.
- *Ultra Ethernet Transport Specification v1.0,* Ultra Ethernet Consortium, June 2025 — [ultraethernet.org/specifications](https://ultraethernet.org/specifications/).
- Ultra Ethernet Consortium whitepapers — [ultraethernet.org](https://ultraethernet.org/).
- AWS *Elastic Fabric Adapter (EFA) User Guide* — [docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html). The operational product that wraps SRD.
- AWS *libfabric + EFA provider* — [github.com/ofiwg/libfabric](https://github.com/ofiwg/libfabric) (search for EFA provider). The programmatic surface.

## The common problem

All three transports attack the same observation: **RoCE's reliable-connected (RC) semantics, inherited from InfiniBand, are a poor fit for a large, lossy Ethernet fabric used by AI workloads.** The specific pain points:

1. **Go-back-N retransmission.** One dropped packet NAKs everything after it on the QP. On a spraying fabric this is catastrophic — the spray itself causes reordering, which looks like loss to a GBN NIC.
2. **Per-connection state.** Every QP is a stateful endpoint on both sides. At large scale (tens of thousands of QPs per host) this is firmware-memory-expensive.
3. **PFC + DCQCN tuning burden.** The two-layer tuning problem is nontrivial and must be redone for every link speed and buffer architecture.
4. **Switch homogeneity assumption.** DCQCN works best when every switch on the path has the same WRED curve, buffer architecture, and PFC config. Heterogeneous fabrics (many vendors, multi-generation silicon) are hard.

Each of SRD, Aquila, and UET takes a different stance on how deep a rewrite is required to fix these.

## AWS SRD — Scalable Reliable Datagram

### What it is

**Scalable Reliable Datagram** is the transport protocol inside AWS's Elastic Fabric Adapter (EFA) NIC. It is **owned by AWS**, implemented in the Nitro / EFA hardware, exposed to applications via `libfabric` + `libibverbs` as a non-RC verbs provider.

AWS first described SRD in 2019 and published the detailed design in 2020. It is the transport underneath all AWS EC2 HPC and ML instances (`hpc6a`, `p5`, `trn1`, and successors). The customer-facing product is EFA; the transport is SRD.

### The seven design choices

1. **Unreliable datagram semantics at the wire; reliability layered at the sender.**
   SRD emits datagrams (no per-connection state at the wire level) and the sender maintains per-flow reliability — ACK bitmap, retransmit on NAK or timeout. The receiver has no state to track; it just emits an ACK with a sequence number. Loss recovery is single-packet retransmit, not go-back-N.
2. **Multi-path by default.**
   Every packet gets an ECMP hash (via UDP source port rotation) that spreads the flow across all paths. SRD's reliability layer handles the reordering that results. In AWS terminology this is "multi-path reliable delivery."
3. **Out-of-order delivery to the application.**
   `libfabric` consumers are expected to tolerate out-of-order packets; the sender may reorder within a message boundary. This matches MPI-style messaging and NCCL's collective structure (NCCL re-orders via its buffer manager).
4. **ECN-based CC.**
   Uses standard ECN marking from switches; sender response is a proprietary rate-limiter tuned for the AWS fabric. Not DCQCN specifically — AWS calls it "relaxed CC" that trades some fairness for faster convergence.
5. **No PFC.**
   SRD runs on a *lossy* Ethernet fabric. Loss is normal and handled by the single-packet retransmit. This is the single largest architectural difference from RoCE.
6. **Microsecond-scale retransmit timers.**
   The NIC tracks per-packet RTT and fires retransmit based on measured RTT, not fixed long timers. Loss recovery completes in tens of microseconds.
7. **Hardware-accelerated end-to-end.**
   SRD is implemented in Nitro hardware; the host CPU never sees the transport. Latency is comparable to or better than RoCE-RC on a lossless fabric.

### What's good

- **PFC-free.** No PFC storms, no deadlock, no watchdog tuning. The operational burden is a fraction of DCQCN-on-RoCE.
- **Scales to extreme flow counts.** AWS runs training clusters with ten-thousand-way collectives; SRD's lack of per-QP state is what makes that practical.
- **Works on heterogeneous fabric.** The sender's reliability layer doesn't depend on switch cooperation beyond ECN.
- **Public benchmarks are strong.** AWS publishes `aws-ofi-nccl` plugin benchmarks that compare well against native RoCE on the same raw bandwidth.

### What's bad / what you can't have

- **AWS-only.** SRD is in Nitro silicon; the only way to run it is on AWS EC2.
- **Not RDMA-standard.** SRD does not implement full IB verbs RC semantics. Applications must use `libfabric` or the limited EFA verbs provider. Legacy RDMA apps that depend on RC-style ordering and `ibv_post_send` with WR_OPCODE_RDMA_WRITE need porting.
- **Rate control tuning opaque.** The CC algorithm is proprietary; AWS does not expose knobs. You cannot tune SRD for a particular workload the way you can tune DCQCN.
- **No lossless property for storage.** If you want a lossless class for storage, you need a separate VPC-level construct (or a different transport on the same fabric, which AWS does not offer).

### Build-vs-buy

**Buy. Or rather, rent.** SRD is available by using AWS EFA-equipped instances. There is no "build" option. The decision is whether to run your AI training on AWS at all. If yes, you get SRD; if no, you do not.

### What SRD teaches you

Even if you never run on AWS, SRD is evidence that a PFC-free, multi-path, lossy-fabric RDMA transport works at scale. It is the public-domain counterpoint to the DCQCN-on-RoCE-plus-PFC orthodoxy. The UEC spec (below) is in many ways SRD's design principles distilled into a standard.

## Google Aquila (and what came after)

### What it is

Aquila is Google's in-house, data-centre, *low-latency* fabric, described in NSDI 2022. The authors' framing: standard RoCE + Ethernet is latency-floor-limited by hop-by-hop store-and-forward; a low-latency fabric designed from scratch can push p99 RTT below 10 μs across a whole rack-group.

Aquila is a custom chip (not a merchant ASIC), a custom switch design, and a custom transport protocol. Google designed and built the whole stack.

### The design choices

1. **Custom silicon — "GNet."**
   Google designed its own ASIC (GNet) instead of using Broadcom / NVIDIA merchant switch silicon. The ASIC supports a transport called GSP (Generic Service Protocol) and uses source-routed, flexible-topology forwarding.
2. **Low-latency cell-based switching.**
   Aquila's switch forwards fixed-size cells (not variable-size packets), which bounds per-hop latency to hundreds of nanoseconds. Variable-size packets are segmented at ingress and reassembled at egress.
3. **Hybrid fabric — Clos spine + Aquila pod.**
   Aquila does not replace Google's whole DC fabric; it is a low-latency *pod* fabric used for the most latency-sensitive workloads (GKE scheduling, in-memory data-serving, a subset of ML). The rest of Google's DC uses Jupiter-style Clos.
4. **In-fabric hardware transport.**
   GSP is implemented in the GNet silicon. Reliability, ordering, and CC are all in the switch ASIC, not the NIC firmware.
5. **Non-standard — no public API.**
   GSP is not an open protocol. Internal Google applications use RPC frameworks built on top of it; there is no public verbs or libfabric equivalent.
6. **Published for the architecture community.**
   The NSDI 2022 paper describes the design in enough detail that architects can learn from it, but Google does not productise or license Aquila.

### Falcon — the follow-up

In 2024, Google published Falcon (USENIX ATC 2024), a hardware network transport that **retains the hardware-transport idea** but moves it **back to the NIC** (rather than the switch). Falcon runs on Intel IPUs and similar hardware and is described by Google as a successor-generation platform for AI workloads. Falcon's architectural stance:

- NIC-side hardware transport (not switch-side).
- Flow-level rate control with INT-style per-hop telemetry (HPCC-shaped).
- Compatibility with standard Ethernet.

The reason to mention Falcon alongside Aquila: Google's trajectory is not "Aquila won; everyone else is behind." It is "Aquila proved what hardware transport can do; Falcon brings the ideas back to a standard-Ethernet substrate so partners can benefit." For 2026 procurement, Falcon is the more plausible touchpoint.

### What's good about Aquila / Falcon

- **Ultra-low latency.** Aquila's single-digit-microsecond p99 fabric RTT is difficult to beat with merchant silicon.
- **End-to-end hardware transport.** Removes the CPU from the fast path entirely.
- **Flexible topology.** Aquila supports source-routed topologies that merchant ASICs with fixed forwarding tables cannot.

### What's bad / what you can't have

- **Not procurable.** Aquila silicon is Google-internal. Falcon ships on Intel IPUs and Google-partner hardware and is less mass-market than SRD or DCQCN.
- **Proprietary transport.** No standard API.
- **Deployment is Google-only.** Outside Google you cannot run GSP; you can run Falcon only in specific OEM environments.

### Build-vs-buy

**Neither build nor buy.** Aquila is a reference design — you read it to learn the architecture, not to procure it. Falcon is procurable but limited in availability.

### What Aquila teaches you

The key lessons that generalise:

1. **Hardware transport is worthwhile.** When latency targets are tight, moving reliability, CC, and ordering into silicon is the only path. Spectrum-X's in-fabric CC (`mod-104` Chapter 4) is a less radical version of the same idea.
2. **Cell-based switching bounds latency.** Merchant silicon has variable-size packet forwarding; Aquila's choice to segment into cells is non-standard and effective for latency.
3. **Hybrid fabric is a legitimate choice.** You do not have to replace your whole DC to get low latency somewhere; a low-latency pod with a standard Clos around it can work.

## UEC UET — Ultra Ethernet Transport v1.0

### What it is

UET is the Ultra Ethernet Consortium's specification for a modern RDMA transport on Ethernet. Version 1.0 was published June 2025 after a two-year public development cycle under the Linux Foundation. It is **a standard**, not a product — vendors implement it in NICs and switches.

The UEC itself is a consortium of over 70 members including (as of 2025) AMD, Arista, AWS, Broadcom, Cisco, Dell, HPE, Intel, Juniper, Meta, Microsoft, NVIDIA, Oracle, and many smaller vendors. The scope of membership signals industry-wide consensus that RoCE is reaching its limits.

### The seven design pillars

UET v1.0 is organised around seven architectural choices (the UEC whitepapers call these "pillars"):

1. **Open and multi-vendor.**
   The spec is published, royalty-free, and expected to be implemented by multiple NIC and switch vendors interoperably.
2. **Modern transport — not RC.**
   UET defines its own reliability and ordering primitives, inspired by but not identical to IB RC. It supports multiple ordering modes (strict, out-of-order reassembled, unordered datagram) selected per connection.
3. **Packet spraying built in.**
   Spraying at the ECMP layer is the default. UET transport handles the resulting out-of-order delivery.
4. **Selective retransmission (IRN-style).**
   Lost packets are retransmitted individually; go-back-N is gone.
5. **Receiver-driven credit (EQDS-shaped).**
   Receivers issue credit; senders transmit only against credit. Combined with selective retransmit, this makes PFC unnecessary.
6. **In-band telemetry CC (HPCC-shaped).**
   Each packet carries (optionally) INT-style telemetry; sender's CC uses the per-hop information to compute precise rates. This is the HPCC lineage.
7. **In-network collectives.**
   The switch (if capable) can execute reduction collectives (sum, broadcast, etc.) in the fabric itself, offloading from GPUs. The lineage here is NVIDIA SHARP (`mod-103` Chapter 4) and similar.

### What's good

- **Multi-vendor.** The point of UEC is that you can buy Broadcom + NVIDIA + Intel and have them interoperate. No single-vendor lock-in.
- **PFC-free.** Receiver credits make PFC unnecessary. Operationally huge.
- **AI-first design.** Unlike RoCE (which inherited IB's design for HPC and was adapted for AI), UET was designed for AI collective workloads from day one.
- **Research-grounded.** Every pillar has an identifiable research lineage (IRN, EQDS, HPCC, SHARP). It is not a design-committee spec.

### What's bad / what will take time

- **New silicon required.** Current RoCE NICs and switches cannot run UET. UEC-compliant hardware ships from mid-2025 onward (Broadcom Thor2, NVIDIA roadmap NICs, Intel + partners, Astera Labs); mass availability is a 2026–2027 story.
- **Applications need porting.** `libfabric` has a UEC provider in development; `libibverbs` compatibility layer is defined but new. NCCL will add a UEC path but the first production workloads will discover edge cases.
- **No long production track record.** DCQCN has ten years of hyperscaler production; UEC is years out from that. Early adopters will catch bugs the spec doesn't anticipate.
- **Partial deployment is not useful.** UET's benefits require UET-capable everything: NIC, switch, management plane. A fabric that is half-UEC and half-RoCE requires deliberate dual-plane engineering.

### Build-vs-buy

**Buy** — from any UEC member. The UEC ecosystem is designed so you can mix vendors. The decision is "when to commit" — buy now and be an early adopter, or wait for the second generation and buy in 2027.

The common procurement posture in 2026: **split the fleet.** Keep the current pods on Spectrum-X + DCQCN; put the next pod on UEC-compliant hardware and run the two in parallel. Compare operational experience, measure busbw and fairness, then make the next large commitment on evidence rather than vendor roadmap. This is the posture Meta and Microsoft have publicly discussed.

### What UET teaches you

Even if you do not buy it now, UEC v1.0 is the clearest statement of what the industry believes the next generation looks like. The pillars map one-to-one to research papers you have read (Chapter 1); the spec is in effect an engineering synthesis of a decade of academic work.

## The comparison matrix

| Dimension | DCQCN / RoCE (reference) | SRD / EFA | Aquila / Falcon | UET / UEC v1.0 |
|---|---|---|---|---|
| **Availability** | NVIDIA / Broadcom / Intel / Arista et al. | AWS only | Google-internal (Aquila); Intel IPU + partners (Falcon) | UEC members (multi-vendor, from mid-2025) |
| **Ordering** | Strict RC | Out-of-order; reliable datagram | Hardware-reliable, implementation-defined | Flexible per-connection (strict / OOO / unordered) |
| **Reliability** | Go-back-N | Single-packet retransmit | Hardware reliability | Selective retransmit |
| **CC signal** | ECN → CNP → NIC rate | ECN → proprietary rate limiter | Hardware in-fabric | INT-style per-hop + receiver credit |
| **PFC required** | Yes | No | No | No |
| **Transport locus** | NIC firmware + verbs | NIC hardware (Nitro) | Switch ASIC (Aquila) / NIC hardware (Falcon) | NIC hardware |
| **Spraying** | Requires AR or Spectrum-X | Built-in | Built-in | Built-in |
| **Multi-vendor** | Yes, but with per-vendor DCQCN tuning | No (AWS only) | No | Yes (ecosystem goal) |
| **Research lineage** | Zhu 2015 + MSFT ops | AWS internal + public papers | Google NSDI 2022 | IRN + EQDS + HPCC + SHARP |
| **Production track record (2026)** | 10+ years of hyperscaler | 5+ years of AWS | 4+ years of Google internal | <1 year |
| **Procurement posture** | Default; well understood | AWS workloads | Not procurable (Aquila); limited (Falcon) | Early-adopter or wait |
| **Tuning burden** | High (two-layer DCQCN + PFC) | None exposed | None exposed | Lower — receiver credit replaces much tuning |

Read down the columns to compare transports; read across the rows to see what each dimension gives you.

## The build-vs-buy decision framework

For a given AI procurement, use this five-question framework to sort the transport choice:

1. **Where will the workload run?**
   - *AWS* → SRD (no alternative).
   - *Google-internal partner* → consider Falcon.
   - *On-prem or sovereign* → DCQCN or UET (not SRD / Aquila).

2. **What generation is the silicon?**
   - *Pre-2024 NICs (CX-6 / Jericho-2 era)* → DCQCN is the only mature option.
   - *2024-2025 generation (CX-7 / Spectrum-4 / Jericho-3 AI)* → DCQCN with AR, or UEC-ready if the NIC supports it. Early UET adoption possible.
   - *2025+ UEC-compliant (CX-8 UEC mode, Broadcom Thor2, Intel UEC)* → UET is a credible primary choice.

3. **How tolerant are you to a new-protocol learning curve?**
   - *Highly risk-averse (bank, regulated industry)* → DCQCN, lots of lead time.
   - *Research-lab, aggressive adoption* → UET as early as hardware ships.
   - *Hyperscaler at scale* → split fleet, run both in parallel.

4. **What is the collective-library runway?**
   - *NCCL ≤ 2.20 only* → DCQCN only.
   - *NCCL ≥ 2.24 with UEC provider* → UET in play.
   - *Non-NCCL (RCCL, MSCCL, oneCCL)* → check each library's UEC support separately.

5. **What is your operational story for PFC?**
   - *PFC is working today but stressful* → UEC is attractive (eliminates PFC).
   - *PFC is a non-event, you have mature DCQCN tuning* → the move to UEC should be driven by *other* benefits (multi-vendor, spraying), not PFC avoidance.
   - *No PFC experience* → either learn DCQCN *or* wait for UEC; do not start on a hybrid.

### The common 2026 answers

- **Medium-large enterprise, Spectrum-X, 2024 pod.** DCQCN on RoCE with Spectrum-X AR + in-fabric CC. Not changing in this generation.
- **Hyperscaler, 2025 pod.** Spectrum-X or equivalent today; UET design work for 2026–2027 pod.
- **AWS EC2 training cluster.** SRD. The transport choice is downstream of the cloud choice.
- **Sovereign AI, 2025+.** Picking vendors carefully, often one of the UEC members, with UET as a live option. Vendor conversation specifically includes the UEC roadmap.
- **Academic / lab environment.** Whichever is on hand; experimental UEC deployments where silicon is available.

## The hand-wave to avoid

A vendor pitch will often say "our next generation runs UEC, so you should buy now." Three questions to ask back:

1. **Which exact UET version is implemented?** v1.0 is one spec; v1.1 and beyond are expected. Hardware that implements v1.0 may not inter-operate cleanly with v1.1 when it ships.
2. **What is the interoperability matrix with other UEC members?** The point of UEC is multi-vendor. If the vendor's answer is "we interoperate with ourselves," that is single-vendor UET, not UEC.
3. **What is the fallback path?** If UET has an issue in production, can the hardware fall back to RoCE? If no, that is a risk; if yes, that is a feature.

Credible answers exist. Vague answers are a signal.

## What belongs here vs. elsewhere

- **This chapter:** the three alternative transports (SRD, Aquila, UET) as research + procurement subjects.
- **Chapter 1:** the research-paper family that each transport inherits from.
- **Chapter 2:** DCQCN tuning — relevant to the DCQCN baseline that SRD / UEC alternative is being compared against.
- **Chapter 3:** adaptive routing + packet spraying — the fabric-side mechanism UEC depends on.
- **`mod-104` Chapter 7:** UEC v1.0 at module-level depth (its own chapter in the mod-104 RoCE / Ethernet track).
- **`mod-113`:** vendor-engagement patterns, the "which exact UET version" cross-examination script.

## Summary

- **Three alternative transports matter in 2026:** AWS SRD (AWS-only), Google Aquila / Falcon (not procurable; reference design), UEC UET v1.0 (multi-vendor, shipping 2025+).
- **All three are responses to the same four pains of DCQCN-on-RoCE:** GBN retransmit, per-connection state, two-layer tuning burden, switch-homogeneity assumption.
- **SRD** is proof that PFC-free, multi-path, lossy-fabric RDMA scales. Rented from AWS, not procurable.
- **Aquila** is Google's end-to-end hardware transport in custom silicon. Educational reference, not procurable. **Falcon** is the successor that brings the ideas back to standard Ethernet.
- **UET v1.0** is the industry consortium answer — PFC-free, spraying-native, selective-retx, flexible-ordering, in-network-collectives, multi-vendor. Shipping on new silicon from mid-2025.
- **Build-vs-buy framework:** five questions — cloud vs. on-prem, silicon generation, risk tolerance, NCCL / collective runway, PFC operational maturity.
- **Common 2026 posture:** split the fleet. Keep existing pods on DCQCN / Spectrum-X. Pilot UEC on a new pod. Make the next large commitment on evidence.
- **The hand-wave to avoid:** "our next generation runs UEC." Ask which version, what interoperability, what fallback.
- **These three are the vocabulary** you must have in a 2026 vendor review. You do not have to pick one; you have to be able to characterise all three.
