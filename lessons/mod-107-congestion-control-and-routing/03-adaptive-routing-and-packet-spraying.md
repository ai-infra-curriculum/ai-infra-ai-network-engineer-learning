# Adaptive Routing and Packet Spraying

ECMP with flow-level hashing — the default in every Ethernet and IB fabric for twenty years — assumes a fabric with many small flows. AI training is the opposite. A single AllReduce produces a small number of long, high-rate elephant flows that all land on a handful of ECMP buckets and *collide*. The spine links are ~80% idle while two or three of them are saturated. Bisection bandwidth is unused; collective busbw is bottlenecked by whichever link lost the ECMP lottery.

The two fixes are **adaptive routing (AR)** — switch-local load-balancing informed by real-time link utilisation — and **packet spraying** — splitting a single flow across all paths and letting the NIC reorder at the receive side. Both are production-shipped in 2026 (IB AR for a decade, Spectrum-X AR for H100-generation Ethernet, UEC spraying from June 2025 onward). Both have costs, and the NIC-side reorder cost is the single most important constraint on which you pick.

By the end of this chapter you can:

- Explain *why* ECMP under-utilises an AI fabric, with the math.
- Configure InfiniBand adaptive routing (AR) on a Quantum-2 / Quantum-X800 fabric and validate it is active.
- Reason about Spectrum-X Ethernet AR vs. Spectrum (vanilla) ECMP, including the NIC-side out-of-order handling.
- Read UEC v1.0's packet-spraying + flexible-ordering model as the clean-slate rewrite.
- Decide, for a given fabric design, which combination is worth the complexity.

Primary references:

- NVIDIA *UFM Adaptive Routing* and *Quantum Adaptive Routing* documentation — [docs.nvidia.com/networking/display/mlnxofed](https://docs.nvidia.com/networking/display/mlnxofedv) (search "Adaptive Routing").
- Zahavi et al., *"Quasi-Adaptive Routing on Fat-Trees with Probabilistic Packet Spraying,"* HPDC 2010 — one of the earliest IB AR papers. [doi.org/10.1145/1851476.1851480](https://doi.org/10.1145/1851476.1851480).
- Zahavi, *"D-Mod-K Routing Providing Non-Blocking Traffic for Shift Permutations on Real Life Fat-Trees,"* CCGRID 2010 — the routing-algorithm family IB uses.
- NVIDIA Spectrum-X whitepapers — [nvidia.com/en-us/networking/spectrum-x](https://www.nvidia.com/en-us/networking/spectrum-x/) and the *Spectrum-X Networking Platform* overview on [docs.nvidia.com](https://docs.nvidia.com/).
- Alizadeh et al., *"CONGA: Distributed Congestion-Aware Load Balancing for Datacenters,"* SIGCOMM 2014 — the Cisco-side academic ancestor for Ethernet adaptive routing. [doi.org/10.1145/2619239.2626316](https://doi.org/10.1145/2619239.2626316).
- Vanini et al., *"Let It Flow: Resilient Asymmetric Load Balancing with Flowlet Switching,"* NSDI 2017 — the flowlet-switching family. [usenix.org/conference/nsdi17/technical-sessions/presentation/vanini](https://www.usenix.org/conference/nsdi17/technical-sessions/presentation/vanini).
- *Ultra Ethernet Transport (UET) Specification v1.0,* UEC, June 2025 — [ultraethernet.org/specifications](https://ultraethernet.org/specifications/).
- Olteanu et al., *"An edge-queued datagram service for all datacenter traffic,"* NSDI 2022 — EQDS as the research blueprint for spraying. [usenix.org/conference/nsdi22/presentation/olteanu](https://www.usenix.org/conference/nsdi22/presentation/olteanu).

## Why ECMP under-utilises an AI fabric

Standard ECMP (Equal-Cost Multi-Path) in Ethernet and IB computes a hash over a per-flow tuple — typically `(src_ip, dst_ip, src_port, dst_port, protocol)` — and uses the hash to pick one of `N` equal-cost next hops. A flow is "sticky" to a single path for its lifetime. This is correct, intentional, and useful for TCP: it keeps packets of a flow in order.

The problem in AI: a rail-optimised fat-tree pod running a ring AllReduce across 1024 GPUs has — at any instant — exactly **1024 concurrent RoCE flows** on the compute fabric (one QP between each adjacent pair of ring participants). Each flow is pinned to one of `N` spine paths by hash, and `N` is the spine count per rail (typically 2–8 in a two-tier design). The number of flows per spine link is a binomial distribution:

```
flows_per_link  ~  Binomial(F, 1/N),  F = concurrent flows, N = spines
```

For `F = 128` (per-rail flow count: 1024 GPUs / 8 rails) and `N = 4` spines, the expected number of flows per spine link is 32 with standard deviation ~5. Variance means some spine links carry 20 flows and others carry 45. With long-lived elephant flows all pushing near line rate, **the over-provisioned spine link saturates** while others are half-idle. Busbw is capped by the *worst* link, not the average. A measurement summary from various NVIDIA and academic sources is that a 1:1 fat-tree running vanilla ECMP achieves 60–75% of its theoretical AllReduce busbw ceiling. Adaptive routing closes most of that gap.

The deep reason: **AllReduce's few-long-flows profile is pathological for a hash-based scheduler**. The more flows you have, the better the hash's law-of-large-numbers smoothing works. Twenty flows across four links averages out; 128 flows across 1024 links does not.

### Flowlet switching — the half-measure

Alizadeh's CONGA and its open-source cousins (Vanini's *Let It Flow*) introduced *flowlets*: packet bursts separated by gaps longer than a path's RTT, which can safely be rerouted without creating out-of-order delivery (because the sender has already paused). This buys you most of ECMP's resilience with some of AR's load balancing — if the application has natural gaps. AllReduce does not. The ring AllReduce is one continuous elephant flow per QP; there are no flowlets. Flowlet switching helps at fabrics with mixed workloads (AI + inference + storage), but **it does not fix AllReduce specifically.**

That matters: the two tools that actually move AllReduce busbw are **AR with per-packet decisions** (IB's canonical mechanism) and **packet spraying with NIC-side reorder** (UEC's direction). Flowlet switching is between the two in cost and in effectiveness.

## InfiniBand Adaptive Routing (AR)

### How it works

IB AR has been in production since Mellanox/NVIDIA's Switch-IB (2015) and is the default on Quantum and Quantum-2. It is mature. Two design choices define it:

1. **Per-packet adaptive at the switch.** The switch inspects its egress port utilisation in real time; for a packet whose destination has multiple equal-cost next hops, the switch picks the least-utilised port *at that instant*. The decision is per-packet, not per-flow.
2. **Unordered delivery within a connection, resequenced by the HCA.** Because packets of the same RC QP may take different paths with different latencies, they arrive out of order. The IB HCA (ConnectX NIC) reorders them into sequence-number order before delivering them to verbs. The RC ordering guarantee is preserved at the consumer; the fabric is free to spray.

This is the canonical reference design for AI fabric routing. IB AR as shipped works on the Zahavi D-Mod-K routing family and uses real-time port congestion state updated by the SM (OpenSM) plus switch-local link utilisation.

### Configuration

Turn AR on in OpenSM:

```
# /etc/opensm/opensm.conf
routing_engine ar_updn, ar_ftree
adaptive_routing_enable 2
ar_mode 1
ar_subgroups_mode 1
```

- `routing_engine ar_ftree` — the AR-enabled fat-tree algorithm.
- `adaptive_routing_enable 2` — enable with "full" mode (per-packet decisions).
- `ar_mode 1` — route-switch mode that supports AR LFTs (Linear Forwarding Tables).

On NVIDIA UFM, the equivalent is enabling AR in the UFM Fabric Validation / Routing policy pane; UFM auto-configures the switches and NICs.

### Verifying it is on

```bash
# Dump the routing engine from the SM
opensm --dump_files -D 0x7f -f /tmp
grep "adaptive" /tmp/opensm-*.dump

# Per-switch verification
ibswinfo -d mlx5_0  # check 'AR mode' is 'enabled'
sm_pm --node <switch_lid> --port <port> --counter ar_decisions_taken  # counter increments
```

The counter to watch: `PortRcvAdaptiveRoutingNotification` and switch-local `ar_decisions_taken` on recent silicon. Zero on a congested fabric means AR is not actually active.

### What NIC-side reorder costs

The ConnectX HCA has a dedicated reorder buffer per RC QP. Packets that arrive out of order are held in the buffer until the missing predecessor arrives, then delivered in order. The costs:

- **Reorder buffer memory.** Per QP, per NIC. Large deployments (thousands of QPs) exert memory pressure. Modern ConnectX (CX-7, CX-8) sizes this to tens of KB per QP; usually not a limit but worth measuring on massive-scale designs.
- **Reorder latency.** If a packet is delayed significantly (e.g., took the longest path while others took the shortest), the whole QP waits. This adds latency to the tail of any transfer where AR picked a slow path for one packet. Empirically small on an AR-controlled fat-tree (microseconds), but non-zero.
- **Reorder complexity in the firmware.** The state machine is non-trivial. This is why RoCE historically did *not* ship AR until ConnectX-6 Dx / -7 era: the reorder logic is what CX-6+ added.

In production the costs are **worth it** on any AllReduce-heavy workload. Measured busbw gains are consistently in the 20–40% range for a fat-tree moving from ECMP to AR at scale.

## Spectrum-X adaptive routing

### What it is

NVIDIA's Spectrum-X platform is the Ethernet equivalent of the IB AR story. Spectrum-4 switches (SN5600 and successors) do per-packet adaptive routing on RoCEv2 traffic, and the ConnectX-7 / -8 NIC does NIC-side reorder for RoCE QPs. The combination makes a Spectrum-X RoCE fabric behave like an IB fabric with respect to flow placement.

### The three pieces

1. **Switch-side per-packet AR.** The Spectrum-4 ASIC picks the least-congested egress port for a packet with multiple equal-cost next hops, per packet, in hardware.
2. **NIC-side reorder for RoCE RC.** Spectrum-X-compatible ConnectX NICs restore in-order delivery on the receive side using a per-QP reorder buffer.
3. **In-fabric CC** (orthogonal but packaged — `mod-104` Chapter 4). The switch runs a hardware CC loop that is tighter than classical DCQCN; this works especially well in combination with AR because AR has spread the load evenly before CC has to intervene.

These three features are what makes Spectrum-X a product rather than "Spectrum with some firmware changes."

### Configuration

On Cumulus / NVOS (NVIDIA's AI-optimised Cumulus variant):

```
nv set qos adaptive-routing enable
nv set interface swp1-32 qos adaptive-routing mode full
```

On SONiC (via the Spectrum-X SAI extensions):

```bash
sudo config qos adaptive-routing enable
# Platform-specific: check with `sudo show qos adaptive-routing`
```

On ConnectX for RoCE:

```bash
# Enable out-of-order handling on RC QPs
mlxconfig -d /dev/mst/mt4125_pciconf0 set RECOVERABLE_ERROR_ONLY_RECOVERY=1
mlxconfig -d /dev/mst/mt4125_pciconf0 set OUT_OF_ORDER_HANDLING=1
```

(Exact names vary by firmware generation — consult the current *NVIDIA Networking RoCE Configuration* guide.)

### What verification looks like

- `pfc_tx` should **go down** when AR is enabled versus ECMP under the same `all_reduce_perf` load. A fabric that previously had hot spots now spreads load so WRED marks happen everywhere evenly and PFC rarely fires.
- `wred_marked` should distribute more uniformly across spine ports.
- Busbw should increase. NVIDIA publishes benchmarks of Spectrum-X versus a generic RoCE fabric; expect the same workload to show 1.3–1.8× busbw gains in realistic multi-tenant AllReduce scenarios.

### The compatibility constraint

**You need both halves of the pair.** AR at the switch is useless if the NICs cannot reorder; the RC go-back-N state machine will NAK every out-of-order packet and the fabric collapses. AR at the switch with legacy NICs means you must *disable* AR for RoCE QPs and keep ECMP for them specifically. Spectrum-X depends on the ConnectX generation shipping with reorder support (CX-7 and later with DOCA firmware ≥ 23.x; verify the specific version matrix on the NVIDIA site).

A deployment that mixes AR-capable and legacy NICs on the same switch cluster must either (a) run AR off everywhere (losing the gain), or (b) partition the fabric so AR-capable hosts share one set of leaves and legacy hosts another. Mixed fabrics with per-port AR policy are possible but operationally expensive.

## UEC packet spraying and out-of-order delivery

### The clean slate

The Ultra Ethernet Consortium (UEC) v1.0 specification (June 2025) is a clean-slate rewrite of RDMA transport on Ethernet. Among its design principles, two matter for this chapter:

1. **Packet spraying is the default, not an option.** Every switch is free to ECMP-hash per packet. The sender does not commit to a path; the fabric chooses.
2. **The transport is *packet-ordered flexible***. It supports multiple ordering modes — strictly ordered, out-of-order with endpoint reassembly, and fully unordered (datagram semantics). The application chooses per-connection. For AI collective traffic, out-of-order + endpoint reassembly is the common choice.

The transport is designed from the ground up for spraying; there is no "enable" switch because there is no legacy ECMP mode.

### How spraying differs from AR

| Dimension | IB AR / Spectrum-X AR | UEC packet spraying |
|---|---|---|
| **Decision site** | Switch chooses based on egress link utilisation | Switch chooses by hash (per-packet rather than per-flow) |
| **Feedback loop** | AR uses real-time congestion state | Spraying is open-loop — no state |
| **Transport prerequisite** | Reliable-connected with reorder buffer (ConnectX ≥ CX-6 Dx) | UEC-compliant transport; selective-retx NIC (IRN-style) |
| **Ordering guarantee** | Preserved by NIC reorder | Preserved by endpoint reassembly or not at all, per connection |
| **Switch intelligence** | Needs real-time congestion state and arbitration | Needs only per-packet ECMP hashing (simpler) |
| **NIC intelligence** | Needs reorder buffer per QP | Needs full selective-retx (IRN-shaped), per-packet ACK tracking |
| **When it wins** | Already-deployed fabrics on IB or Spectrum-X | Clean-slate fabrics on UEC-compliant silicon |

The headline difference: **UEC spraying pushes complexity to the NIC and simplifies the switch.** AR pushes complexity to the switch (real-time congestion state) and asks the NIC for a lighter capability (reorder, not selective retx). Both end up with roughly the same busbw gain for AllReduce; the architectural trade-off is where the complexity lives.

### Why spraying in particular — not just "better AR"

Spraying is a strictly stronger load-balancer than AR in two ways:

1. **Instantaneous distribution.** AR's decision is reactive — it balances based on congestion that has already formed. Spraying pre-emptively distributes packets to every path, so congestion never forms in the first place.
2. **No per-switch intelligence required.** AR needs every switch on the path to implement it. Spraying needs only standard per-packet ECMP — which every switch already does per-flow and need only extend to per-packet.

The reason spraying wasn't the default already: **NICs couldn't tolerate out-of-order delivery efficiently.** Legacy RoCE RC's go-back-N retransmission was fatal — one dropped packet NAK'd and rolled back everything after it, which under spraying is *every packet in flight*. IRN's selective retx (Chapter 1) was the research prerequisite; UEC transport ships it.

### What NIC-side reorder costs look like for spraying

The cost has shifted from "per-QP reorder buffer" (AR, small) to "per-QP packet SACK tracking plus selective retransmission state" (spraying, larger). Specifically:

- **Per-packet ACK tracking.** The receiver tracks, for each packet in flight, whether it has been received. A bitmap per QP. Memory and bookkeeping cost scales with the in-flight window (BDP for the path).
- **Selective retransmission.** On loss (or on a reorder-timeout), retransmit only the lost packet, not everything after. Requires per-packet retransmit logic in the NIC.
- **Endpoint reassembly buffer.** If the application wants ordered delivery despite spraying, the NIC reassembles into order before delivering. Memory scales with worst-case reorder window.

These are all NIC firmware + hardware capabilities. Not all current RoCE NICs have them; UEC-compliant NICs (Broadcom Thor2+, NVIDIA ConnectX / BlueField UEC firmware, Intel/Astera labs silicon) ship them.

### UEC flexible ordering

A subtlety that matters for AI: UEC's ordering is **per-connection, selected by the application**. The three modes:

| Mode | Semantics | AI use case |
|---|---|---|
| **In-order** | Strict ordering, like RoCE RC | Legacy RDMA apps unchanged |
| **Reliable, out-of-order delivery** | Reliable but delivered in arrival order (not sent order) | NCCL-style collectives that will reassemble themselves |
| **Unreliable datagram** | Datagram, no reliability | GPU-direct message passing with application-level checks |

For an AllReduce ring, the common choice is **out-of-order reliable** — the collective doesn't care about packet order within a message because the fragments are reassembled by the NCCL buffer manager, and losing the ordering constraint lets spraying be maximally effective.

The engineering implication: choose the UEC ordering mode per workload. AI collective-heavy pods pick out-of-order; storage-heavy pods pick in-order. Mixed pods need an application taxonomy before the fabric can commit.

## The NIC-side reorder cost — the central question

The chapter's title promised a reasoning framework for when the reorder cost is worth paying. Here is the framework.

**Cost of reorder (both AR and spraying):**

- **Memory.** Per-QP buffer or bitmap. Scales with the BDP per path and the fan-out.
- **Latency on the tail.** If AR/spraying picks a slow path for one packet, the QP's ordered delivery waits. Measured impact is usually < 10 μs at AI scales.
- **Firmware complexity.** Must be shipped on the NIC. Not all NICs do it correctly.

**Benefit of reorder (both AR and spraying):**

- **Busbw.** 20–40% uplift under AllReduce vs. ECMP on a congested fabric.
- **Fairness under incast.** Load is spread, not concentrated on the losing hash bucket.
- **Better buffer utilisation.** Buffers fill evenly; the lossless pool is not exhausted in one hot spot.

**The decision rule:**

- **If your workload is AllReduce-heavy** (training, LLM), and you have NICs that can reorder, enable AR/spraying. The busbw gain is worth the firmware complexity.
- **If your workload is latency-sensitive inference**, measure the tail latency effect first. On very short RTTs the reorder cost is proportionally larger. Usually still worth it on recent silicon, but measure.
- **If your fabric has mixed NIC generations**, the reorder cost may force a partition. A pod with CX-7 hosts and CX-4 hosts should run AR for the CX-7 segment and ECMP for the CX-4 segment, or keep ECMP everywhere until the CX-4 hosts can be retired.
- **If you have legacy RoCE apps that depend on in-order byte semantics** (storage replication, some database workloads), run them with in-order ordering mode (on UEC) or on a separate ECMP VLAN (on AR). Don't force them to pay the reorder cost.

## The design-review checklist for AR / spraying

1. **What routing mode is the fabric in?** (ECMP per-flow, AR adaptive, UEC spraying). Document explicitly.
2. **What is the reorder-tolerance of every NIC generation on this fabric?** List them with firmware versions.
3. **What NCCL / collective library version is in use?** Older NCCL depends on strict in-order; newer versions tolerate out-of-order reassembly through the NCCL buffer. `mod-105` Chapter 7 has the version matrix.
4. **What is the per-QP reorder buffer sized at?** Verify with `mlxlink` / `nvidia-smi nvlink` style commands.
5. **What is the per-rail link utilisation distribution under NCCL `all_reduce_perf` at target scale?** This is the direct AR-worked-or-not test. A flat distribution means AR/spraying is spreading load; a lumpy distribution means it is not.
6. **What happens on a link failure?** AR requires fast rerouting; spraying requires the fabric to converge on a new set of paths. Both are supported but the convergence time differs. Chapter 6 of this module and `mod-109` cover the observability.
7. **What is the policy for RoCE flows on a mixed-NIC fabric?** Documented per-tenant, per-pod.
8. **Which counters tell you AR / spraying is working?** `ar_decisions_taken`, `pfc_tx` distribution across ports, `wred_marked` distribution, per-QP reorder-buffer occupancy.

## The anti-patterns

1. **Enable AR without verifying NIC reorder support.** The RC QP will NAK out-of-order packets, go-back-N will fire, the fabric effectively drops to ECMP — but with more PFC pressure. **Verify both halves before enabling.**
2. **Enable AR and leave NCCL's PXN disabled.** PXN (NCCL's inter-node rail-aware routing) interacts with AR; if NCCL thinks one flow goes on rail 3 and AR reroutes to rail 4's spine, the collective still works but you lose some of the rail locality. Verify via `NCCL_DEBUG=INFO` that AR + PXN coexist cleanly.
3. **No link-utilisation dashboard.** The point of AR is to flatten the per-spine link utilisation distribution. If you can't see the distribution, you can't tell whether it's flat.
4. **Assume spraying is "AR but better."** Spraying requires UEC-compliant NICs *and* UEC transport *and* UEC-ready apps. It is a bigger lift than enabling AR on existing RoCE.
5. **Compare AR on a workload that isn't AllReduce-heavy.** AR's gain is largest under AllReduce. On a workload dominated by point-to-point MPI_Send or on an inference workload with many short flows, AR's gain is small. Match the benchmark to the production workload.

## What belongs here vs. elsewhere

- **This chapter:** the routing-level mechanisms — AR per-packet decisions, Spectrum-X Ethernet AR, UEC spraying — and when each is worth it.
- **Chapter 2:** DCQCN tuning (orthogonal; you tune DCQCN on top of whatever routing).
- **Chapter 4:** QoS traffic-class mapping (orthogonal; each TC is routed independently).
- **`mod-103` Chapter 3:** OpenSM / UFM routing-engine details (deeper IB coverage).
- **`mod-104` Chapter 4:** Spectrum-X as a platform (where the AR is one feature among several).
- **`mod-105` Chapter 7:** NCCL's view of routing (PXN, topology discovery, `NCCL_TOPO_FILE`).
- **`mod-109`:** per-link utilisation dashboards, AR decision counters, `ar_decisions_taken`.

## Summary

- **ECMP under-utilises AI fabrics** because AllReduce's few-long-flows profile is pathological for a hash-based scheduler. The per-link flow count has high variance and the slowest-loaded link bottlenecks busbw.
- **Flowlet switching** is the half-measure that helps mixed workloads but does not help continuous elephant-flow AllReduce.
- **InfiniBand adaptive routing (AR)** does per-packet decisions at the switch based on real-time link utilisation. The NIC reorders out-of-order packets before delivery. Shipping since Switch-IB (2015); the production default on Quantum fabrics.
- **Spectrum-X adaptive routing** is the Ethernet-side equivalent. Switch-side per-packet AR + ConnectX-side reorder for RoCE RC + in-fabric CC. The three features together make Spectrum-X a product.
- **UEC v1.0 packet spraying** is the clean-slate rewrite: per-packet ECMP at the switch, selective-retx and endpoint-reassembly at the NIC. Requires UEC-compliant NICs and transport; shipping from June 2025.
- **The decision rule:** AllReduce-heavy workload + reorder-capable NICs → enable AR / spraying. Mixed NIC generations → partition or defer. Latency-sensitive inference → measure first.
- **Verify both halves** of AR-plus-reorder before enabling. One without the other collapses the fabric.
- **The busbw gain is 20–40%** under AllReduce on a well-designed pod; the cost is NIC-side reorder memory and a small tail-latency effect.
- **The counters that matter:** `ar_decisions_taken`, per-spine `pfc_tx` and `wred_marked` distribution, per-QP reorder-buffer occupancy.
