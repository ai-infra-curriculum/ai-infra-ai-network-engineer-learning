# RoCEv2 End-to-End: Headers, Encapsulation, DSCP/ECN, and CNP

RDMA over Converged Ethernet version 2 (**RoCEv2**) is InfiniBand's transport layer re-homed onto a UDP datagram over IP over Ethernet. The queue-pair model, the verbs API, and the reliable-connected state machine you learned in [`mod-103`](../mod-103-infiniband-fabric-engineering/) are unchanged. What changes is **the bottom three layers**: a UDP/IPv4 (or IPv6) outer header replaces the IB Local Routing Header, the Ethernet switch replaces the IB switch, and the "lossless" property that IB gets from link-layer credits must now be engineered from **DSCP marking, PFC, and ECN**. This chapter walks a single RoCEv2 packet from HCA to HCA and names every field an AI-network engineer touches.

If a single picture holds the module together, it is this one:

```
+--------------------------------------------------------------------+
| Ethernet |  IP  |  UDP  |  IB BTH + ExtHdrs  |  Payload  |  ICRC  |
|  + VLAN  |      | dport |                     | (RDMA WR) |        |
|  + PCP   | DSCP | 4791  |                     |           |        |
|          | ECN  |       |                     |           |        |
+--------------------------------------------------------------------+
```

Everything downstream — PFC class selection (Chapter 2), WRED thresholds (Chapter 2–3), ECMP hash entropy, CNP generation, SONiC/Cumulus/EOS buffer profiles (Chapter 3), Spectrum-X adaptive routing (Chapter 4) — is a *decision about one of those fields*.

## Motivation: why RoCEv2 and not iWARP, not raw TCP

RDMA over Ethernet has had three serious attempts:

1. **iWARP** (RFC 5040 family) — RDMA on top of TCP. Loss-tolerant by construction; heavy per-connection state; weak hardware support outside Chelsio. Lost the hyperscaler race.
2. **RoCEv1** (IBTA Annex A16) — IB Link Layer carried directly in an Ethernet frame (EtherType 0x8915). Not routable — a single L2 broadcast domain limits scale. Deployed only in small clusters.
3. **RoCEv2** (IBTA Annex A17, published 2014) — IB transport carried over UDP/IP. Routable, ECMP-friendly, uses the same HCA silicon as IB. **Won.** Every modern hyperscaler AI-training cluster that isn't on InfiniBand is on RoCEv2.

So when you say "RDMA over Ethernet" in 2026, you mean RoCEv2. The relevant primary source is the **IBTA RoCEv2 Annex** — Annex A17 of the IB Architecture Specification Volume 1 — plus the IBTA's downloadable *RoCEv2 Specification* PDF. Keep both on hand; they are short (A17 is ~15 pages) and precise.

## The frame, one layer at a time

### Outer Ethernet

A standard IEEE 802.3 frame. For AI-fabric purposes it almost always carries:

- A **VLAN tag** (802.1Q), which supplies the **PCP** field (3 bits, 802.1p) — this is the Ethernet-side priority used by PFC. If the port is an untagged access port, the switch assigns a default PCP; if it is a tagged trunk, the NIC sets the PCP on egress based on the kernel's *skb* priority or on a `tc` filter.
- The **EtherType** is 0x0800 (IPv4) or 0x86DD (IPv6) — **not** 0x8915. 0x8915 is RoCEv1; you should refuse to deploy RoCEv1 in any new build.
- MTU is typically **9000 B** (jumbo), occasionally 4200 B on older fabrics. See the MTU subsection below for the math.

### IP

Standard IPv4 or IPv6. Two fields matter enormously:

| IP field | Bits | What it carries | Who sets it |
|---|---|---|---|
| **DSCP** | 6 (upper bits of the 8-bit TOS/TC byte) | Differentiated-Services Code Point | NIC on egress, from an RoCE-side mapping; often rewritten by switch policy |
| **ECN** | 2 (lower bits of same byte) | 00 = Not-ECT, 01 = ECT(1), 10 = ECT(0), 11 = CE | NIC sets ECT(0) or ECT(1); **switch** rewrites to **CE** on WRED match; CNP packet is not ECT |

DSCP is the Ethernet world's equivalent of the IB Service Level, and it is the field that gets **mapped to a PFC priority / traffic class** by the switch ingress classifier (Chapter 2). The canonical hyperscaler default — Microsoft Azure's DCQCN reference — is **DSCP 26 for RoCE data**, **DSCP 48 for CNP**, mapped to PFC class 3 and class 7 respectively. We'll revisit the choice in Chapter 2; for now it is enough to know that the DSCP byte is the hinge that ties the L4 priority to the L2 PFC class.

The **ECN** bits are the heart of the congestion story. Hosts set ECT(0) or ECT(1) in the IP header of outgoing RoCE data to signal that they understand ECN. An intermediate switch, when its queue depth exceeds the WRED minimum threshold, is **permitted to rewrite ECT→CE** on a fraction of packets probabilistically. The destination HCA observes the CE mark and emits a **Congestion Notification Packet (CNP)** back to the source (described below). CNP is the trigger for DCQCN rate reduction — the entire data-center RoCE congestion control loop pivots on this bit flip.

### UDP

RoCEv2 is **UDP-encapsulated** with:

- **Destination port 4791** — IANA-assigned (RFC 7604 references the IBTA assignment). This is how switches recognise RoCE traffic without parsing deeper — ECMP, ACLs, and QoS filters all key on `udp dport 4791`.
- **Source port** — on modern ConnectX NICs, derived per-QP from a hash over the QP tuple. This is the **flow-entropy** knob. ECMP on the switch hashes `{src_ip, dst_ip, L4_proto, src_port, dst_port}`; `dst_port` is pinned at 4791, so **src_port is where per-flow entropy comes from**. Setting `rroce_force_dscp_src_port` or the equivalent per-NIC knob to vary src_port per-QP is how you avoid elephant-flow polarisation on a fat-tree uplink (see Chapter 3's hashing subsection and the Meta case in Chapter 5).
- **UDP checksum** — on RoCEv2 this is typically computed by the HCA and verified by the receiver HCA. Setting it to zero (RFC 6935 behaviour) is seen on some IPv4 deployments; IPv6 requires non-zero. The ICRC at the payload tail is the real integrity check for the RDMA payload (see below).
- **Length** — standard UDP length. Combined with the IP header and Ethernet framing, this is what determines whether an RoCE message with a 4096-byte IB MTU fits in a 9000-byte Ethernet jumbo frame.

### IB Base Transport Header (BTH) and beyond

Everything from here down is **identical to InfiniBand**. The RoCEv2 payload begins with the IB BTH (12 bytes) that you read about in `mod-103` Chapter 1 — opcode, PSN, DestQP, pKey, etc. — followed by optional extended headers (RETH for RDMA WRITE/READ, AETH for ACKs, IETH for invalidations) and then the application payload, terminated by the **ICRC** (Invariant CRC, 4 bytes).

Two things change vs. IB:

1. The **GRH** (Global Routing Header, 40 bytes, used in IB when crossing subnets) is **absent** in RoCEv2 — the IP header has replaced it. This is why RoCEv2 saves 24 bytes of overhead vs. GRH-carrying IB packets, and why an IP sniffer like Wireshark can decode an RoCEv2 packet without an IBTA plugin (though a plugin helps).
2. **ICRC coverage** is defined by Annex A17 Section A17.4 so that it is invariant across IP TTL decrements, DSCP rewrites, and ECN marking. In practice this means a switch can mark CE, rewrite DSCP, or decrement TTL without invalidating the ICRC; a switch that **encapsulates or decapsulates** (VXLAN tunnel endpoint) must rebuild the frame carefully or the receiver will drop on ICRC mismatch. See Chapter 6's EVPN-VXLAN section for the operational consequence.

### The whole frame, with sizes

For an RoCE WRITE of a single 4 KB message on a 9000-byte MTU fabric, with VLAN:

| Bytes | Field |
|---|---|
| 18 | Ethernet DA + SA + 802.1Q tag + EtherType |
| 20 | IPv4 header (no options) |
| 8  | UDP header |
| 12 | IB BTH |
| 16 | IB RETH (RDMA extended transport header) |
| 4096 | RDMA payload |
| 4  | ICRC |
| 4  | Ethernet FCS |

Total ~4178 bytes — a comfortable fit in a 9000-byte jumbo. The per-packet overhead is ~82 bytes (~2 % of the payload). On a 4200-byte MTU fabric the message is split into two packets. On older fabrics stuck at 1500-byte MTU, you pay 10 %+ overhead and thrash the NIC's packet rate — one of the strongest reasons to insist on jumbo frames in any RoCE build.

## Mapping DSCP to PFC class (the one engineering decision)

The RoCE NIC emits every data packet with a DSCP value and a PCP value. The switch ingress classifier maps **one of those two fields** to a traffic class (TC). *Which* field it uses is NOS-specific:

- **NVIDIA Cumulus / SONiC / EOS with "pfc-dscp" or "qos trust dscp"**: the switch trusts the DSCP byte. PCP is ignored on these ports.
- **Legacy "pfc-cos" or "qos trust cos"**: the switch trusts the 802.1p PCP. This is the older DCB model. Run it only when the NIC cannot be configured to set DSCP (rare in 2026).

Pick **DSCP trust** in every new build. Reason: DSCP survives L3 hops (a router does not rewrite it unless policy says to), PCP is L2-only and gets stripped at any L3 boundary. On an AI fabric with BGP-unnumbered leaf-spine, every leaf uplink is an L3 interface — PCP is gone the moment the packet leaves the leaf. See Chapter 3 for the per-NOS config.

The canonical mapping, following the Microsoft DCQCN reference and preserved by NVIDIA's RoCE deployment guide:

| Traffic | DSCP (decimal / AF class) | PCP | Traffic class / queue | PFC enabled? | ECN enabled? |
|---|---|---|---|---|---|
| **RoCE data** | 26 (AF31) | 3 | TC3 | Yes | Yes (WRED on TC3) |
| **CNP** | 48 (CS6) | 7 (or 6) | TC7 (strict priority) | No | No (CNPs must not be marked or dropped) |
| **Best-effort / control** | 0 (default) | 0 | TC0 | No | Optional |

Two rules this table encodes:

1. **CNPs ride a lossless strict-priority queue above RoCE data.** They are small (16 bytes of IB + headers), rare (one per RTT per congested QP), and *must* get through fast. Losing CNPs defeats the entire DCQCN loop.
2. **PFC is on RoCE data, not on CNPs.** Enabling PFC on the CNP class invites priority deadlocks (Chapter 2).

If you remember nothing else from this chapter, remember the DSCP values 26 and 48 and the association with PFC class 3 and 7. Every switch config in Chapter 3 begins with that mapping.

## The Congestion Notification Packet (CNP)

When a receiver sees a RoCE packet with CE marked, it generates a CNP addressed to the packet's source QP. CNP is defined in **IBTA Annex A17 Section A17.3** and is a bare IB packet (BTH + no payload) carried the same way as data (UDP/IP/Ethernet), with a few specific fields:

- **BTH opcode** 0x81 (RoCEv2 CNP). This is how a receiver distinguishes CNP from a data packet.
- **DestQP** — the source QP of the congested flow, so the HCA on the other end knows which QP to throttle.
- **DSCP** — 48 (CS6) by convention. Switch policy puts it in its own strict-priority, non-lossless class.
- **ECN** — must be **Not-ECT (00)**. CNPs themselves are never ECN-marked; marking a CNP would create feedback.

NIC-side behaviour on CNP receipt is the rate-adjustment half of DCQCN:

- The HCA maintains a per-QP rate estimate.
- Each CNP reduces the rate by a multiplicative factor (default ~2% on ConnectX firmware; tunable via `rp_g`).
- In the absence of CNPs for a time window (`rp_time_reset`, typically ~300 μs), the rate increases additively (`rp_byte_reset`, bytes per step, typically ~10 MB).
- The scheme is **Datacenter QCN (DCQCN)** and is a direct descendant of the IEEE 802.1Qau QCN effort, adapted for RoCEv2. The authoritative paper is Zhu et al., *"Congestion Control for Large-Scale RDMA Deployments,"* SIGCOMM 2015 — read it in Chapter 2.

Two reality checks:

- **CNPs cost PCIe bandwidth and NIC CPU.** On a badly tuned fabric, a congested flow can emit tens of thousands of CNPs/sec per source. The firmware rate-limits CNP generation (one CNP per QP per `min_time_between_cnps`, typically 4 μs), which bounds the pathology.
- **CNP packets are never dropped.** If they are, DCQCN never converges. Chapter 2's switch config puts CNP on a strict-priority non-WRED queue; Chapter 6's EVPN-VXLAN deployment has to make sure no tenant policer accidentally polices CS6.

## The ICRC — what it covers, and why it matters at VXLAN endpoints

The IB ICRC is 4 bytes at the tail of the IB payload. In RoCEv2 it is computed over:

- The IB BTH and its extended headers.
- The RDMA payload.
- **Pseudo-values** for fields that change in flight: TTL is treated as a fixed value, DSCP is masked, the IP ECN bits are masked, the IP checksum is masked.

This design is deliberate. It allows **switches to decrement TTL, mark ECN, remark DSCP** without recomputing the ICRC. The receiver verifies ICRC on the invariant portion and ignores the variant fields.

What the ICRC does *not* tolerate:

- **VXLAN/MPLS encapsulation changes to the inner frame.** If a VTEP strips and re-adds an outer Ethernet header (changing MACs), it must not touch the inner IP or UDP — the IB ICRC covers nothing outside the IB headers, so pure outer encap is safe. But a VTEP that runs NAT on the inner IP will break ICRC.
- **IP fragmentation.** RoCEv2 relies on path MTU being large enough that the UDP packet is never fragmented. Enable `IP_DF` and size the fabric for the full MTU.
- **IPsec in transport mode over the inner IP.** You cannot IPsec-wrap the RoCE flow at the fabric and expect the receiver HCA to verify ICRC. Use MACsec at the Ethernet layer instead; see `mod-110`.

The practical rule: **if the receiver reports an unusually high `icrc_error` counter on the NIC, suspect either a flaky cable (bit errors that survived FEC) or a switch in the path that is mangling fields the ICRC covers.** Run `ethtool -S` on the NIC port for the per-counter breakdown; the ConnectX firmware exposes `rx_crc_errors_phy`, `rx_icrc_encapsulated`, etc., as separate counters.

## MTU: Ethernet MTU, IP MTU, and RoCE path MTU

RoCEv2 inherits the IB path-MTU convention: the application-visible path MTU is one of 256, 512, 1024, 2048, or **4096 bytes** (Chapter 1 of `mod-103`). This is the *payload* size the HCA uses per packet.

Those IB-level MTUs must fit *inside* the Ethernet MTU with all overhead included:

- IB path MTU = 4096 B → Ethernet MTU ≥ **~4200 B**.
- IB path MTU = 2048 B → Ethernet MTU ≥ **~2200 B**.
- IB path MTU = 1024 B → Ethernet MTU ≥ **~1100 B**.

Hyperscaler RoCE builds run Ethernet MTU at **9000 B** jumbo. Headroom is cheap, the NIC hardware segments fine, and the larger frame reduces per-packet overhead by ~4× vs. 1500 B. The IB path MTU is still 4096 B — there is no 8192-byte IB MTU — so the "extra" 4800 bytes of Ethernet MTU is just slack that keeps you clear of corner cases (VLAN double-tagging, VXLAN encapsulation, etc.).

If you see an NCCL log reporting path MTU of 1024 or 2048 on a pair of ConnectX-7 ports, something in the chain (NIC configuration, switch port MTU, LLDP-advertised MTU) has clamped it. Fix it: the full-speed collective shape of NCCL assumes 4096.

## Walking a single RoCE WRITE, end to end

Trace an `ib_write_bw` run with `-x 1 --use_cuda=0` between two hosts on a two-tier leaf-spine fabric. The relevant steps:

1. **Host A** calls `ibv_post_send` with a WR of opcode `IBV_WR_RDMA_WRITE`, destination RKey + remote virtual address. The HCA DMA-reads the local MR and begins packetisation.
2. **HCA A** forms the first packet. Ethernet header: DA = default gateway MAC (because the destination is on a different L3 subnet in leaf-spine; for same-subnet RoCEv1 this would be the peer MAC, but that isn't relevant to RoCEv2). IP header: `src = A`, `dst = B`, `DSCP = 26`, `ECN = ECT(0)`, `TTL = 64`. UDP: `dport = 4791`, `src_port = H(QPN, …)`. IB BTH: opcode `0x0A` (RDMA WRITE First or Only), PSN, DestQP = B's QP number.
3. **HCA A** emits the frame to the leaf switch via its 400 Gb/s port.
4. **Leaf switch** parses: EtherType 0x0800 → IP → DSCP 26. Ingress classifier maps DSCP 26 → TC3. TC3 is PFC-enabled. The packet lands in TC3's egress queue on the uplink to one of N spines, selected by ECMP hash over `{src_ip, dst_ip, L4_proto, src_port, dst_port}` — src_port provides the per-flow entropy.
5. **Egress queue on the leaf** is below the ECN minimum threshold. Packet is forwarded unmarked; TTL decrements to 63.
6. **Spine switch** does the same: DSCP 26 → TC3, ECMP to the destination leaf. Now the fabric is loaded: the egress queue to the destination leaf has 400 KB of other RoCE flows backing up on this packet's path. Queue depth crosses the ECN minimum. The WRED algorithm (Chapter 2) computes a marking probability and rewrites **ECN = CE** on this packet.
7. **Destination leaf** — the egress queue to HCA B has only two flows in it. Below ECN threshold. Forwarded unmarked. TTL = 62.
8. **HCA B** receives the packet. The IP ECN bits read CE. HCA B records "a CE was seen on QP B" in its congestion-tracking state.
9. **HCA B** completes the RDMA WRITE into its MR, generates an ACK (if required), and after `min_time_between_cnps` (4 μs) **emits a CNP** addressed to A. CNP has DSCP 48, ECN 00, BTH opcode 0x81.
10. **CNP transits the fabric** in TC7 (strict priority) — crosses the same spine but via TC7's non-WRED queue; delay is ~2 μs end-to-end at 400 Gb/s.
11. **HCA A** receives the CNP. Looks up the source QP in its DCQCN state. Applies multiplicative rate reduction. The next WR posted on that QP will go out at a lower rate, which translates to a wider inter-packet gap.
12. If congestion persists, more CNPs arrive at HCA A and the rate shrinks further. If no CNP arrives in `rp_time_reset`, the rate recovers additively back toward line rate.

Everything in Chapters 2–7 of this module is engineering one of those steps. The lecture-chapter map:

- Chapter 2 — steps 2, 4, 6 (NIC + switch mapping, WRED, PFC classes).
- Chapter 3 — step 4 as a NOS-by-NOS implementation.
- Chapter 4 — steps 6 and 10 on Spectrum-X: adaptive routing changes step 4, in-fabric CC changes step 6.
- Chapter 5 — steps 1 and 4 at Meta / Microsoft scale: QP count, flow placement, oversubscription.
- Chapter 6 — step 2 inside an EVPN-VXLAN overlay.
- Chapter 7 — a UEC future where steps 9–11 are structurally different (packet spraying, receiver credit, in-network collectives).
- Chapter 8 — when the above is sufficient vs. when InfiniBand remains the right answer.

## The counters an engineer actually reads

On the **NIC** (via `ethtool -S <iface>`), the ConnectX exposure for RoCE includes:

- `rx_prio3_pause` / `tx_prio3_pause` — IEEE 802.1Qbb PFC frames sent / received on class 3 (data). Nonzero = PFC is firing (which is normal under load, concerning under light load).
- `rx_prio3_discards` — packets dropped on priority 3 before PFC could rescue them (ingress buffer exhaustion). Should be zero on a healthy lossless fabric.
- `rx_cnp_sent` / `tx_cnp_received` on some firmware revisions — explicit CNP counters.
- `np_cnp_sent` / `rp_cnp_handled` — the modern per-QP CNP counters, exposed under `/sys/class/infiniband/mlx5_X/ports/1/hw_counters/`.
- `out_of_sequence`, `packet_seq_err`, `local_ack_timeout_err` — RC-level retransmission counters. In a lossless fabric these should be zero or near-zero; if they tick, you have real loss (PFC storm cleared, or bad cable).

On the **switch** (NOS-dependent, generalised):

- Per-port, per-TC `ingress_drop` — ingress buffer overflow. Nonzero on TC3 under load is a configuration problem.
- Per-port, per-TC `wred_marked` — packets ECN-marked by WRED. Baseline nonzero under load, healthy.
- Per-port, per-TC `pfc_rx` / `pfc_tx` — PFC frames in each direction.
- `pfc_watchdog_storm_detected` — the switch's deadman switch kicked in because PFC was continuously asserted beyond the watchdog interval. If nonzero, read Chapter 2's PFC storm section carefully and run the exercise.

Reading one or two of those per side is usually enough to sanity-check that a RoCE link is operating as designed. A real triage sweep (ten counters, disciplined order) is the topic of `mod-109`.

## Summary

- RoCEv2 is IB transport + IB verbs + UDP(4791)/IP(DSCP+ECN)/Ethernet(VLAN+PCP). Everything above the UDP header is IB; everything below is where you engineer the fabric.
- **DSCP 26 → PFC class 3** for RoCE data; **DSCP 48 → strict-priority class 7** for CNP. These values are not negotiable at the engineering boundary — every NOS in Chapter 3 uses them as its default.
- **ECN** on the IP header is the congestion signal. Switches mark CE on WRED match; destination HCA responds with a CNP; source HCA runs DCQCN to adjust rate.
- The **ICRC** at the packet tail covers the RDMA payload and invariant IB header fields but masks TTL/DSCP/ECN/IP-checksum, so switch rewrites of those fields are safe. **VXLAN / NAT on the inner IP will break ICRC** — important for Chapter 6.
- **MTU** — Ethernet 9000 B, IB path MTU 4096 B. Anything smaller is a bug.
- **UDP source port** is the ECMP entropy knob. Vary it per QP (HCA default on ConnectX-7+); do not let the fabric converge all flows onto one hash bucket.

Chapter 2 picks up at the switch: PFC, ETS, DCBX, and WRED on both the NIC and the switch — how you *build* the lossless property this chapter assumes.
