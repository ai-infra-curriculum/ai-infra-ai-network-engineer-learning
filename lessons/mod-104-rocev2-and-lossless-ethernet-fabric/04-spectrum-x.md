# Spectrum-X: The NVIDIA Reference AI-Ethernet Platform

Chapters 1–3 built a generic lossless RoCE Ethernet fabric: IBTA RoCEv2 at the transport layer, PFC + ECN + DCQCN for congestion, any of five NOSes for the control plane. The design works. It is also *conservative*: end-to-end DCQCN takes a round-trip to react, PFC is a sledgehammer you hope never fires, and ECMP hash polarisation under elephant flows is a known weakness.

**Spectrum-X** is NVIDIA's bet that you can do better for AI-training traffic specifically, if you co-design the switch and the NIC. It bundles:

- **Spectrum-4** (SN5000-series) switches — 51.2 Tb/s ASIC, 400 Gb/s and 800 Gb/s port speeds, with **adaptive routing** and **hardware congestion control** targeted at RoCE.
- **BlueField-3 or ConnectX-7/-8** at the host side, with Spectrum-aware firmware.
- **Cumulus Linux** as the NOS (SONiC is also supported).
- **NetQ** as the telemetry and fabric-management plane.
- **DOCA** host-side libraries that integrate with the NIC CC and adaptive routing features.

This chapter frames Spectrum-X against the generic baseline from Chapters 1–3 so you can answer the two questions every AI-network engineer will be asked about it: *what does it actually do differently, and when is it worth it?*

## The generic baseline, in one paragraph

A Chapters 1–3 fabric handles RoCE congestion by:

- Switch marks ECN CE on WRED match → destination HCA emits CNP → source HCA runs DCQCN → source rate adjusts. Loop time: one network RTT, typically 10–50 μs across a two-tier fabric.
- Multipathing is **static ECMP**: packet hashes to one path for its entire QP lifetime. Elephant flows can collide on one path; the fabric cannot see that and cannot re-route.
- PFC backstops the lossless property when ECN was late.

The known weaknesses:

1. **Elephant-flow hash polarisation.** NCCL all-to-all with one QP per peer and many peers emits very long-lived, high-rate flows. Two of them hashing to the same uplink saturate that uplink while the parallel uplinks sit at 30 %. The fabric is underused and tail latency blows up.
2. **DCQCN reaction time.** 10–50 μs is slow on the scale of a modern NCCL chunk (~1–10 MB over 400 Gb/s is ~20–200 μs). The controller is always chasing the workload.
3. **PFC head-of-line blocking at pause time.** When PFC fires, all flows on that TC on that link pause — not just the congested one.

Spectrum-X attacks each of those three.

## Adaptive routing on Spectrum-X

### What it is

Instead of hashing a flow to one uplink for its entire life, the Spectrum-4 switch **per packet** chooses an uplink based on the live congestion of the candidate paths. The mechanism:

- Each switch port maintains a **queue-depth estimator** readable by the forwarding pipeline at line rate.
- For a packet arriving with multiple ECMP-equivalent next hops, the pipeline picks the next hop with the lowest estimated queue depth.
- Packets of a single flow can therefore end up on different paths — which means they arrive **out of order** at the destination.
- The destination ConnectX NIC performs **packet re-ordering in hardware** so the RoCE reliable-connected transport (which demands in-order delivery per IBTA Volume 1 Chapter 9) does not see the reordering.

The two-sided design is critical: adaptive routing on the switch is useless without the NIC's hardware reorder buffer. This is why Spectrum-X is marketed as a system, not a feature of the switch alone.

### Config surface, in Cumulus

```
nv set interface swp1-32 ar enable
nv set router bgp adaptive-routing enable
nv set qos adaptive-routing roce-mode on
nv set interface swp1-32 ar algorithm congestion-weighted
```

What the knobs do (names are indicative; check your Cumulus release notes):

- `ar enable` — enable adaptive routing on the port.
- `algorithm congestion-weighted` — which load-balancing heuristic. Spectrum-X also supports `random` and `round-robin`; congestion-weighted is the AI-fabric default.
- `qos adaptive-routing roce-mode` — tells the switch to prefer AR *for RoCE traffic specifically* (identified by DSCP 26 in the Chapter 2 mapping) and leave non-RoCE traffic on classic ECMP, so that TCP flows aren't gratuitously reordered.

### Measured impact

NVIDIA publishes end-to-end AI-training benchmarks on Spectrum-X vs. generic RoCE builds in its Spectrum-X whitepaper (link in `resources.md`). The headline is "up to **~1.6x effective bandwidth** on all-to-all collectives" by eliminating hash polarisation. The specific number depends on workload; what generalises is: **on all-to-all-heavy workloads with long-lived flows, static ECMP leaves bandwidth on the table, and per-packet adaptive routing closes the gap**. All-reduce ring is less affected because ring collectives naturally spread load; all-to-all is the stress test.

The portable lesson for engineers who are *not* using Spectrum-X: if your fabric is all-to-all heavy and you observe uplink imbalance, you can approximate adaptive routing's benefit with **flowlet-based adaptive hashing** (available on recent Broadcom silicon as "dynamic load balancing"), **UDP source-port diversity** (vary src_port per-QP so ECMP distributes), or **more parallel QPs per peer** (NCCL env `NCCL_IB_SPLIT_DATA_ON_QPS`). None of these approach Spectrum-X's precision, but all narrow the gap on commodity hardware.

## Hardware congestion control

### What it is

Spectrum-4 + ConnectX implements **hardware CC** (sometimes called "RTT-based CC" or NVIDIA's HPCC-descended congestion control) that:

- Does not rely on ECN marking at the switch. Instead, the switch emits a lightweight **congestion signal** to the destination NIC on every packet when the queue is loaded.
- The destination NIC synthesises the signal into a per-QP rate adjustment and signals the source.
- Reaction time is **sub-microsecond** rather than one RTT, because the signal is encoded in band and the NIC processes it in hardware.

The underlying research is close to Microsoft's **HPCC** (Alibaba/Microsoft co-authored, SIGCOMM 2019), which proved that *in-band telemetry* (INT) gives CC a much faster, more precise control signal than end-to-end ECN. Spectrum-X productises a variant of that idea.

### Config surface

```
nv set qos cc algorithm hw-cc
nv set qos cc telemetry-mode in-band
```

Host-side, DOCA exposes:

```
mlxconfig -d <bdf> set ROCE_CC_PRIO_MASK_P1=0x8 ROCE_CC_ALGORITHM_P1=HW_CC
```

### Interaction with DCQCN

Hardware CC **replaces** DCQCN on a Spectrum-X deployment. You enable one or the other. Running both is defined behaviour on recent firmware (hardware CC wins), but the operational habit is to pick one and stick with it. For non-Spectrum-X fabrics, DCQCN remains the right default.

### Operational caveat

Hardware CC is a vendor-specific implementation. If one of your top-of-rack switches is Spectrum-4 and another is Broadcom Tomahawk, the fabric cannot run hardware CC end-to-end — the Tomahawk ToRs do not generate the Spectrum signal. In practice, Spectrum-X is an **all-NVIDIA fabric** or you lose the feature.

## The NetQ telemetry story

NetQ is NVIDIA's fabric observability stack. It runs:

- An **agent on every switch** (Cumulus or SONiC) that collects LLDP, BGP, interface counters, PFC/ECN counters, routing state, and streams them to a central NetQ Cloud or on-prem NetQ Server.
- A time-series database (TSDB) and a query layer.
- A set of **AI-fabric-aware** dashboards (`nq show roce congestion`, `nq show roce ecn`, etc.) that present the Chapter 2–3 counters in RoCE-specific views.

Key NetQ CLI queries for the AI fabric:

```
netq show roce config          # per-interface PFC + DCB summary
netq show roce counters        # aggregate RoCE counters per leaf
netq show roce ecn             # WRED marking rates, per port per TC
netq show roce pfc             # PFC TX/RX, watchdog events
netq show flows                # top talkers by bytes/pps/duration
```

For a generic RoCE fabric without Spectrum-X, you build the equivalent with **gNMI subscriptions + Prometheus + Grafana** (Chapter 9 of `mod-109` is the full build). NetQ is the opinionated version: faster to stand up, locked to the NVIDIA stack. The engineering trade-off is tooling velocity vs. vendor lock-in.

## Spectrum-X vs. a generic RoCE build — the decision table

| Dimension | Generic RoCE (SONiC on Broadcom + ConnectX) | Spectrum-X (Cumulus/SONiC on Spectrum-4 + ConnectX) |
|---|---|---|
| **Congestion control** | DCQCN end-to-end; ~10–50 μs RTT | Hardware CC in-band; sub-μs |
| **Multipathing** | Static ECMP (or flowlet DLB on Trident/Jericho) | Per-packet adaptive routing with NIC reordering |
| **PFC** | Required as safety net | Still required (lossless property), but less heavily relied on |
| **MTU / jumbo** | 9000 B / 4096 B IB path MTU | Same |
| **Tenant isolation** | EVPN-VXLAN (Chapter 6) | EVPN-VXLAN (same) |
| **Telemetry** | gNMI + Prometheus + Grafana | NetQ (opinionated, integrated) |
| **Vendor coupling** | Heterogeneous (Broadcom switches + ConnectX NIC or any other combo) | NVIDIA end-to-end (Spectrum + ConnectX + BlueField) |
| **Price per 400G port** | Lower (whitebox pricing) | Higher (NVIDIA system pricing) |
| **AI-workload uplift** | Baseline | Vendor-reported ~1.6x on all-to-all-heavy workloads |

The honest engineering call:

- If your AI fabric is **all-NVIDIA already** (ConnectX + Cumulus + NetQ) and you are building > 1000 GPUs where collective efficiency is a real cost lever, **Spectrum-X pays for itself**. Microsoft Azure's ND H100 v5 and the Meta RSC cluster use similar in-fabric CC techniques.
- If you are building a smaller pod, a multi-vendor fabric, or a fabric where you need SONiC-on-Broadcom cost structure, **a tuned generic RoCE build (Chapters 1–3) is sufficient**. The 1.6x uplift is a number you should discount based on your actual workload mix — if you are 80 % ring all-reduce (today's default for LLM pretraining), the gap narrows substantially.

## Where Spectrum-X does not help

Two patterns where Spectrum-X does not change the answer:

1. **Storage traffic.** The storage fabric (Chapter 8 of `mod-108`) does not benefit from per-packet adaptive routing — storage flows are shorter-lived, less bursty, and TCP-ish (NVMe-oF is more loss-tolerant than RDMA collectives). You can run storage on the same leaf-spine, but don't justify Spectrum-X on storage alone.
2. **Inference serving.** Multi-node inference has very different traffic shapes (ask `mod-105` Chapter and the Chapter 8 boundary section): small bursty tensor-parallel exchanges, not sustained all-reduce. The in-fabric CC advantage is smaller. See Chapter 8 of this module for the full inference-engineer boundary discussion.

## What the Spectrum-X build teaches you

Even if you never deploy Spectrum-X, the architectural lessons generalise:

- **Per-packet (or per-flowlet) load balancing is where Ethernet AI fabrics are going.** The UEC v1.0 spec (Chapter 7) builds packet spraying into the standard. Spectrum-X is one of two shipping implementations today (Arista's Cloud Vision-managed R4 AI series is the other); in two years, every ASIC vendor will have a flavour of this.
- **In-band telemetry is where congestion control is going.** Spectrum-X's hardware CC, Alibaba's HPCC, Google's Swift — all converge on the pattern of lightweight in-band signalling rather than end-to-end ECN. The ECN story is not wrong; it is slow.
- **The ASIC and the NIC must co-design.** A switch that reorders needs a NIC that un-reorders. A switch that emits in-band CC signals needs a NIC that interprets them. This is why **buying one vendor's full stack is sometimes cheaper than buying commodity parts**, counter to the usual whitebox argument.

Chapter 5 turns to the published hyperscaler case studies to see which of these choices survived contact with 24k- and 32k-GPU production.

## Summary

- **Spectrum-X** is NVIDIA's reference AI-Ethernet platform: Spectrum-4 switches + ConnectX-7/-8 NICs + Cumulus/SONiC + NetQ, co-designed for RoCE AI training.
- The two architectural deltas vs. generic RoCE builds are **per-packet adaptive routing** (with NIC-side hardware reorder) and **in-fabric hardware congestion control** (sub-μs reaction vs. DCQCN's ~RTT).
- NetQ is the integrated telemetry stack — faster to stand up than a build-your-own gNMI+Prometheus+Grafana, at the price of vendor coupling.
- The reported uplift is workload-dependent: all-to-all-heavy workloads see large gains; ring all-reduce workloads see modest gains.
- Spectrum-X is an all-NVIDIA play. Mixed-vendor fabrics lose the in-fabric CC feature and much of the adaptive-routing benefit.
- The broader direction — per-packet LB, in-band CC, NIC/switch co-design — is where the industry is heading regardless of vendor (Chapter 7's UEC is this made standard).

Chapter 5 anchors these choices to Meta's and Microsoft's public experience.
