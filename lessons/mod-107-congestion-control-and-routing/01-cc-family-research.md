# The Congestion-Control Family as Research

`mod-104` Chapter 2 introduced DCQCN at the depth you need to turn it on. This module is where the depth lives. The field of data-centre RDMA and lossless-Ethernet congestion control is a *family of research papers*, each of which chose a different trade-off, and each of which ships in some production AI fabric today. An AI network engineer who cannot read those papers as research — and cannot articulate which one a vendor is actually running — will tune by vibes. The purpose of this chapter is to make the family legible.

You do not have to re-prove the results. You do have to be able to walk into a design review and answer:

- "Why is DCQCN still the default on Spectrum / ConnectX in 2026?"
- "What would HPCC give us that DCQCN doesn't, and what does it demand from the switch?"
- "Why is Timely / Swift the Google-side story, and why did they pick delay signals over ECN?"
- "Why is the Ultra Ethernet Consortium (UEC) pushing receiver-driven credit (EQDS-shaped) instead of yet another ECN tune?"
- "What does IRN change about the transport, and why does it matter for packet spraying?"

By the end of this chapter you can read the seven canonical papers, locate where in the stack each one intervenes, and defend the choice the fabric you work on has made.

Primary references for this chapter:

- Zhu, Eran, Firestone, Guo, Lipshteyn, Liron, Padhye, Raindel, Yahia, Zhang, *"Congestion Control for Large-Scale RDMA Deployments,"* SIGCOMM 2015 — DCQCN. [doi.org/10.1145/2785956.2787484](https://doi.org/10.1145/2785956.2787484).
- Li, Miao, Liu, Zhang, Liu, Yu, Hu, Chen, Wu, Wang, Gao, Lu, Chu, *"HPCC: High Precision Congestion Control,"* SIGCOMM 2019. [doi.org/10.1145/3341302.3342085](https://doi.org/10.1145/3341302.3342085).
- Mittal, Lam, Dukkipati, Blem, Wassel, Ghobadi, Vahdat, Wang, Wetherall, Zats, *"TIMELY: RTT-Based Congestion Control for the Datacenter,"* SIGCOMM 2015. [doi.org/10.1145/2785956.2787510](https://doi.org/10.1145/2785956.2787510).
- Kumar, Dukkipati, Lewis, Cui, Wang, Li, Valancius, Lam, Liu, Blem, Ramachandra, Chavarria-Miranda, Wetherall, Vahdat, *"Swift: Delay is Simple and Effective for Congestion Control in the Datacenter,"* SIGCOMM 2020. [doi.org/10.1145/3387514.3406591](https://doi.org/10.1145/3387514.3406591).
- Olteanu, Agache, Voinescu, Raiciu, *"An edge-queued datagram service for all datacenter traffic,"* NSDI 2022 — EQDS. [usenix.org/conference/nsdi22/presentation/olteanu](https://www.usenix.org/conference/nsdi22/presentation/olteanu).
- Mittal, Shpiner, Panda, Zahavi, Krishnamurthy, Ratnasamy, Shenker, *"Revisiting Network Support for RDMA,"* SIGCOMM 2018 — IRN. [doi.org/10.1145/3230543.3230557](https://doi.org/10.1145/3230543.3230557).
- Bensley, Thaler, Balasubramanian, Eggert, Judd, *"Data Center TCP (DCTCP): TCP Congestion Control for Data Centers,"* RFC 8257 (October 2017). [rfc-editor.org/rfc/rfc8257](https://www.rfc-editor.org/rfc/rfc8257). The algorithm itself is from Alizadeh et al., SIGCOMM 2010 [doi.org/10.1145/1851182.1851192](https://doi.org/10.1145/1851182.1851192).

Secondary / supporting:

- Alizadeh, Edsall, Dharmapurikar, Vaidyanathan, Chu, Fingerhut, Lam, Matus, Pan, Yadav, Varghese, *"CONGA: Distributed Congestion-Aware Load Balancing for Datacenters,"* SIGCOMM 2014 [doi.org/10.1145/2619239.2626316](https://doi.org/10.1145/2619239.2626316) — the ancestor of adaptive routing (Chapter 3).
- Gao, Addanki, Alizadeh, Arslan, Chen, Chen, Greenberg, Jain, Jang, Katz-Bassett, Khan, Kim, Kumar, Kratzer, Lamb, Levine, Liu, Lu, Mandal, Marinoski, Martins, Masurkar, Mohanty, Ong, Pang, Patel, Phanishayee, Porter, Prabhu, Ranganathan, Rao, Satterfield, Shah, Shen, Skala, Sharma, Singh, Sohi, Specht, Suresh, Tariq, Vahdat, Vipulanand, Wilson, Woo, Yeganeh, Zhang, Zhou, *"Falcon: Reliable, Low Latency Hardware Network Transport,"* USENIX ATC 2024 — Google's post-Aquila hardware transport story (also referenced in Chapter 5).
- Addanki, Michel, Hoefler, *"PowerTCP: Pushing the Performance Limits of Datacenter Networks,"* NSDI 2022 — INT-based variant family that HPCC is part of.

## The stack: where each algorithm intervenes

Before the per-paper walk, fix a diagram so the trade-offs are legible:

```
                  Sender                    Switch                   Receiver
   +-------------------+       +----------------------------+       +-------------------+
   |   QP / socket     |       |    ingress buffer /        |       |   QP / socket     |
   |   rate limiter    |       |    egress queue depth      |       |   ACK / credit    |
   |                   |       |                            |       |                   |
   |   IRN:            |       |   Switch tooling:          |       |   DCQCN: send     |
   |   selective ACKs, |       |   - ECN mark (CE on IP)    |       |     CNP on CE     |
   |   per-packet retx |       |   - PFC pause (link-local) |       |                   |
   |                   |       |   - INT embed telemetry    |       |   EQDS: issue     |
   |   DCQCN, HPCC,    |       |   - buffer admission       |       |     credit per    |
   |   Timely, Swift:  |       |                            |       |     datagram      |
   |   update rate     |       |   PFC: 802.1Qbb            |       |                   |
   |   from feedback   |       |   WRED: RFC 7567 AQM       |       |   Swift / Timely: |
   |                   |       |   INT: P4 / fixed-fn       |       |     stamp echo-ts |
   +-------------------+       +----------------------------+       +-------------------+
          ^                               |      |                            |
          |                               |      v                            |
          +------ feedback signals -------+      +-- PFC XOFF ------->--------+
                 (CNP, ECE, INT, RTT echo)       (link-layer, hop-local)
```

Every CC paper is a choice of **what signal to extract from the network** and **where to use it to compute a new rate**. The seven canonical choices line up like this:

| Algorithm | Signal source | Where extracted | Response locus | Transport |
|---|---|---|---|---|
| **DCTCP** (RFC 8257) | ECN CE (RFC 3168) | Switch egress queue (RED / WRED) | Sender: TCP window | TCP |
| **DCQCN** (Zhu 2015) | ECN CE → receiver → CNP | Switch egress queue + NIC | Sender NIC: rate limiter | RoCEv2 (RC) |
| **TIMELY** (Mittal 2015) | RTT gradient | NIC hardware timestamps | Sender NIC: rate | RDMA / Pony-Express |
| **Swift** (Kumar 2020) | RTT target (fabric + endpoint) | NIC hardware timestamps | Sender: cwnd | Pony-Express (Snap) |
| **HPCC** (Li 2019) | In-band Network Telemetry (INT) | Switch per-hop utilisation + qlen | Sender NIC: windowed rate | RoCE on P4 switches |
| **IRN** (Mittal 2018) | Receiver selective ACK (SACK-like) | Receiver NIC | Sender NIC: per-packet retx + BDP window | "RDMA without PFC" |
| **EQDS** (Olteanu 2022) | Receiver per-packet credit | Receiver (NIC/switch edge) | Sender NIC: pull / credit | Datagram transport |

Read the table twice. The axis that matters most is **what signal** — because that choice determines what the switch and NIC vendors have to implement. ECN is a one-bit signal on an existing standard; INT is a 20+-byte telemetry header that every switch on the path must support; RTT needs hardware timestamping at both ends; credit requires a receiver that participates in scheduling.

The second axis — **response locus** — is where the control law lives. DCQCN's rate controller is in ConnectX firmware. Swift's lives in Google's user-space Pony-Express transport. IRN moves retransmission into the NIC. EQDS moves scheduling to the receiver. These are architecture decisions, not tuning knobs.

## DCTCP — the ancestor, the RFC

**What it is.** TCP congestion control that uses ECN not as a binary "slow down a lot" signal but as a *multi-level* signal by measuring the *fraction* of ECN-marked ACKs over a window. It was the first production data-centre CC algorithm to run routinely on commodity hardware, and it is the direct ancestor of DCQCN.

**Standard.** RFC 8257 (October 2017, informational). The original algorithm is Alizadeh et al., *"Data Center TCP (DCTCP),"* SIGCOMM 2010 — a Microsoft + Stanford paper that became the standard. Alizadeh's thesis extends this.

**The core idea.** Switches mark packets with ECN CE based on queue depth crossing a single threshold `K` (no probability curve — binary). Receivers echo the marks back to senders. The sender computes `α`, an exponentially weighted estimate of the fraction of marked packets. On each window, the sender reduces its congestion window by `α/2` rather than TCP Reno's blunt halving:

```
cwnd ← cwnd × (1 − α/2)
```

If `α` is small (few marks), the sender barely slows down. If `α = 1` (all marked), it halves. The algorithm converges to a stable queue just above `K` — low enough to keep latency tight, high enough to keep throughput high.

**Why it mattered.** DCTCP showed that one tiny change to TCP — plus a single ECN threshold on the switch — collapses incast-induced queueing on commodity data-centre fabrics. It is deployed at Microsoft, Facebook, and inside the Linux kernel (`tcp_dctcp`).

**What it *doesn't* do.** DCTCP is TCP. It is not RDMA, not lossless, and it tolerates the occasional loss just fine. **It is not what runs on your AI RoCE fabric.** But every subsequent paper in this list reads as "DCTCP, but for RDMA, with loss intolerance, and at NIC-firmware timescales."

**One-sentence takeaway.** ECN-driven multiplicative decrease with proportional marking is the ancestor; everything else inherits the signal and changes the response.

## DCQCN — the one you actually run

**What it is.** The paper that shipped. Microsoft's RoCE-at-scale paper from SIGCOMM 2015. The algorithm that turned "lossless Ethernet for RDMA" from a research toy into a Spectrum / ConnectX product. The implementation of RFC 3168 ECN plus a NIC-firmware rate controller that is Microsoft Azure's fabric today and is the default on every Spectrum-based AI fabric.

**Where in the stack.**

- **Switch side.** Egress queue depth → WRED → mark ECN CE in the IP header (RFC 3168). The switch does nothing else; it is unaware of flows, RDMA, or rates.
- **Receiver NIC.** On receiving a packet with CE marked, emit a **Congestion Notification Packet (CNP)** — a special 64-byte RoCE packet on a dedicated priority (traditionally PCP 7 / DSCP 48). CNPs are rate-limited per QP (typically one every 4 μs).
- **Sender NIC.** On receiving a CNP, multiplicatively reduce the per-QP rate. In the absence of CNPs, additively (and then hyper-additively) increase. This is the DCQCN rate controller — the parameter set we tune in Chapter 2.

**The core algorithm — the parameters you tune.** The ConnectX firmware exposes (via `/sys/class/net/<iface>/ecn/roce_rp/` and `/sys/class/net/<iface>/ecn/roce_np/`) the DCQCN parameters whose research-paper names are:

| Paper / firmware name | Role | Typical default |
|---|---|---|
| `Rc` — current rate | The per-QP transmit rate at the rate limiter | up to NIC line rate |
| `Rt` — target rate | Rate before the last reduction | — |
| `g` — EWMA weight | How fast the rate-reduce factor adapts | 1/16 or 1/256 |
| `α` — current reduce factor | Analogous to DCTCP's α | updated per CNP |
| `Rai` — additive increase rate | How much Rc grows per RAI timer, no CNP | 5 Mb/s typical |
| `Rhai` — hyper-additive rate | Second-stage increase after sustained no-CNP | 50 Mb/s typical |
| `T` — recovery timer | How long between rate-recovery events | 55 μs |
| `F` — recovery byte threshold | How many bytes between recovery events | 150 KB |
| `Kmin / Kmax / Pmax` | WRED knobs on the switch | Chapter 2 |
| `CNP_rate_limit` | Max CNPs/QP/sec | 1 every 4 μs |

Chapter 2 is the tuning cookbook. For now, the research-level claim is: **DCQCN inherits DCTCP's rate-reduce idea, but moves the control to the NIC (so it operates at microsecond timescales) and separates the signal path (ECN at the switch → CNP as a dedicated packet from the receiver) because RoCE's reliable-connected transport does not have a regular ACK stream to piggyback on.**

**What it's good at.**

- Works on **any ECN-capable Ethernet switch** — no custom silicon required. This is why it won.
- Converges in a handful of RTTs for well-conditioned traffic.
- The switch is dumb; the NIC is smart. Easy to upgrade.

**What it's bad at.**

- **Unfair under incast.** Multiple sources all seeing the same WRED threshold at the same time all react at roughly the same rate — fairness is probabilistic, not enforced.
- **Slow to the exact right rate.** The rate controller is an open-loop with multiplicative decrease + additive increase; it oscillates around the true bottleneck rate rather than tracking it precisely.
- **Depends on PFC as a safety net.** DCQCN alone is too slow to prevent buffer overflow in a sharp incast. PFC must be enabled underneath, which exposes the fabric to PFC storms and deadlock (see `mod-104` Chapter 2 and Chapter 2 of this module).
- **Sensitive to switch WRED thresholds.** The fabric engineer has to tune `Kmin`, `Kmax`, `Pmax` per link speed and buffer pool. Getting it wrong gives you either chronic PFC (thresholds too high) or chronic under-utilisation (too low).

**One-sentence takeaway.** DCQCN is the ECN-plus-rate-limiter answer that runs on commodity switches, which is why every commercial AI RoCE fabric runs it; the price is a two-layer tuning problem (switch-side ECN + NIC-side rate parameters) and dependence on PFC as a safety net.

## TIMELY — the RTT-based argument

**What it is.** Google's SIGCOMM 2015 paper (same session as DCQCN at that same conference) arguing that **RTT itself is the right congestion signal** in a data centre, provided you have NIC-side hardware timestamping. No ECN, no CNP, no switch-side marking.

**Where in the stack.**

- **NIC.** Measures RTT per packet using hardware timestamps on both send and ACK.
- **Sender.** Computes an exponentially smoothed RTT gradient `d(RTT)/dt`. If positive (queue is building), decrease rate. If negative and RTT is near the minimum, increase rate. The response is a weighted combination of the gradient and the distance from a target RTT.
- **Switch.** Does nothing specific. No ECN required, no PFC required.

**The core argument.** Delay is a continuous signal, not a binary one. A loss is binary; an ECN mark is binary. RTT measurements give you a **gradient** — you can tell *how fast* the queue is growing, which lets the sender react earlier and more smoothly. Timely argued (and demonstrated on Google's internal fabric) that this gives tighter queue control than DCTCP, with no switch-side configuration.

**What it's good at.**

- **No switch cooperation needed.** Any Ethernet switch works; no WRED, no ECN.
- Tight queue control; low tail latency.
- The gradient response is fundamentally continuous — fewer oscillations than DCQCN's MD-AI.

**What it's bad at.**

- **Requires accurate NIC timestamps.** Not available on every NIC. ConnectX-6+ and Broadcom NetXtreme-E can; many commodity NICs cannot at the precision Timely needs.
- **Vulnerable to RTT noise** from unrelated flows sharing a buffer somewhere on the path — the gradient confuses "our queue is building" with "someone else's queue is building."
- **Does not stop loss.** Timely is a rate controller; it does not implement the lossless property. For RDMA you still need PFC underneath, which erases much of the "no switch cooperation" advantage.

**One-sentence takeaway.** RTT-signal CC is elegant and works great if you own the NIC firmware and have nanosecond timestamps; it is the Google-side ancestor of Swift, and *not* the Microsoft/Spectrum story.

## Swift — the one Google actually runs

**What it is.** The follow-up to Timely, published SIGCOMM 2020. Google's production CC on the Pony-Express transport (which lives in the Snap user-space networking stack; see Marty et al., SOSP 2019). **The paper is explicit: Swift is the *simplification* of Timely that turned out to work better at scale.**

**Where in the stack.** Same idea as Timely — RTT-driven, NIC hardware timestamps — but two architectural choices change:

1. **Target RTT, not RTT gradient.** The control law targets a specific RTT value (set per flow class). Below target, additively increase; above target, multiplicatively decrease with a factor proportional to how far above.
2. **Two-component target.** Swift decomposes "target RTT" into a **fabric delay target** (the part the network imposes) and an **endpoint delay target** (the part the receiver imposes). A congestion response at the fabric target reduces the flow's rate; a response at the endpoint target throttles the sender to protect the receiver NIC. This is the first paper to treat *receiver backpressure* as a first-class signal in the rate-control law.

**Why it beat Timely.** Timely's gradient response is noisy — small RTT fluctuations drive oscillations. Target-based response is simpler, more stable, and easier to parameterise per workload. Swift reports better throughput and tighter tail latencies than Timely on the same hardware.

**What it's good at.**

- Low tail latency; stable rates.
- Separates fabric and endpoint congestion cleanly.
- No switch-side configuration needed.

**What it's bad at.**

- **Still requires NIC timestamps.** Snap / Pony-Express owns the NIC; most commercial fabrics do not. You don't buy Swift — Google runs Swift.
- **Not what runs on your fabric.** Unless you are inside Google.

**One-sentence takeaway.** Swift is the "if you own the whole stack, delay is enough" answer; it is public-domain evidence that an ECN-free CC is viable, but the hardware and software preconditions mean most of us cannot run it.

## HPCC — the "do it right with INT" answer

**What it is.** *High Precision Congestion Control* (Alibaba + MSRA, SIGCOMM 2019). Takes the view that **ECN is a one-bit signal and that is the problem.** Replaces it with **In-band Network Telemetry (INT)** — each packet carries a telemetry header that every switch on the path updates with per-hop queue length, port utilisation, and timestamp. The sender gets precise, per-hop information and computes the right rate directly, in one RTT.

**Where in the stack.**

- **Switch.** Must support INT (in the P4 programmability sense, or in fixed-function silicon for newer generations). Each hop writes its queue length and transmit byte count into the packet's INT header.
- **Receiver.** Echoes the INT header back in the ACK.
- **Sender NIC.** Computes `U` — a per-hop utilisation metric — from the deltas, and picks the single tightest window-of-utilisation value across all hops. Sets the new rate based on `U` directly (no AIMD; the right rate is computable).

**The rate law.** HPCC's inner loop is:

```
W_i = W_0 × (η / U_i) + W_AI
W_target = min(W_i for i in [0..N-1])          # across all hops on path
```

Where `η` is a target utilisation (e.g., 0.95), `U_i` is the measured utilisation at hop `i`, and `W_AI` is a small additive-increase term. The output `W_target` is applied in one shot. There is no "slow convergence from AIMD" — the math closes in one RTT.

**What it's good at.**

- **One-RTT convergence**, provably. The benchmarks in the paper show order-of-magnitude reductions in tail latency vs. DCQCN under incast.
- **Per-hop awareness.** The sender knows *which* hop is congested and shares bandwidth exactly, fairly.
- No AIMD oscillation.

**What it's bad at.**

- **Requires INT in every switch on the path.** Partial deployments are useless — one legacy switch and the sender has no visibility into that hop. This is why HPCC has not displaced DCQCN in commercial fabrics: every switch upgrade is a hard sell.
- **INT header overhead.** ~20 bytes per packet per hop; on a 5-hop path at small MTUs this is non-trivial.
- **Requires P4-programmable or specific fixed-function silicon.** Older merchant silicon cannot do it.

**What to know for 2026.** HPCC-family ideas are showing up in next-generation silicon (Broadcom Tomahawk-5, Spectrum-4's hardware CC, Jericho-3 AI's fabric scheduling) — *in-fabric* CC in general is the direction, with INT as one mechanism and dedicated hardware CC blocks as another. Spectrum-X's in-fabric CC (`mod-104` Chapter 4) is in this family.

**One-sentence takeaway.** HPCC is the "if the switches cooperate properly, CC becomes a solved problem" argument — it is right, but 'the switches cooperate properly' is a 2024-onwards claim and requires a fleet upgrade to realise.

## IRN — RDMA without PFC

**What it is.** Mittal et al., SIGCOMM 2018. The paper's thesis is heretical: **PFC is the root of the trouble.** PFC storms, PFC deadlocks, and PFC head-of-line blocking are all consequences of trying to make the network lossless end-to-end. What if we accept occasional loss and fix the transport to handle it?

IRN = "Improved RoCE NIC." The paper proposes NIC-side changes to RoCEv2 RC that allow RDMA to **tolerate loss gracefully**, removing the need for PFC in the fabric (though not for AQM / ECN).

**Where in the stack.** All changes are at the NIC:

1. **Bitmap-based selective retransmission.** When a packet is lost, retransmit only the lost packet, not everything after it (RoCE RC today uses go-back-N). Requires NIC tracking of per-packet ACKs — SACK-like, hardware-accelerated.
2. **BDP-limited window.** Cap in-flight bytes per QP at the bandwidth-delay product, rather than open-loop pacing. Prevents overshoot that causes buffer overflow in the first place.
3. **Local recovery timer, not back-off.** Lose a packet, retransmit from NIC-side timeout. No slow-start-style collapse.

**What it's good at.**

- **Removes PFC's design constraint on the fabric.** Without PFC, the fabric cannot deadlock on L2 and cannot storm. Operationally this is a huge simplification.
- **Enables packet spraying** (Chapter 3) because the transport tolerates out-of-order and lost packets. This is the key enabler for UEC.
- Compatible with any ECN-based CC on top (DCQCN, HPCC — whatever) because it changes the *transport*, not the *rate control*.

**What it's bad at.**

- **Requires NIC firmware that implements SACK-like RoCE.** ConnectX-7 and later ship some of this (UEC transport support); earlier NICs cannot.
- **The RoCE RC state machine is not ratified** to support this; IBTA Annex A17 assumes go-back-N. IRN is effectively a NIC-vendor-specific extension until IBTA or UEC formalises it.
- **Ecosystem lag.** Switch and NIC vendors supporting IRN-style operation are a small set.

**One-sentence takeaway.** IRN is the "what if PFC was optional" paper, and it is the transport layer that UEC v1.0 inherits — it is the precondition that packet spraying needs to be viable.

## EQDS — receiver-driven credit

**What it is.** Olteanu et al., NSDI 2022. "Edge-Queued Datagram Service." Takes the opposite position of DCQCN: do not let the sender rate-control at all. Instead, the **receiver issues credit** per packet — the sender cannot transmit without a credit, so the receiver's buffer cannot overflow by construction. EQDS also explicitly argues for **packet spraying** at ECMP layer — because the receiver accepts out-of-order delivery via its credit-based scheduler, the fabric can spray freely and the sender never pre-commits to a path.

**Where in the stack.**

- **Receiver NIC** (or edge switch) issues credits — per datagram, per source — to senders.
- **Sender NIC** sends only up to the credit it holds. Transmissions are datagram-oriented, unordered.
- **Switch core.** Standard ECMP with packet-level spraying. No PFC, no ECN, no custom silicon.

**Why "edge-queued."** The paper's insight: today's fabrics have core-queued congestion (buffering happens at every hop). EQDS moves the queueing to the *edge* (the receiver NIC's ingress). Core buffers become trivially small. Core congestion vanishes; the only congestion is at the receiver, which is the only place it is tractable to manage.

**What it's good at.**

- **Receiver-driven = no buffer overflow by construction.** PFC becomes unnecessary.
- **Spraying-friendly.** Packet-level ECMP is the default, not a special case.
- **Fair under incast.** Credits are issued round-robin by the receiver; many-to-one convergence is enforced, not emergent.

**What it's bad at.**

- **Requires a credit-aware transport at both ends.** Not compatible with today's RoCE RC.
- **Datagram transport only.** No RC-style ordered delivery; apps must tolerate it.
- **Receiver pacing adds RTT of latency** on the first byte (the sender must wait for an initial credit grant before sending anything beyond the initial budget).

**What to know for 2026.** EQDS is the research blueprint for UEC's transport. UEC v1.0 (June 2025) does not implement EQDS verbatim, but the "receiver-driven, datagram-oriented, spraying-friendly" ideas are explicit influences. If you are reading UEC specs, read EQDS first — it is the shortest path to understanding why UEC is shaped the way it is.

**One-sentence takeaway.** EQDS is the "what if the receiver controlled everything" paper and it is the transport-architecture underpinning of the UEC's packet-spraying direction.

## Side-by-side: the trade-off map

The seven algorithms are easier to hold in your head as a two-dimensional map:

```
                high switch requirement
                        ^
                        |  HPCC (INT)
                        |
                        |                  EQDS (edge-queue, spraying-friendly)
                        |
                        |  Spectrum-X in-fabric CC
                        |
                        |
   DCQCN ---------------+-------------------- DCTCP (ECN only)
                        |
                        |  IRN (no PFC; CC agnostic on top)
                        |
                        |  Timely / Swift (NIC-RTT only)
                        v
                 low switch requirement
```

Read left-to-right: **low NIC sophistication → high NIC sophistication**.

Read bottom-to-top: **low switch sophistication → high switch sophistication**.

- **Bottom-left (DCTCP).** Ethernet + TCP. Works today on anything. Does not solve RDMA.
- **Bottom-middle (DCQCN).** ECN switch + smart NIC firmware. The commercial AI RoCE default.
- **Top-middle (HPCC, in-fabric CC).** Smart switch + smart NIC. The direction of Spectrum-X and friends.
- **Top-right (EQDS, UEC).** Receiver-driven credit, spraying fabric, datagram transport. The clean-slate rewrite.
- **Bottom-right (Timely, Swift).** Dumb switch, very smart NIC. Google-shaped.
- **Middle-right (IRN).** NIC-transport change, orthogonal to CC algorithm. The enabler for spraying.

If you remember one layout, it is this one. In a vendor review, point at where the proposed fabric sits and ask: "Do we own the NICs enough to live here? Do our switches have the silicon? What breaks when one of them doesn't?"

## Reading the algorithms as decisions

When you read these papers for Exercise 01, extract four pieces per paper and tabulate:

1. **What signal does it use?** (ECN / INT / RTT / credit / explicit ACK)
2. **Where is the signal extracted?** (switch queue, NIC timestamp, receiver scheduler)
3. **Where is the response applied?** (sender NIC rate limiter, cwnd, pacing, credit grant)
4. **What does the fabric have to do that it doesn't do today?** (nothing — ECN is universal; ECN + INT; NIC timestamps; receiver credit scheduler; selective retx NIC)

The fourth is the decisive column for build-vs-buy. **If the paper says "the switch must do X," and your fleet's switches don't do X, the paper is out of scope for the next three years.** DCQCN's dominance is explainable by the inverse: it demanded nothing the switches weren't already doing in 2015.

## The questions to ask about your fabric

In a design review, the useful questions are not "which CC is best" — none is, universally. They are:

1. **What signal does our fabric support natively today?**
   - All switches support ECN → DCQCN and DCTCP are viable.
   - All our switches support INT → HPCC is on the table.
   - All our NICs have hardware timestamps → Swift / Timely are on the table.
   - Our NICs support IRN-style selective retx → we can consider packet spraying and remove PFC.

2. **Where is PFC today, and do we want to keep it?**
   - PFC-on, DCQCN: today's common Spectrum / RoCE build.
   - PFC-off, IRN + ECN: UEC-flavoured, newer NICs required.
   - PFC-on, hybrid: most common transitional state for 2025–2027.

3. **Who owns the NIC firmware?**
   - NVIDIA Spectrum / ConnectX: DCQCN is the default; Spectrum-X adds in-fabric CC.
   - AWS SRD: a custom transport with its own CC (Chapter 5).
   - Google Pony-Express: Swift.
   - UEC-compliant NICs (Broadcom Thor2 and later, NVIDIA UEC, Intel/Astera): UEC transport with EQDS-shaped CC.

4. **What does a 10-year roadmap say?**
   - If you expect to stay on Spectrum / Quantum / ConnectX for the life of this pod: tune DCQCN, enable Spectrum-X where available.
   - If you expect to adopt UEC on the next generation: do not over-invest in DCQCN tuning; the transport will change.

## What belongs in later chapters

- **Chapter 2:** the actual DCQCN tuning cookbook — Kmin, Kmax, Pmax, Rai, Rhai, CNP rate limits, PFC headroom, buffer admission.
- **Chapter 3:** adaptive routing and packet spraying — the fabric-side mechanisms that EQDS / UEC demand.
- **Chapter 4:** QoS traffic-class mapping — the policy that makes multi-class CC cohabit.
- **Chapter 5:** the alternative-transport read of SRD, Aquila, and UET as a build-vs-buy decision.
- **Chapter 6:** the standards themselves (RFC 3168, RFC 7567, 802.1Qbb) in enough depth to know where each lives.

Each later chapter is an *engineering* chapter that assumes you understand the research choice that shaped it. This chapter's job was the map.

## Summary

- **Every CC algorithm is a choice of (signal source, signal location, response locus, switch requirement).** Memorise the seven-column table.
- **DCTCP** is the ancestor — ECN-driven proportional multiplicative decrease on TCP. RFC 8257.
- **DCQCN** is the one you run — ECN at the switch + CNP from receiver + rate controller in NIC firmware. The commercial default. Chapter 2 is the tuning cookbook.
- **Timely / Swift** are the delay-signal, NIC-timestamp alternatives. Google runs Swift in Pony-Express. Not generally procurable.
- **HPCC** is the INT-based "one-RTT convergence" argument. Right in principle; requires INT-capable switches on every hop. A direction of travel, not yet a commercial default.
- **IRN** is the transport-layer rewrite that makes RoCE tolerate loss, removing PFC's design constraint on the fabric. The enabler for packet spraying.
- **EQDS** is the receiver-driven credit transport. The research underpinning of UEC v1.0.
- **DCQCN is the default** on NVIDIA Spectrum / ConnectX AI fabrics in 2026 because the ECN-plus-rate-limiter combination demands nothing from the switches that wasn't already universal in 2015. Every alternative requires something new from one layer or the other, and commercial fleets upgrade slowly.
- **The question is not "which is best"; it is "which does my fleet support and what's on the roadmap."** The CC choice is an architecture decision, not a tuning knob.
