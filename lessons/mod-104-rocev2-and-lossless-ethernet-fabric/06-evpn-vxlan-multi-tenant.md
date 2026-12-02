# EVPN-VXLAN: Multi-Tenant AI Pods on a Lossless Ethernet Fabric

An InfiniBand fabric gets multi-tenancy from **pKeys** (`mod-103` Chapter 5): a 16-bit value in the Base Transport Header enforced by HCA and switch. An Ethernet fabric does not have that. To isolate tenants on a shared RoCE fabric you need an **overlay**, and the industry-standard overlay for data-center multi-tenancy is **EVPN-VXLAN**:

- **VXLAN** (RFC 7348) — the data-plane: an MAC-in-UDP encapsulation that lets you carry tenant Ethernet frames across an IP underlay without touching the underlay routing table.
- **EVPN** (RFC 7432 / RFC 8365 for VXLAN specifically) — the control-plane: a BGP address-family that advertises tenant MAC, MAC+IP, and IP-prefix routes between VXLAN Tunnel Endpoints (VTEPs). Replaces flood-and-learn with BGP-driven state.

This chapter is the engineering recipe: what each tenant looks like, what the VTEP does on an RoCE packet, how EVPN routes carry the state, and the specific corner cases that matter when the payload is RoCEv2 instead of TCP.

## What the overlay buys you

Three tenant isolation properties:

1. **Data-plane isolation** — tenant A's RoCE flows never see tenant B's RoCE flows, even if they happen to use overlapping private IP ranges. VXLAN's 24-bit VNI (VXLAN Network Identifier) tags every tunnelled frame with its tenant.
2. **MAC/IP overlap tolerance** — tenants can use overlapping CIDRs (10.0.0.0/16 for every tenant) without collision because the VNI scopes them.
3. **Routing isolation** — tenant A can have its own BGP policies, its own route maps, its own internet egress, all without touching the underlay.

Three properties EVPN-VXLAN does **not** give you for free:

1. **Performance isolation.** VXLAN does not create separate queues; tenant A and tenant B's RoCE traffic still share the same leaf/spine queues on TC3. If one tenant is bursty, the other feels it unless you also apply per-tenant scheduling. Chapter 10 of `mod-110` treats this as the full multi-tenant isolation story.
2. **Lossless property across tenants.** VXLAN preserves the inner DSCP (copy on encap, copy on decap) **if the NOS is configured correctly**. Default settings sometimes don't copy DSCP; you must verify.
3. **PFC domain isolation.** A PFC storm in TC3 affects every tenant's RoCE flows. EVPN gives you VLAN-level logical isolation; PFC operates on physical priorities.

Read as: EVPN-VXLAN is **mandatory** for multi-tenant AI pods, **insufficient** on its own for performance isolation, and **complementary** to the physical-layer QoS of Chapter 2.

## The VTEP, in the data path

A **VXLAN Tunnel Endpoint** is the switch (or NIC) that encapsulates egress frames and decapsulates ingress frames. On an AI leaf-spine, VTEPs usually live on the **leaf** switches (each leaf is the VTEP for all workloads attached to it). The frame transformation on a packet between two hosts in the same tenant VNI on two different leaves:

**Before VXLAN encap** (the RoCE frame emitted by the sending host, as in Chapter 1):

```
[ Ethernet | IP(src=A, dst=B, DSCP=26, ECN=ECT) | UDP(4791) | IB-BTH | payload | ICRC | FCS ]
```

**After VTEP encap** (what rides the underlay between leaf-A and leaf-B):

```
[ Outer-Eth | Outer-IP(src=leafA_VTEP, dst=leafB_VTEP, DSCP=26, ECN=ECT) | UDP(4789, VXLAN)
  | VXLAN(VNI=10001, flags, reserved)
  | Inner-Eth | Inner-IP(src=A, dst=B, DSCP=26, ECN=ECT) | UDP(4791) | IB-BTH | ... | ICRC | FCS ]
```

Three invariants the VTEP must preserve for RoCE:

1. **Inner DSCP** must be copied to **outer DSCP**. Otherwise the underlay switches will not classify the encapsulated RoCE traffic into TC3 and lossless PFC will not apply. Every NOS has an explicit knob for this (`qos remark outer-dscp` or `vxlan encap dscp copy-inner` — check Chapter 3's NOS matrix).
2. **Inner ECN** must be reflected in **outer ECN**. RFC 6040 is the authoritative reference on tunnel ECN handling. If the outer gets CE-marked by a spine switch, the egress VTEP must copy that CE back to the inner ECN before decapsulation. Otherwise the destination HCA never sees the congestion signal.
3. **No NAT or modification of inner IP, UDP, or IB fields.** The RoCE ICRC (Chapter 1) covers the inner IB payload invariants; if a VTEP rewrites the inner IP, the ICRC check at the destination HCA fails. Pure encapsulation (headers added/removed, inner untouched) is safe; translation is not.

### VXLAN UDP port and the double-UDP header

The outer UDP destination port for VXLAN is **4789** (IANA assigned). The outer UDP source port is traditionally **a hash of the inner frame headers** — this is what gives underlay ECMP visibility into tenant flow diversity. Ensure your VTEP generates entropy in the outer UDP src-port; on most ASICs this is automatic.

Note the double UDP: outer UDP(4789) carries VXLAN which carries inner UDP(4791) which carries RoCE. Two UDP checksums (outer and inner); the outer is typically zero on modern deployments (RFC 7348 allows it), the inner is computed by the HCA.

### MTU budgeting

VXLAN encapsulation adds **50 bytes** of headers (outer Eth 14 + outer IPv4 20 + outer UDP 8 + VXLAN 8), plus any VLAN tag on the outer. With Chapter 1's 9000 B jumbo Ethernet MTU, this fits comfortably:

- Jumbo MTU: 9000 B
- VXLAN overhead: 50 B
- Inner RoCE frame payload with IB MTU 4096: ~4178 B
- Total: ~4228 B

You still have ~4700 B of headroom. **This is why AI fabrics insist on jumbo MTU** — a 1500-byte underlay would force fragmentation on every encapsulated RoCE jumbo, which breaks ICRC. Verify with `nv show qos buffer-pool` or NOS equivalent that the underlay MTU is 9216 B (jumbo + 216 B ethernet headroom).

## The EVPN control plane

EVPN carries five route types in BGP's L2VPN/EVPN address-family (SAFI 70). For VXLAN overlays the ones that matter:

| EVPN Route Type | Carries | What AI-fabric engineers use it for |
|---|---|---|
| **Type 1 (Ethernet Auto-Discovery)** | Ethernet Segment Identifier (ESI) + VNI/VLAN list | Multi-homing (RFC 7432 §8.2). Used when a host has LAG to two leaves (Chapter 6 exercise). |
| **Type 2 (MAC/IP Advertisement)** | MAC + optional IP, scoped by VNI | The workhorse: every tenant VM/container MAC is advertised as Type 2. |
| **Type 3 (Inclusive Multicast Ethernet Tag)** | VTEP list per VNI | Used to build the BUM (Broadcast/Unknown-unicast/Multicast) tree per tenant. Ingress replication model. |
| **Type 4 (Ethernet Segment)** | ESI + VTEP IP | Designated-forwarder election for multi-homing. |
| **Type 5 (IP Prefix)** | IP prefix + VNI + next-hop VTEP | Overlay routing — tenant prefix routes without Type 2 scaling pain. RFC 9135 for Type 5 symmetric IRB. |

For an AI-pod multi-tenant deployment, the common patterns:

- **L2 overlay (bridging within a VNI)** — Type 2 + Type 3. Tenants run their own IP addressing; the fabric only forwards L2. Simple; limits tenant size to one broadcast domain's worth of MACs.
- **Symmetric IRB with Type 5** — each VTEP is both an L2 gateway (for Type 2 MACs on its attached ports) and an L3 gateway (for Type 5 prefixes). The common pattern for AI tenants that span multiple subnets. See RFC 9135 for the precise forwarding model.

### The "symmetric IRB" packet walk

For an RoCE flow between two hosts in the same tenant but different subnets:

1. Sender host S1 (10.1.1.10/24) emits an RoCE frame to receiver R1 (10.1.2.10/24). Destination MAC is the tenant's L3 gateway MAC on the leaf (the IRB interface).
2. Ingress leaf (acting as VTEP + L3 gateway) performs **routed decap-free encap**: it does **not** decapsulate anything (there's nothing to decapsulate; the frame is not VXLAN yet). It performs an IP lookup using the **tenant's L3 route table** (populated by EVPN Type 5), finds that 10.1.2.0/24 is reachable via a remote VTEP (leaf B), and encapsulates with VNI = tenant's L3 VNI.
3. Underlay forwards via the spine.
4. Egress leaf (leaf B) receives the VXLAN packet, decapsulates, recognises the tenant L3 VNI, performs an IP lookup in the tenant VRF, finds R1 as a locally-connected ARP entry, rewrites the Ethernet header to R1's MAC, forwards.
5. R1 receives a normal RoCE frame with DSCP 26 (preserved by the encap/decap).

The RoCE application is unaware any of this happened. The DCQCN loop runs end-to-end (sender HCA to receiver HCA); CNP packets ride the same overlay back.

### EVPN control-plane configuration

Minimal config (Cumulus NVUE):

```
nv set evpn enable on
nv set vrf TENANT_A evpn vni 10001
nv set vrf TENANT_A router static 0.0.0.0/0 via 10.1.1.1   # tenant egress
nv set interface vlan101 ip vrf TENANT_A
nv set bridge domain br_default vlan 101 vni 20101          # L2 VNI for VLAN 101
nv set bridge domain br_default vlan 101 ptp off
nv set router bgp autonomous-system 65001
nv set router bgp router-id 10.0.0.1
nv set router bgp address-family l2vpn-evpn enable on
nv set router bgp address-family l2vpn-evpn neighbor swp1 activate on
nv set router bgp address-family l2vpn-evpn route-advertise ipv4 enable on
```

Minimal config (Arista EOS):

```
vrf instance TENANT_A
   ip routing vrf TENANT_A
!
vxlan controller-client vrf TENANT_A
   vni 20101
!
router bgp 65001
   address-family evpn
      neighbor ... activate
   vrf TENANT_A
      router-id 10.0.0.1
      address-family evpn
         route-target import evpn 1:10001
         route-target export evpn 1:10001
```

Minimal config (SONiC — FRR-based):

```
vtysh -c "configure terminal" \
      -c "vrf TENANT_A" \
      -c "vni 20101" \
      -c "exit" \
      -c "router bgp 65001" \
      -c "address-family l2vpn evpn" \
      -c "advertise-all-vni"
```

Chapter 3's NOS matrix is the fuller recipe. The pattern is the same across NOSes: declare the VRF, bind it to a VNI, enable the EVPN address-family, activate it on the spine neighbors.

## Tenant QoS: keeping Chapter 2 working across the overlay

The single most common bug on an EVPN-VXLAN RoCE fabric: **the inner DSCP is not preserved** on encap or on decap, so the underlay switches see the outer packet as DSCP 0 (best-effort) and classify it into TC0 instead of TC3. PFC and ECN never apply. The lossless property dies silently. NCCL eventually logs retransmits; by then the cluster is unstable.

The fix per NOS:

- **Cumulus / SONiC** — `nv set qos remark trust-tunnel-copy-dscp on` or equivalent. The default on modern Cumulus is "copy inner to outer on encap"; verify.
- **Arista EOS** — `qos trust dscp` on the VTEP source interface + `vxlan dscp` policy to copy. Explicit.
- **Cisco NX-OS** — `interface nve1 / qos trust dscp; mpls ldp dscp ... copy-inner`. Platform-dependent.
- **Juniper Junos** — `class-of-service dscp-copy-inner-to-outer` or similar; verify in release notes.

The acceptance test is simple: send an RoCE flow over the overlay, span-capture on a spine port, verify the outer IP header reads DSCP 26. If it reads 0, your VTEP is not copying.

### ECN across the tunnel — RFC 6040

RFC 6040 defines four ECN behaviors at tunnel endpoints:

- **Normal mode** — on encap, copy inner ECN to outer. On decap, if outer is CE and inner is not-CE, promote inner to CE. **This is the mode RoCE requires.**
- **Compatibility mode** — ignore ECN at the tunnel. Unsafe for RoCE.

Ensure your VTEP runs normal mode (the default on all modern NOSes). Verify with a span capture: under load, you should see CE marks propagating from outer to inner at decap.

## PFC across the overlay

PFC is link-local — it operates between a switch and its direct peer on a physical port. VXLAN is an overlay that spans multiple physical links. **PFC therefore operates on the underlay, not the overlay.** When leaf-A's uplink to spine-S congests on TC3, PFC fires between leaf-A and spine-S; the tenant whose frames are stuck in the TC3 queue experiences backpressure, but the tenant has no visibility into "which physical port."

Two consequences:

- **A noisy tenant affects all tenants on the same physical link.** You can carve logical VNI/VRF isolation all day, but every tenant's RoCE flows on TC3 share the same physical queue. For noisy-neighbor isolation in multi-tenant AI clouds, you need either per-tenant TC mapping (hard; limited TCs available) or per-tenant rate limiting at the VTEP ingress (common; use the NOS's ingress policer per VRF).
- **The PFC storm blast radius is the underlay, not the overlay.** A PFC storm takes out TC3 for every tenant.

This is why `mod-110` positions EVPN-VXLAN as the *multi-tenancy* primitive but not the *multi-tenant isolation* primitive — the latter requires per-tenant queueing, which is Chapter 10's topic.

## The per-tenant VNI numbering convention

Pick a numbering scheme and commit to it. A common one:

- **L2 VNIs** — one per tenant VLAN. Format `2<tenant_id><vlan>` (e.g., tenant 0001 VLAN 101 → VNI 20101).
- **L3 VNIs** — one per tenant VRF. Format `3<tenant_id>00` (tenant 0001 → VNI 30100).
- **Route-target numbering** — `1:<vni>` for both import and export, same per tenant.

Document this before you build. Multi-vendor fabrics hate numbering collisions; a numbered scheme prevents them.

## Cross-site / multi-pod EVPN

Large AI builds span multiple pods or even multiple data centers. EVPN supports this via:

- **DCI (Data Center Interconnect) with EVPN-VXLAN over an MPLS or SR-MPLS underlay** — the classic service-provider pattern. Rare in AI fabrics (DC-local training is the norm).
- **Inter-DC with Type 5 only** — each DC runs its own EVPN domain; Type 5 prefixes are stitched at a gateway. Simpler.

For AI-specific fabrics, the usual pattern is **single-pod EVPN with Type 2 + Type 5**; inter-pod traffic rides on top of a classic BGP backbone and is tenant-aware via VRFs at the pod edge. See the exercise 06 for the design walk.

## Common pitfalls

- **Inner DSCP not preserved** — silent loss of lossless. Verify.
- **Inner ECN not preserved on decap** — DCQCN never converges. Verify.
- **MTU mismatch underlay vs. overlay** — fragmentation breaks ICRC. Underlay must be jumbo.
- **ARP suppression misconfigured** — EVPN Type 2 carries both MAC and IP; a proxy-ARP implementation at the VTEP suppresses ARP on the wire. If misconfigured, you get silent loss of ARP resolution. Enable `arp-nd-suppress` consistently on all VTEPs for a given VNI, or don't enable it anywhere.
- **BGP timers too aggressive** — EVPN RIBs can be very large; default BGP hold timers are fine for typical AI fabrics but may need bumping for mega-pods.
- **VXLAN decap ACLs** — on some switches, ACLs do not apply to decapsulated frames by default; this breaks security policies that assume ACLs filter all traffic. Verify.
- **Multicast (BUM traffic) strategy** — most AI VTEPs use ingress replication (Type 3) for BUM; some advanced builds use multicast underlay (requires PIM). Start with ingress replication; migrate only if you have a specific scaling problem.

## When not to deploy EVPN-VXLAN

- **Single-tenant training fabric.** If the fabric serves one organisation's training workload, EVPN-VXLAN adds operational complexity without isolation benefit. Run the physical fabric with a flat IP underlay. Meta's publicly disclosed training fabric does not emphasise multi-tenancy; most of the complexity of this chapter is unnecessary there.
- **Small pods (<256 hosts).** The operational overhead of EVPN is similar for a 16-leaf pod as for a 128-leaf pod. Scale pays off; small builds often don't.
- **When IB is an option.** On an IB fabric, pKey + SL isolation (`mod-103` Chapter 5) gives you multi-tenancy with less control-plane complexity. The trade-off is covered in Chapter 8.

## Summary

- **EVPN-VXLAN is the standard multi-tenant overlay** on AI RoCE Ethernet fabrics. VXLAN carries tenant frames in VNIs; EVPN is the BGP control plane that advertises tenant MACs (Type 2) and prefixes (Type 5).
- The two invariants the VTEP **must** preserve for RoCE: **inner DSCP → outer DSCP** (so PFC/ECN apply) and **outer-CE → inner-CE on decap** (RFC 6040 normal mode, so DCQCN converges).
- EVPN gives **logical** tenant isolation. **Physical queueing (PFC/TC3) is shared**; noisy-neighbor isolation is not solved here (see `mod-110`).
- Underlay MTU must be jumbo (9216 B); VXLAN overhead is 50 B; RoCE jumbo with IB MTU 4096 fits comfortably.
- Symmetric IRB with Type 2 + Type 5 (RFC 9135) is the default multi-subnet AI tenant pattern.
- Common bugs: DSCP not copied, ECN not propagated on decap, MTU mismatch, aggressive BGP timers. Verify each at build time.
- For single-tenant training fabrics or small pods, EVPN-VXLAN is often not worth the complexity. Pick multi-tenancy deliberately.

Chapter 7 looks at the next-generation direction the industry is moving: **Ultra Ethernet Transport (UET)**, where the limitations of ECN-plus-PFC and static ECMP are addressed in the protocol itself.
