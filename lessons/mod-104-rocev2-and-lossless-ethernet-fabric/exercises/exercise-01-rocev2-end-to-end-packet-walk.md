# exercise-01: RoCEv2 End-to-End Packet Walk

**Estimated effort:** 2 hours

## Objective

Produce an **annotated end-to-end packet walk** for a single RoCEv2 RDMA WRITE and the Congestion Notification Packet (CNP) that it provokes, as it crosses a two-tier leaf-spine fabric. The deliverable is a readable, field-by-field document that a new teammate could use to orient themselves on an unfamiliar RoCE fabric capture.

You are not building a fabric. You are building the **mental model** that keeps the twelve-knob configuration matrix in Chapter 3 legible. If, after this exercise, you can look at a Wireshark RoCE capture and say "that's DSCP 26, class 3, going over that spine, and the CNP that follows is DSCP 48," you have what you need.

## Prerequisites

- Lecture Chapter 1 of this module.
- Familiarity with `mod-103` Chapter 1 (IB layer cake) and Chapter 2 (QP state machine, MR, verbs call graph).
- Access to the IBTA RoCEv2 Annex (Annex A17 of the IB Architecture Specification Volume 1; free download at [infinibandta.org](https://www.infinibandta.org/ibta-specifications-download/)).
- Optional (helpful): Wireshark 4.x with the IB plugin, or a sample RoCEv2 `.pcap` from the DOCA documentation / community. If you have access to two hosts with ConnectX NICs, even better.

## Problem statement

Pick one of these two fabrics as your context (document which one you chose):

- **Fabric A** — generic SONiC-on-Broadcom leaf-spine, 2 leaves × 4 spines, 400 Gb/s uplinks, jumbo MTU 9000, PFC on priority 3, ECN on TC3 with Microsoft reference WRED thresholds.
- **Fabric B** — Spectrum-X (Spectrum-4 switches + ConnectX-7), 2 leaves × 4 spines, 400 Gb/s uplinks, adaptive routing on, hardware CC on, PFC on priority 3 as a backstop.

Then walk a single `ib_write_bw --connection=RC -R -s 4096` run between **Host A** (on leaf 1, rail 0) and **Host B** (on leaf 2, rail 0). Document the packet trace at four stages:

1. **At the sender NIC egress** — field-by-field.
2. **At an intermediate spine port** under moderate congestion (2 Gb/s background cross-traffic on the uplink).
3. **At the receiver NIC ingress** — including what the CE bit tells it.
4. **The resulting CNP**, on its return trip.

## Requirements

Deliver one document (`packet-walk.md`), roughly 1500–2500 words, with this structure:

### 1. Topology diagram and assumptions

A compact ASCII or Mermaid diagram of the fabric with addressing (link IPs or BGP-unnumbered, VLAN tag assumption, IP subnets for hosts). Call out the choices you are making: VLAN ID, DSCP mapping, buffer profile, MTU.

### 2. The packet at egress

Full header stack, annotated. One table or diagram with every field named. Must include:

- Ethernet DA, SA, VLAN tag (TPID + PCP + VID), EtherType.
- IP src/dst, DSCP, ECN, TTL, protocol, length.
- UDP src port (name the hashing policy), UDP dst port, length, checksum.
- IB BTH: opcode (which opcode, exactly?), PSN, DestQP, A/M bit, pKey.
- IB extended header (RETH for WRITE), payload, ICRC trailer.

For each field, a 1–2 line annotation: "set by ConnectX firmware per `--pfc_prio=3`" / "assigned by SM / BGP", etc.

### 3. Hop-by-hop annotation

For each switch hop:

- Which fields change?
- Which classify the frame into which TC?
- Which fields are read by the ECMP hash?
- What happens on the egress queue? (below threshold / in-range for WRED marking / above max / PFC asserted). Call out which of these you are simulating on the loaded spine.

### 4. The CNP

The CNP as a complete frame, same depth as section 2. Explicitly:

- Which BTH opcode is this?
- Why is its DSCP 48 and ECN 00?
- Which TC does the fabric classify it into, and why is that class strict priority?
- What does the sender HCA do with it when it arrives?

### 5. Counter snapshot

Describe three counters that would change as a result of this trace and three that would stay flat:

- Example "changes": `np_cnp_sent`, `wred_marked` on the loaded spine port's TC3 queue, `rx_prio3_bytes` on the receiver.
- Example "flat": `rx_prio3_discards` (should stay zero), `pfc_tx` (should stay zero if ECN is working well), `rx_crc_errors_phy`.

## Starter guidance

- Chapter 1's "Walking a single RoCE WRITE, end to end" section is the skeleton. Your job is to fill in each step with specific field values and at least one annotation per field.
- Pick plausible addresses: `fd00::` / `10.x.x.x/24` for IPv6/IPv4 hosts, `10.0.0.X/32` for loopback/BGP IDs. Document the scheme so the reader doesn't have to reverse-engineer it.
- Where Chapter 1 cites a field name, cross-check it against the IBTA Annex A17 or the IBTA Volume 1 Chapter 9 section. Where names differ, note that.
- Keep the Wireshark aesthetic in mind: your reader should be able to map every field in your document to a decoded line in a RoCE pcap.

## Acceptance criteria

You pass this exercise if your document meets **all** of:

- [ ] Fabric A or Fabric B is named explicitly at the top, with addressing assumptions documented.
- [ ] Every field in the egress-packet section has both a named value and a 1–2 line annotation sourced from Chapter 1, the IBTA Annex A17, or a vendor doc.
- [ ] The hop-by-hop annotation describes at least **three** hops (sender-leaf, spine, receiver-leaf) and names the specific congestion state on at least one hop that triggers WRED marking.
- [ ] The CNP section correctly identifies the BTH opcode (0x81), the DSCP (48 / CS6), the ECN (Not-ECT), and the destination QP it addresses (the sender's QP, not a receive-side QP).
- [ ] The counter snapshot names at least three counters by their actual NIC-side or switch-side name — not generic "congestion counter."
- [ ] Your document does not invent terminology — every field you reference appears in the IBTA Annex A17, IBTA Volume 1, or the module's Chapter 1.

## Stretch goals

- **Second-fabric cross-reference.** Repeat the walk for the *other* fabric option (A if you did B, or vice versa). Call out specifically which steps change: on Spectrum-X, step 4 looks different (per-packet adaptive route + NIC reorder on receive); step 10 is replaced by an in-band CC signal rather than a CNP.
- **Multi-QP / NCCL walk.** Instead of a single `ib_write_bw`, walk a two-QP all-reduce ring step and show how the fabric's ECMP hashing distributes the two QPs across different uplinks when `src_port` is varied. Use the real `src_port` hash algorithm (document which one from the ConnectX programming reference).
- **PFC storm simulation.** Describe what the packet walk looks like if the receiver is slow-draining and PFC fires back to the sender. Which fields change / what paths are paused / what the PFC watchdog does at the 200 ms mark.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-104/exercise-01/`:

- `packet-walk.md` — the document.
- `topology.svg` or `topology.png` — if you drew the topology graphically.
- `sources.md` — IBTA revision cited, any vendor docs referenced, any pcap sample you consulted.
