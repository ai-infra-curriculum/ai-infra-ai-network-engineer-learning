# MACsec on Inter-DC and Cross-Region AI Fabric

Two sites, each a GPU cluster. Between them, a stretch of fibre you do not own: dark fibre leased from a carrier, a wave on a DWDM system, or in the worst case a Layer-2 pseudowire crossing a provider edge. Checkpoints, dataset shards, embedding tables, and sometimes a hot gradient stream traverse it. Everything on the AI fabric has been engineered on the assumption that the physical layer is trusted. That assumption does not hold the moment the fibre leaves the hall.

This chapter is about one answer to that: **MACsec** (IEEE 802.1AE), the link-layer encryption built into modern switch and NIC silicon. The chapter is engineering-grade: what MACsec actually protects, how keys are managed in practice (MKA, IEEE 802.1X, or pre-shared), how it changes port behaviour on the wire, and what the throughput / latency / cost impact is on the silicon you will deploy it on.

Primary references:

- IEEE 802.1AE-2018, *Media Access Control (MAC) Security* — [standards.ieee.org/standard/802_1AE-2018](https://standards.ieee.org/standard/802_1AE-2018.html).
- IEEE 802.1X-2020, *Port-Based Network Access Control* — defines MKA, the MACsec Key Agreement protocol — [standards.ieee.org/standard/802_1X-2020](https://standards.ieee.org/standard/802_1X-2020.html).
- IEEE 802.1AEcg-2017 / 802.1AEbw-2013 / 802.1AEbn-2011 — the GCM-AES-256 and extended packet-number amendments folded into 802.1AE-2018.
- NIST SP 800-38D, *Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM)* — [doi.org/10.6028/NIST.SP.800-38D](https://doi.org/10.6028/NIST.SP.800-38D).

## What MACsec is — and what it is not

MACsec is **hop-by-hop link-layer encryption with integrity**, scoped to a single Ethernet segment between two MACsec-capable ports. A frame enters the port, gets authenticated and (optionally) encrypted with AES-GCM, a MACsec tag (SecTAG) is prepended between the source MAC and the Ethertype, an ICV (integrity check value) is appended, and the frame goes out. The receiving port verifies the ICV, decrypts, strips the tag, and hands a normal Ethernet frame to the forwarding plane.

Three things follow that are worth being very precise about:

1. **MACsec terminates at every intermediate MAC.** A frame that traverses switch A → switch B → switch C passes through two independent MACsec associations (A↔B and B↔C). It is *decrypted* in cleartext inside each switch's forwarding path. MACsec is not an end-to-end tunnel; IPsec or TLS is. The implication: MACsec is the right answer for *the untrusted span of fibre* and the wrong answer for "I want end-to-end confidentiality from host A to host B through a cloud."
2. **MACsec encrypts Ethernet frames, including VLAN tags.** With `encrypt yes` it is a confidentiality service; with `encrypt no` it is integrity-only ("MACsec ICV mode"). Integrity-only is sometimes acceptable on an intra-DC link where only forgery resistance is needed; across a provider network it is almost always the wrong choice.
3. **MACsec operates at Ethertype 0x88E5.** Middle-boxes that cannot speak MACsec will drop or strip it. A carrier MPLS pseudowire that promises transparent L2 transport may or may not pass 0x88E5 frames intact — this is the single most common deployment failure on cross-site rollouts. Verify with the carrier *before* the change window.

What MACsec does not do:

- It does not authenticate the endpoint beyond "it holds the pairwise key." Node identity is MKA + 802.1X territory; 802.1AE on its own cannot distinguish a stolen cable from a legitimate peer. See the key-management section below.
- It does not protect against a compromised switch that is on the key-chain. Every MACsec-capable device on a segment with a shared CAK can decrypt the segment.
- It does not provide traffic analysis resistance. Frame sizes, timing, and MAC addresses in the outer header remain visible; an observer on the dark fibre can still estimate throughput.
- It does not replace application-layer encryption. A checkpoint traversing MACsec + no-TLS object storage is confidential on the wire and in the clear at both ends. If the storage endpoint is in a different trust zone, you want TLS as well.

## Cipher suites and what to actually use

IEEE 802.1AE defines a family of cipher suites. Four are realistic on current switch and NIC silicon:

| Cipher suite | AES key size | Packet number width | ICV length | Notes |
|---|---|---|---|---|
| `GCM-AES-128` | 128 bits | 32 bits | 128 bits | Baseline; widely interoperable. |
| `GCM-AES-256` | 256 bits | 32 bits | 128 bits | Stronger key; same wire cost. |
| `GCM-AES-XPN-128` | 128 bits | 64 bits (extended) | 128 bits | Needed above ~500 Gbps aggregate per SA. |
| `GCM-AES-XPN-256` | 256 bits | 64 bits (extended) | 128 bits | 256-bit key + extended PN. |

The XPN (extended packet number) variants exist because a 32-bit PN exhausts at roughly 2³² frames per SA. On a 400 Gb/s link at minimum-sized frames this is minutes, not days — an engineering fact that matters once you move above 10 GbE and small frames. **Default to the XPN variants at 100 Gb/s and above.** This is the standing recommendation in the 802.1AE-2018 corrigenda and it matches the vendor guidance from both ASIC and NIC vendors.

The AEAD construction is AES-GCM per NIST SP 800-38D. GCM is nonce-misuse sensitive: reuse a (key, IV) pair and confidentiality collapses. MACsec builds its IV from the SCI (secure channel identifier) and the packet number; so long as the key-rotation and PN-exhaustion machinery is correct, this cannot happen in a conforming implementation. It *can* happen if operators share a CAK and manually configure SAKs — never do that.

## Key management — MKA, 802.1X, and the pre-shared fallback

MACsec's cryptography is only half the system. The other half is **MKA — MACsec Key Agreement**, defined in IEEE 802.1X-2020. MKA negotiates the SAKs (Secure Association Keys) that drive the AES-GCM engine from a shared CAK (Connectivity Association Key).

Three deployment modes, in increasing operational maturity:

### 1. Pre-shared CAK (CKN / CAK pair)

The simplest mode. Operator provisions a CKN (Connectivity Association Key Name) and a CAK on both peers out-of-band. MKA elects a key server, which derives SAKs and rotates them on the agreed interval.

Concrete config idiom (Cisco IOS XR / NX-OS style; see your vendor's manual for exact syntax):

```
key chain mka-cak
  key 01
    key-string <hex-blob>
    cryptographic-algorithm aes-256-cmac

mka policy inter-dc
  cipher-suite gcm-aes-xpn-256
  key-server priority 10
  macsec-cipher-suite gcm-aes-xpn-256

interface Ethernet0/0/0
  mka policy inter-dc
  mka pre-shared-key key-chain mka-cak
  macsec
```

Appropriate for a small number of static links — classically the inter-DC WAN. Not appropriate for a dynamic fabric with hundreds of endpoints, because the CAK is a shared secret and rotating it means a coordinated touch on every peer.

### 2. 802.1X EAP-TLS → MKA

The port-based mode. Each endpoint presents an X.509 certificate to a RADIUS server; on successful EAP-TLS, the RADIUS server returns an MSK, from which MKA derives the CAK. The CAK is now **per-peer**, bootstrapped by certificate identity, revocable, and tied to the identity management of the fleet.

This is the mode you want on anything at fleet scale. The PKI complexity is real (device-cert lifecycle, CRL / OCSP, enrolment) and belongs to the platform-security team — the `ai-infra-security` peer. Chapter 3 picks up the DPU-side of that bootstrap.

### 3. Dynamic / orchestrator-managed

Some vendors expose MKA state to an orchestrator (NSO, NetConf, YANG models) so CAK rotation and policy changes can be pushed centrally. OpenConfig has `openconfig-macsec` covering most of the MKA state. In a cross-region AI fabric you will almost certainly end up here as the fleet grows.

The one thing all three modes share: **key rotation is not free**. A rekey event drives a brief control-plane exchange and a SAK switch on both peers. On well-behaved silicon this is seamless; on misconfigured links it can drop a handful of frames. On a lossless fabric this means a pause event — which is a headline SLI from the `mod-109` catalogue. Tune the rekey interval long enough that it does not mask into normal background pause.

## The throughput / latency / cost impact on silicon

Vendors like to say "MACsec is at line-rate." It is mostly true and importantly incomplete. Here is what you must engineer around.

### Added bytes per frame

The SecTAG + ICV adds overhead per frame:

| Field | Size (bytes) | Always present |
|---|---|---|
| SecTAG header (TCI, AN, SL, PN) | 8 | yes |
| SCI (optional) | 8 | only if included in frame |
| ICV | 16 (GCM-128/256 default) | yes |

So a minimum 16-byte overhead, 24 bytes if SCI is carried on the wire, per frame. On a 1500-byte MTU this is ~1.1% bandwidth tax; on a 64-byte frame it is ~25%. For AI fabrics the frame-size distribution is strongly dominated by large RDMA write segments (near MTU), so the amortised overhead sits near 1–2%. The one wrinkle: **MTU budgeting**. If your fabric was engineered to 9216 jumbo MTU edge-to-edge and MACsec is enabled mid-path without adjusting the MTU on either end, you get silent packet drops as payload+MACsec header exceeds the carrier MTU. Confirm MTU headroom in the carrier contract before enabling encryption, and if the carrier offers only a 1500-byte MPLS pseudowire, treat MACsec as *gating* the rest of the design.

### Latency impact

GCM-AES in hardware is deterministic and small — vendor datasheets cite single-digit nanosecond port-added latency for the MACsec engine at 100 / 400 Gb/s. <!-- needs-research: cite concrete added-latency numbers for specific switch silicon (NVIDIA Spectrum, Arista 7800R3, Juniper PTX10K) if used in the lecture; vendors publish them in the product briefs. -->

Where latency *can* bite:

- **Serialisation of the extra bytes.** 16–24 added bytes serialised at line rate on a 400 Gb/s link is sub-nanosecond, but on a 10 Gb/s management link it is on the order of 10 ns per hop. In the inter-DC long-haul context the fibre-propagation delay (roughly 5 µs/km for glass) swamps everything else; the added bytes do not matter.
- **Rekey events.** A SAK switchover is handled in hardware on most modern silicon; some older or edge-case parts stall the forwarding pipeline for a small number of frames during the switch. This is a vendor-silicon question — ask explicitly in the hardware selection.
- **PN-exhaustion fallback.** If MKA cannot rotate a SAK before the PN exhausts, the port must stop forwarding. This is a hard failure mode, not a degradation mode. Monitor it.

### Throughput impact

On ASICs that have MACsec as a first-class engine (NVIDIA Spectrum-4, modern Broadcom Tomahawk and Jericho, Juniper Trio / Express), MACsec is at line rate for all cipher suites. On platforms where MACsec is a bolt-on (a separate crypto block, or a software path), throughput can fall below line rate under small-frame load — treat this as disqualifying for an AI fabric.

For NICs: BlueField-3 and ConnectX-7 expose MACsec on the host-facing port; verify the firmware release and the specific SKU supports your chosen cipher suite before design-lock. <!-- needs-research: confirm specific MACsec cipher-suite support on ConnectX-7 and BlueField-3 against the latest NVIDIA DOCA release notes before finalising the chapter. -->

### Switch silicon cost

MACsec is not free in silicon area. Vendors sometimes offer "MACsec" and "non-MACsec" SKUs; the former usually commands a price premium of a few percent to tens of percent per port, scaling with port count and speed. On an inter-DC application only a handful of ports actually need MACsec — the WAN-facing ones — so the common pattern is to concentrate MACsec on a dedicated "edge" or "border-leaf" tier rather than paying the SKU premium on every leaf.

## The rollout you will actually do

Concretely, this is how MACsec goes onto the AI fabric — the ordered sequence Exercise 1 walks through end-to-end:

1. **Inventory the untrusted spans.** Dark fibre, leased waves, MPLS pseudowires, provider L2VPNs. Every other link is intra-DC and does not get MACsec by default.
2. **Confirm the carrier passes Ethertype 0x88E5 transparently.** Non-negotiable prerequisite. If the carrier strips or inspects MACsec frames, you need a different circuit or a different control (IPsec in a router upstream).
3. **MTU headroom audit.** Carrier MTU ≥ fabric MTU + 32 bytes. If not, either increase carrier MTU or lower fabric MTU on this ingress path.
4. **Pick the cipher suite.** `GCM-AES-XPN-256` for anything 100 Gb/s and above.
5. **Pick a key-management mode.** PSK for 1–4 static links, 802.1X EAP-TLS for anything at fleet scale.
6. **Pre-stage the key infrastructure.** Key chains or RADIUS / PKI before touching any interface.
7. **Change window: one direction first.** Configure MACsec on one peer with the link administratively down; bring up the peer; verify MKA state goes to `secured`. Reverse-direction next. Many production outages come from configuring one side and bringing it up before the other is ready.
8. **Verify no throughput regression.** Replay the known-good `iperf3` or `ib_write_bw` baseline across the link. Look for CRC-free line-rate on realistic frame-size mixes.
9. **Instrument the MACsec counters.** Encrypted / protected / decrypted / validated frame counts, invalid-ICV, late-packet, delay-protect events. These feed the `mod-109` SLI catalogue; add them.
10. **Document the rekey interval and the PN-exhaustion margin.** Both should be a function of the link rate and the chosen PN width.

The one thing engineers skip and regret: **test the degraded path.** Pull the CAK on one side. Verify that the port transitions out of `secured` state and that the fabric does *not* fail open — i.e., frames stop passing, the IGP/BGP session drops, and the alarm fires. A MACsec deployment that silently fails open is worse than no MACsec: operators believe the link is encrypted when it is not.

## The failure modes you will see

Four production-grade failure modes to design around. None are hypothetical; all are consequences of the architecture above.

### 1. Mid-path provider "optimisation"

Carriers love to transparently optimise L2 circuits — dot1q-tag rewrites, provider MAC bridging, pseudowire MTU slicing. Any of these silently kills MACsec. The symptom is `mka: peer went down` and no recovery. Mitigation: insist in writing on 0x88E5 transparency; retain a monitor-only test at each cutover.

### 2. Rekey storms during fabric flap

If the link flaps (optic reseat, carrier maintenance), MKA renegotiates on every re-up. A link that flaps twice a minute will produce a continuous rekey background. On lossless fabrics this can mask real pause events because the correlation window fills with MKA churn. Mitigation: alarm on MKA-event-rate, not just MKA-state.

### 3. PN exhaustion on under-rotated SA

Operators sometimes set a very long SAK rotation interval ("rekey every 24 hours") on a 400 Gb/s link with 32-bit PN. Math says this will exhaust and the port will stop forwarding — a full traffic blackhole that recovers only on manual intervention. Mitigation: either use XPN cipher suites (default at ≥100 Gb/s) or compute a safe rotation interval from the link rate and enforce in config review.

### 4. Shared CAK across too many devices

A convenience config where one CAK is pushed to every edge switch means every edge switch is in the trust boundary. A single compromised switch gives an attacker the whole span. Mitigation: per-peer-pair CAKs, which is awkward with PSK and natural with 802.1X.

## Where MACsec sits in the module

MACsec is one leg of the fabric-security stool: it secures the *wire*. It does not partition tenants (Chapter 2's job: pKeys, VRFs, EVPN-VXLAN, per-tenant QoS). It does not police east-west host traffic (Chapter 3's job: DPU-side zero-trust enforcement). It does not provide an identity substrate (Chapter 4's job: SP 800-207 maps the control to a ZTA pillar; CISA guidance to a specific security control objective). It does not — by itself — defeat any MITRE ATLAS technique, but combined with the other controls it closes several (Chapter 5's crosswalk). The chapter sequence is explicitly *stacked*: each chapter adds an orthogonal control, and the final two chapters are the conformance layer that tells you which stack of controls to actually deploy.

## Summary

- MACsec is hop-by-hop link-layer encryption / integrity with AES-GCM, defined by IEEE 802.1AE-2018. It is the right control for the untrusted-fibre span between sites, not an end-to-end tunnel.
- At ≥100 Gb/s, default to the XPN (extended packet number) cipher suites — `GCM-AES-XPN-256` — because 32-bit PN exhausts in minutes under line-rate small-frame load.
- Key management is a spectrum: pre-shared CAK for a handful of static inter-DC links; 802.1X EAP-TLS + MKA for fleet scale; orchestrator-driven MKA at the hyperscale end.
- On modern switch and NIC silicon MACsec runs at line rate. The real costs are per-frame byte overhead (16–24 bytes), MTU headroom in the carrier contract, and PN-exhaustion risk if the rekey interval is too long for the link rate.
- Four failure modes dominate rollouts: carrier middle-box interference, rekey storms during flap, PN exhaustion on under-rotated SA, and overly broad CAK trust scope. Design and alarming must be explicit about all four.
- MACsec is one of four stacked controls in this module. Chapter 2 is tenant isolation — the control that prevents tenants from seeing each other inside a shared fabric.
