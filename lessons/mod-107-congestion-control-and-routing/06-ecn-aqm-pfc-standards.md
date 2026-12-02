# ECN, AQM, and PFC — Reading the Standards Correctly

Every previous chapter has invoked three standards by name: RFC 3168 (ECN), RFC 7567 (AQM), and IEEE 802.1Qbb (PFC). They are the plumbing. An AI network engineer who cannot cite them accurately — who confuses the ECN bit positions, misremembers which layer each lives on, or does not know what RFC 7567 actually *says* AQM is — is a risk in a design review and a liability during a debug.

This chapter reads the three standards as a triage reference. Not re-derivation; rather, "here is what each document actually prescribes, where in the stack it sits, and what the frequent misreadings are." If you only remember one thing from the chapter: **ECN is at L3 on IP, PFC is at L2 on Ethernet, AQM is an operational discipline at the egress queue — and the three are interlocking but independent.**

Primary references:

- IETF RFC 3168, *The Addition of Explicit Congestion Notification (ECN) to IP,* K. Ramakrishnan, S. Floyd, D. Black, September 2001. [rfc-editor.org/rfc/rfc3168](https://www.rfc-editor.org/rfc/rfc3168). The authoritative standard. Updated by RFC 4301, RFC 6040, RFC 8311.
- IETF RFC 7567, *IETF Recommendations Regarding Active Queue Management,* F. Baker, G. Fairhurst (Editors), July 2015. [rfc-editor.org/rfc/rfc7567](https://www.rfc-editor.org/rfc/rfc7567). Best-current-practice; obsoletes RFC 2309.
- IETF RFC 8311, *Relaxing Restrictions on Explicit Congestion Notification (ECN) Experimentation,* January 2018. [rfc-editor.org/rfc/rfc8311](https://www.rfc-editor.org/rfc/rfc8311). The L4S enabler.
- IETF RFC 6040, *Tunnelling of Explicit Congestion Notification,* November 2010. [rfc-editor.org/rfc/rfc6040](https://www.rfc-editor.org/rfc/rfc6040). Critical for EVPN-VXLAN fabrics.
- IEEE 802.1Qbb-2011, *IEEE Standard for Local and metropolitan area networks — Virtual Bridged Local Area Networks — Amendment: Priority-based Flow Control,* IEEE 2011. [standards.ieee.org/standard/802_1Qbb-2011](https://standards.ieee.org/standard/802_1Qbb-2011.html). Now folded into 802.1Q-2022.
- IEEE 802.1Q-2022 (the base bridging standard that absorbs 802.1Qbb, 802.1Qaz, and others) — [standards.ieee.org/standard/802_1Q-2022](https://standards.ieee.org/standard/802_1Q-2022.html).
- RFC 2474, *Definition of the Differentiated Services Field (DS Field) in the IPv4 and IPv6 Headers.* [rfc-editor.org/rfc/rfc2474](https://www.rfc-editor.org/rfc/rfc2474). The DSCP field ECN shares the byte with.

## The one-paragraph locator

Where each standard lives in the packet and the network:

```
   Ethernet frame:         [DA] [SA] [802.1Q tag] [EtherType] [L3 payload] [FCS]
                                     ^                        ^
                                    PCP (3 bits)             IPv4 / IPv6
                                    PFC uses this            header below

   IPv4 header DS byte:    [       DSCP (6 bits)       ][ ECN (2 bits) ]
                           RFC 2474                    RFC 3168

   At the switch queue:    AQM (RFC 7567) decides when to mark ECN or drop
                           PFC (802.1Qbb) decides when to pause the peer

   On the wire (L2):       PFC frame EtherType 0x8808 (its own frame type)
```

- **ECN is a 2-bit field inside the IP header's DS (Differentiated Services) byte.** It travels with every packet. It is *marked* by a switch; it is *acted on* by the endpoints.
- **AQM is a *discipline* applied to a switch's egress queue** — the rule for "what do we do with the packet now that this queue is `X` deep?" RED, WRED, PI², CoDel, and FQ-CoDel are all AQM algorithms. RFC 7567 is the IETF guidance on using them well.
- **PFC is a *link-layer* flow-control frame** on Ethernet. It is sent on the link from receiver to sender, saying "pause priority X for N quanta." It never crosses a hop.

Remembering those three sentences correctly is more than half of this chapter.

## RFC 3168 — ECN

### What the RFC does

RFC 3168 defines a two-bit field in the IP header (originally the TOS byte in IPv4, Traffic Class byte in IPv6), used by *routers* to signal congestion to *endpoints* without dropping the packet. It is the IP-layer realisation of the idea that drops are information but they are a *destructive* signal — a mark is non-destructive.

### The two bits

RFC 3168 Section 5 specifies the ECN field encoding:

| ECN codepoint | Binary | Meaning | Who sets it |
|---|---|---|---|
| **Not-ECT** | 00 | Not ECN-Capable Transport | Sender (non-ECN-capable flow) |
| **ECT(0)** | 10 | ECN-Capable, option 0 | Sender |
| **ECT(1)** | 01 | ECN-Capable, option 1 | Sender |
| **CE** | 11 | Congestion Experienced | Router (mid-fabric) |

The semantics:

- A sender that supports ECN marks every packet **ECT(0)** or **ECT(1)** — opting in to receive ECN marks. (The distinction between ECT(0) and ECT(1) was originally a nonce for a security feature; in practice most implementations use ECT(0) exclusively. RFC 8311 opens ECT(1) for L4S use.)
- A router seeing congestion and choosing to signal via mark (rather than drop) overwrites an ECT codepoint with **CE**. A router **must not** overwrite Not-ECT — a Not-ECT packet from a non-ECN-capable sender must be dropped on congestion, not marked.
- The receiver observes the CE mark and echoes it to the sender via a transport-layer mechanism (ECN Echo in TCP, CNP in RoCEv2, equivalent in other transports).

### The field layout — the easy misreading

The DS byte is 8 bits:

```
   +---+---+---+---+---+---+---+---+
   | DSCP (6 bits)             | ECN (2 bits) |
   +---+---+---+---+---+---+---+---+
                                 ↑
                                 bit 7 is the last bit (LSB)
```

- **DSCP** occupies bits 0–5 (the upper 6 bits).
- **ECN** occupies bits 6–7 (the lower 2 bits).

A common bug: setting the DS byte to decimal 26 and expecting DSCP = 26. **It does not.** Decimal 26 is 00011010 — that is DSCP 6 (bits 0–5 = 000110) with ECN = 10 (ECT(0)). To get DSCP 26 you set bits 0–5 to 011010 and the full DS byte (including whatever ECN bits you want) to 01101000 (decimal 104). `cma_roce_tos -t 104` is the right value; `cma_roce_tos -t 26` sets DSCP 6.

Every operational RoCE guide has had this bug at some point. Compute the DS byte value explicitly: `DSCP << 2 | ECN_bits`. For DSCP 26 and ECN = 10: `(26 << 2) | 2 = 106`. (The `mlnx_qos --dscp2prio` command takes the DSCP value directly, not the DS byte, so it avoids this trap.)

### The three rules every operator must know

1. **Routers mark; endpoints respond.** The switch's job is to flip CE, not to take any action beyond that. All rate control happens at the endpoints.
2. **Marking is only valid on ECT codepoints.** Marking a Not-ECT packet CE is a protocol violation and some endpoints will discard the packet.
3. **ECN is end-to-end.** The mark set by any router on the path is observed by the receiver and echoed to the sender. No router "intercepts" the mark to act locally — that is PFC's job, not ECN's.

### What RFC 3168 explicitly excludes

- RFC 3168 does not specify *when* a router marks CE. That is AQM's job (see RFC 7567).
- RFC 3168 does not specify the transport's response to receiving an ECN mark. That is per-transport (DCTCP, DCQCN, Timely, Swift, TCP standard ECN, etc.).
- RFC 3168 does not define *how* the receiver echoes the mark to the sender. In TCP, that's the ECE (ECN-Echo) flag; in RoCEv2 that's the CNP. In every transport, it's per-transport.

The RFC is narrow and cleanly scoped. The common misreading is to treat RFC 3168 as "the ECN system"; it is only one layer of it.

### The RFC 6040 wrinkle — tunnelling

When a packet is tunnelled (VXLAN, GENEVE, IP-in-IP, GRE), what should the outer header's ECN bits do? RFC 6040 is the answer. The short version:

- On encapsulation, copy the inner ECN to the outer (mostly).
- On decapsulation, combine the inner and outer ECN. If either says CE, the output is CE. Otherwise preserve the inner.

This matters for multi-tenant AI pods (`mod-104` Chapter 6, `mod-110`): VXLAN-encapsulated RoCE packets must preserve ECN across the tunnel. A switch that drops ECN on encap effectively disables DCQCN across the tunnel. Verify with per-NOS VXLAN config.

### The RFC 8311 wrinkle — L4S

RFC 8311 relaxes RFC 3168's restrictions to enable experiments with ECT(1) as a separate low-latency signal — the L4S (Low Latency, Low Loss, Scalable throughput) architecture. On a data-centre AI fabric, L4S is not the primary concern; it matters when you tunnel RoCE through an external network (cross-DC, sovereign internet) that may run L4S-aware queueing.

## RFC 7567 — Active Queue Management

### What the RFC is

RFC 7567 is **not an algorithm specification**. It is an IETF best-current-practice (BCP) document that updates the earlier RFC 2309 and tells the community: *every router should run Active Queue Management (AQM).* It argues for *why* AQM is necessary, enumerates algorithm properties AQM must have, and names several candidate algorithms (RED, PI², CoDel, PIE), but does not mandate a specific one.

The key takeaways:

1. **Tail-drop (the default queue discipline) is bad.** It synchronises TCP senders, produces bufferbloat, and defeats low-latency applications. RFC 7567 is explicit that passive tail-drop is no longer acceptable.
2. **The router should proactively signal congestion before the queue is full.** Early drop (or ECN mark) gives senders time to respond before a pile-up.
3. **The signal should be probabilistic / proportional, not binary.** Flows that send more should receive more signals. Linear-interpolated marking (WRED's curve from Chapter 2) is one implementation.
4. **ECN marking is preferred to drop when the flow is ECT.** Marking is non-destructive; drop forces retransmission.
5. **Flow-aware is better than aggregate.** Algorithms like FQ-CoDel that track per-flow state are preferred to flow-oblivious ones like RED when the resources exist.

### How WRED relates to RFC 7567

WRED (Weighted Random Early Detection) is one implementation of AQM. It satisfies RFC 7567's requirements:

- **Proactive.** Marks before the queue is full (between `Kmin` and `Kmax`).
- **Probabilistic.** Linear ramp from 0 to `Pmax`.
- **ECN-aware.** Marks CE instead of dropping on ECT flows.
- **Weighted by priority.** Different TCs have different curves — the "W" in WRED.

The ConnectX firmware WRED, the Spectrum WRED, the Broadcom buffer-admission-plus-ECN mechanism, Arista buffer profiles, Cisco WRED — all are AQM instances in the sense of RFC 7567.

### Other AQM algorithms worth recognising

- **RED (Random Early Detection).** The original, Floyd and Jacobson 1993. Simple but hard to tune; WRED is RED with per-class weights.
- **PIE (Proportional Integral controller Enhanced).** DOCSIS-oriented. Rarely on DC switches.
- **CoDel (Controlled Delay).** Nichols and Jacobson 2012. Tracks the minimum queue delay over a window and signals when it exceeds a target. Does not need pre-set thresholds. Linux kernel default on many interfaces.
- **FQ-CoDel.** Flow-queued CoDel. Per-flow queueing combined with CoDel. The Linux default qdisc for most interfaces.
- **PI², PI² with SCE (Some Congestion Experienced).** L4S-oriented AQM, works with the ECT(1) codepoint for L4S flows.

For an AI fabric switch, **WRED is what ships**. The reason to know the others is that in a vendor conversation you may hear "our switch supports PI² for L4S" or "we've looked at CoDel for mixed inference workloads" — and you should be able to position that against WRED without confusion.

### The three operational rules

1. **Any switch on an AI fabric must run AQM.** Tail-drop is a non-starter.
2. **AQM must be ECN-aware** (preferred to drop when the flow is ECT). This is the ECN + AQM joint posture.
3. **AQM thresholds are tuned per TC and per link speed**, not as a single global setting. See Chapter 2.

## IEEE 802.1Qbb — Priority Flow Control (PFC)

### What the standard is

IEEE 802.1Qbb is a 2011 amendment to the 802.1Q bridging standard that defines **Priority-based Flow Control**. It is now folded into the 802.1Q-2022 base standard.

Where 802.3x PAUSE (the original full-duplex flow control, 1997) could only pause *all* traffic on a link, 802.1Qbb defines a PAUSE frame that carries a bitmap of 8 priorities and can pause each priority independently.

### The frame format

An 802.1Qbb PFC frame is an Ethernet frame with:

| Field | Value | Role |
|---|---|---|
| Destination MAC | 01-80-C2-00-00-01 | Reserved multicast; consumed by MAC |
| Source MAC | sender's port | — |
| EtherType | 0x8808 | MAC Control frame |
| MAC Control Opcode | 0x0101 | PFC-specific opcode (0x0001 is the 802.3x PAUSE) |
| Priority Enable Vector | 16 bits (bits 8–15 reserved; bits 0–7 are per-priority enable) | Which priorities to pause |
| Time[0..7] | 8 × 16 bits = 16 bytes | Pause duration per priority (in quanta) |
| Padding + FCS | — | — |

**One PFC frame carries pause instructions for all 8 priorities simultaneously.** The receiver (who issued the pause) specifies, per priority, the pause time in quanta.

### The quantum

One pause **quantum** is defined as the time to transmit 512 bits at the link's data rate. So:

- At 1 Gb/s: 1 quantum = 512 ns.
- At 10 Gb/s: 1 quantum = 51.2 ns.
- At 100 Gb/s: 1 quantum = 5.12 ns.
- At 400 Gb/s: 1 quantum = 1.28 ns.
- At 800 Gb/s: 1 quantum = 0.64 ns.

The maximum pause time per priority is 65 535 quanta ≈ 84 ms at 1 Gb/s; at 400 Gb/s the same value is 84 μs. In practice switches emit far smaller quanta (hundreds to a few thousand).

### Where PFC lives in the stack

- **L2 only.** PFC is a link-layer protocol. It is not routed; a PFC frame is consumed at the destination MAC and does not cross a switch.
- **Per-link.** Each link's PFC state is independent of every other link's.
- **Bidirectional.** Each end can emit PFC frames to the other. Normally the receiver (whose buffer is filling) sends PFC to the sender; both roles can swap.

### The three operational rules

1. **PFC must have per-priority enablement, not fabric-wide.** Only the priorities that carry lossless traffic (priority 3 for RoCE data, in the canonical mapping — Chapter 4) should have PFC enabled. The rest are lossy. Enabling PFC on all priorities is an incident waiting to happen.
2. **PFC headroom is physics, not policy.** The receiver's XOFF threshold must leave enough buffer to absorb in-flight bytes after the PFC frame is emitted. The formula is in Chapter 2 and `mod-104` Chapter 2. Modern switches auto-compute from LLDP cable length; verify.
3. **PFC watchdog must be enabled on every port.** A continuous pause-held condition (routing loop, slow-drain receiver, misconfigured host) triggers watchdog, which locally flushes the paused queue and disables PFC until the condition clears. This is the containment for PFC storms.

### The DCBX LLDP TLVs

802.1Qbb is complemented by 802.1Qaz's **DCB Capabilities Exchange Protocol (DCBX)**, carried in LLDP TLVs. Two relevant TLVs:

- **PFC TLV.** Advertises which priorities are PFC-enabled on this port.
- **ETS TLV.** Advertises which priority-to-TC mapping and which bandwidth shares apply.

DCBX has two modes:
- **Willing.** The peer accepts the advertised configuration from the other side. Useful for auto-config but risky.
- **Non-willing.** Static configuration; the peer compares and logs mismatches.

**The production discipline is non-willing on both sides with static configs.** DCBX is for monitoring, not configuration. Chapter 4 reiterates this.

### What 802.1Qbb explicitly does not do

- **Does not provide end-to-end flow control.** PFC pauses only the directly connected peer. A pause condition that propagates (upstream switch pausing its upstream, etc.) is called **PFC backpressure**. Backpressure can be useful (it protects the fabric from overflow) or catastrophic (PFC storm) depending on topology and hygiene.
- **Does not provide loss-free end-to-end.** A packet can still be dropped if the buffer overflows (which should not happen if PFC is sized correctly, but verify).
- **Does not interact with ECN directly.** ECN and PFC are independent mechanisms on different layers. In practice they are used *together* — ECN as the primary (gentle, end-to-end) signal, PFC as the safety net (hop-local, heavy).

## The three-standard interlock

Design intent in one paragraph: **Operate the WRED curve (an AQM in the sense of RFC 7567) at the switch egress queue so that ECN marks (RFC 3168) are flipped on ECT packets before the queue grows to the PFC XOFF threshold (802.1Qbb). The marks propagate end-to-end to the senders, which reduce rate (DCQCN or equivalent). PFC fires only as a safety net if ECN-based rate reduction is not fast enough to prevent buffer overflow.**

Each standard does one thing:

- **RFC 3168:** defines the signal (ECN CE bit).
- **RFC 7567:** says how and when the switch marks (AQM best practices).
- **802.1Qbb:** defines the fallback when AQM-plus-ECN is not fast enough (PFC pause frame).

Three documents, three layers, one coherent system. If you confuse them in a design review, you will prescribe the wrong fix. The specific confusions to avoid:

### Six common misreadings

1. **"ECN is a congestion-control algorithm."** No — ECN is a *signal*. The algorithm is DCTCP / DCQCN / etc. ECN is *input* to the algorithm.
2. **"PFC is end-to-end flow control."** No — PFC is link-local. Backpressure gives it a limited end-to-end effect but it is not an end-to-end protocol.
3. **"AQM is WRED."** WRED is one AQM; AQM is the broader category. Other AQMs include CoDel, FQ-CoDel, PIE.
4. **"The DSCP field is in the Ethernet header."** No — DSCP is in the IPv4/IPv6 DS byte (L3). PCP (which looks similar but is 3 bits) is in the 802.1Q VLAN tag (L2).
5. **"ECN on IP breaks on tunnels."** Only if you implement the tunnel wrong. RFC 6040 specifies how to do it correctly; modern switches implement it.
6. **"Disabling PFC fixes PFC storms."** Disabling PFC turns the fabric lossy; RoCE collapses. The fix for PFC storms is PFC watchdog + routing hygiene + proper headroom, not disabling PFC.

## Tracing a congestion event through the standards

Here is a detailed example of an AI fabric responding to incast, with each standard's role annotated:

```
Time T=0:   128 QPs begin an AllReduce step. Each sends line-rate RoCE WRITE.
            Compute data packets carry DS byte = 10101000 (DSCP 42 → no, DSCP 26 << 2 = 104,
            so DS byte = 01101010 = 106; ECN = 10 = ECT(0)). Priority 3, PFC-enabled.

Time T=50μs: Spine port Z's egress queue depth on TC3 crosses Kmin (150 KB).
             Switch's WRED (an AQM; RFC 7567) begins marking CE bit on random
             fraction of ECT packets. ECN bits go 10 → 11 on marked packets.

Time T=100μs: Marked packets reach destinations.
              Destination NICs observe CE and emit CNP packets (RoCEv2's equivalent of
              RFC 3168 ECN-Echo). CNPs have DSCP 48, priority 7.

Time T=150μs: CNPs reach senders.
              Senders' DCQCN rate controllers multiplicatively reduce rate on
              per-QP basis.

Time T=200μs: Spine Z's queue depth drops below Kmin.
              WRED stops marking. Rate gradually recovers via Rai/Rhai timers.

If T=100μs: Spine Z's queue depth also crosses XOFF (70% of lossless pool).
             Switch emits 802.1Qbb PFC frame on priority 3 to the leaf feeding it.
             Leaf pauses priority-3 egress toward spine Z.

Time T=120μs: Leaf's own priority-3 ingress queue begins to grow.
              If it crosses its XOFF, leaf PFCs its upstream (the NIC).
              The NIC sees PFC on priority 3 and pauses the sending host's RoCE QP.

Time T=250μs: Senders' DCQCN rate reduction has taken effect.
              Spine Z's queue drains below XON. Leaf receives PFC resume.
              Normal operation resumes.
```

Three standards, each operating on its own layer, each on its own timescale, interlocking in exactly the way the design intends. In this trace, every behaviour is specified by one of the three documents cited, and the response is predictable and auditable.

## Where to read the actual standards

The RFCs are short enough to read in an afternoon:

- RFC 3168 is 63 pages but the critical sections are 5 (the codepoints), 6 (the TCP interaction), and 18 (security considerations). Allow 2 hours.
- RFC 7567 is 48 pages of BCP prose. Sections 3–5 are the operational guidance. Allow 1 hour.
- RFC 6040 is 24 pages, denser. Read sections 3–5 for the tunnelling mode.
- RFC 8311 is 10 pages. Skim.

IEEE 802.1Qbb-2011 is 40 pages; the 802.1Q-2022 absorbed version is 1800+ pages (the full bridging standard). **Do not read all of 802.1Q**; read the specific clauses on PFC:

- 802.1Q-2022 Clause 36 (Priority-based Flow Control).
- 802.1Q-2022 Clause 37 (Enhanced Transmission Selection).
- 802.1Q-2022 Clause 38 (DCB Capability Exchange Protocol).

Allow 2 hours for those three clauses.

Exercise 01 asks you to do this reading, with notes, so by the time you reach it you have read each at least once.

## What belongs here vs. elsewhere

- **This chapter:** the three standards, located, interlock explained, misreadings called out.
- **Chapter 1:** the research-paper family on top of ECN (DCTCP, DCQCN, etc.).
- **Chapter 2:** DCQCN tuning, including the specific WRED numbers.
- **Chapter 4:** the DSCP / PCP / SL mapping that lives alongside ECN and PFC.
- **`mod-104` Chapter 2:** first-principles DCB / PFC / ECN mechanics.
- **`mod-104` Chapter 7 / this chapter 5:** UEC's reframing of what a lossless fabric even means.

## Summary

- **RFC 3168 (ECN)** defines a 2-bit field in the IP DS byte. Two ECT codepoints and one CE codepoint. Routers mark CE; endpoints respond. No action at the router beyond the mark.
- **The DS byte layout:** DSCP in bits 0–5, ECN in bits 6–7. Decimal 26 as a DS byte is *not* DSCP 26. Compute as `DSCP << 2 | ECN_bits`.
- **RFC 7567 (AQM)** is BCP guidance: every router should run AQM, AQM should be proactive and probabilistic, ECN-aware is preferred to drop. WRED is one implementation.
- **RFC 6040** governs how ECN survives through tunnels. Critical for VXLAN/GENEVE-encapsulated RoCE.
- **RFC 8311** opens ECT(1) for L4S experimentation; not the primary concern inside an AI DC.
- **IEEE 802.1Qbb (PFC)** is an L2 PAUSE frame with per-priority (0–7) enable and per-priority quanta. EtherType 0x8808, reserved multicast MAC. Link-local, not end-to-end.
- **The three interlock:** AQM marks ECN on egress queue approaching congestion; endpoints respond via transport-level CC; PFC fires if the queue gets close to overflow.
- **Six misreadings to avoid:** ECN is not a CC algorithm, PFC is not end-to-end, AQM is broader than WRED, DSCP is not in the Ethernet header, ECN on tunnels works (if done right), disabling PFC breaks RoCE.
- **Read the standards.** RFC 3168 and 7567 in an afternoon; 802.1Q clauses 36–38 as needed.
