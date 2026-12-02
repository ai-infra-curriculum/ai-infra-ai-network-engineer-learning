# Multi-Tenant Isolation — pKeys, VRFs + EVPN-VXLAN, and Per-Tenant QoS

Two training jobs on one fabric. Tenant A is a 512-GPU internal research team; tenant B is a paying external customer running their own model. The fabric was engineered for performance, not for separation, and the team is now told "customer B has to prove isolation before go-live." What are the actual knobs?

This chapter is the inventory of those knobs at the fabric layer. Three stack up:

1. **Partition keys (pKeys) on InfiniBand** — a 15-bit tag the Subnet Manager enforces on every port.
2. **VRFs on Ethernet + EVPN-VXLAN** — per-tenant routing instances encapsulated through a shared underlay (RFC 7432, RFC 8365).
3. **Per-tenant QoS classes** — the queue discipline that prevents one tenant from exhausting another's buffers on a shared physical fabric.

The three are independent and compose: an EVPN-VXLAN fabric with per-tenant VRFs still shares switch buffers, so without per-tenant QoS, tenant A can PFC-pause tenant B. An IB fabric with pKeys still shares VLs, so without per-pKey VL / SL mapping, tenant A's bursty collective can head-of-line-block tenant B's storage. The chapter is about seeing each layer separately *and* composing them correctly.

Primary references:

- IBTA, *InfiniBand Architecture Specification, Volume 1, Release 1.5* — Chapter 10 "Partitioning" — [infinibandta.org/ibta-specifications-download](https://www.infinibandta.org/ibta-specifications-download/).
- IETF RFC 7432, *BGP MPLS-Based Ethernet VPN* — [rfc-editor.org/rfc/rfc7432](https://www.rfc-editor.org/rfc/rfc7432).
- IETF RFC 8365, *A Network Virtualization Overlay Solution Using Ethernet VPN (EVPN)* — [rfc-editor.org/rfc/rfc8365](https://www.rfc-editor.org/rfc/rfc8365).
- IETF RFC 7348, *Virtual eXtensible Local Area Network (VXLAN)* — [rfc-editor.org/rfc/rfc7348](https://www.rfc-editor.org/rfc/rfc7348).
- IEEE 802.1Q-2022 — PFC / ETS / priority tagging — [standards.ieee.org/standard/802_1Q-2022](https://standards.ieee.org/standard/802_1Q-2022.html).

## The three isolation goals — stated precisely

Multi-tenant isolation on a shared fabric has three measurable goals; conflating them is the first mistake.

| Goal | What it means operationally | Primary control |
|---|---|---|
| **Confidentiality** | Tenant A cannot *read* tenant B's traffic. | Path isolation (pKey / VRF). On a shared physical link, link-layer encryption (MACsec, Chapter 1) if the segment is also untrusted. |
| **Reachability isolation** | Tenant A cannot *send* to tenant B's endpoints. | pKey membership rules / VRF routing policy. |
| **Resource isolation** | Tenant A cannot *starve* tenant B by consuming shared buffers / queues / credits. | Per-tenant QoS (TC classes, ETS weights, buffer reservations, shared-buffer admission control). |

The common failure: deploying path isolation (VRFs, pKeys) without resource isolation, then discovering under production load that tenant A's DCQCN runaway or NCCL burst drains a shared headroom pool and tenant B sees pause storms. Path isolation prevents reading and reaching; it does not prevent starving.

## InfiniBand partitioning: pKeys

### What a pKey is

A **partition key (pKey)** is a 15-bit value plus a 1-bit membership flag carried in every IB packet's BTH. The IB specification (Vol 1, Chapter 10) defines two membership types:

- **Full member** (`M=1`): can send to and receive from any other member of the partition.
- **Limited member** (`M=0`): can communicate only with full members, not with other limited members.

Every end-port is a member of pKey 0x7FFF, the *default* partition, as a full member, unless partitioning is explicitly enforced and the end-port is removed from it. A clean multi-tenant deployment removes the default partition from tenant hosts entirely.

The Subnet Manager (SM) owns the pKey table on every port. On a pKey-enforced fabric:

- Each end-port carries a **pKey table** populated by the SM (via SMP Set(PKeyTable)).
- Each HCA port has a hardware pKey check. Packets with a pKey the port is not a member of are dropped with `PKeyViolation` counted.
- Each switch port can also be configured for pKey enforcement — this matters because an unenforced switch port is a hole.

### The threat model pKeys close

- **Reachability isolation**: tenant A's QP cannot establish to tenant B's QP because the pKey check fails on both ends.
- **Partial confidentiality** (within the fabric trust boundary): tenant A cannot `ibv_post_send` to a GID in tenant B's partition — the HCA drops the packet. Tenant A also cannot passively observe tenant B's traffic because the switch forwards only to members of the egress port's pKey set.

What pKeys do *not* close:

- **Shared physical links.** Two pKeys on one switch port still share buffers; see QoS below.
- **Management-plane cross-tenant visibility.** The SM sees everything. UFM, performance counters, the fabric topology — none are partitioned by default. The `ai-infra-security` peer and this module's Chapter 3 pick up DPU-side separation of the management surface.
- **Cross-site pKey**. pKeys are a local IB-fabric construct. Spanning them across sites is a non-standard operation — usually via a router bridging IB subnets, at which point the model becomes pKey-on-site + something-else-between-sites.

### UFM / SM configuration shape

Partitions are typically declared in `partitions.conf` on the OpenSM host (or in the UFM UI):

```
# partitions.conf
Default=0x7fff, ipoib, mtu=5, defmember=limited:
    ALL;

tenantA=0x0a01, ipoib, mtu=5, defmember=full:
    0x0002c90200100001,  # host A1 GUID
    0x0002c90200100002;  # host A2 GUID

tenantB=0x0b01, ipoib, mtu=5, defmember=full:
    0x0002c90300200001,
    0x0002c90300200002;

StorageShared=0x0f01, ipoib, mtu=5, defmember=full:
    ALL;  # every host joins storage; storage access is not the partition that provides tenant isolation
```

Notes to carry into design review:

- `defmember=limited` on `Default=0x7fff` is a hardening posture — it stops a mis-provisioned host from reaching other defaults.
- Storage partition membership is a separate policy axis; most AI fabrics have one or two storage partitions that most tenants join, plus per-tenant partitions for compute.
- SHARP (in-network reduction) is **per-pKey**. SHARP trees are allocated within a partition. This means tenant A's reductions and tenant B's reductions use disjoint SHARP resources and cannot leak through the aggregator.
- `PKeyViolation` counter is a telemetry SLI you want in your `mod-109` catalogue.

### SL / VL mapping and QoS on IB

pKeys are *reachability*. Quality of service on IB is managed via **Service Levels** (SL, 4 bits) mapped to **Virtual Lanes** (VL, 4 bits), and SM-driven SL-to-VL tables and VL arbitration tables. A sound multi-tenant IB design:

- Allocates distinct SLs to distinct tenants (or distinct tenant classes).
- Maps SLs to VLs such that tenants cannot head-of-line-block each other through a shared VL.
- Sets VL arbitration weights so no one VL can starve another.

The pKey decides *whether* two ports can talk; the SL/VL plane decides *how fairly* the fabric treats their traffic. Both are necessary. The IBTA spec Vol 1 Chapter 9 covers SL/VL; `mod-103` and `mod-107` cover the engineering choices.

## Ethernet: VRFs + EVPN-VXLAN

On RoCE / Spectrum-X fabrics the analogous question is: how do you give each tenant its own routing / bridging domain without running a dedicated physical fabric per tenant? The industry answer is **EVPN-VXLAN with a VRF per tenant**.

### The pieces

- **VRF** (Virtual Routing and Forwarding) — a per-tenant L3 routing instance on each switch. Tenant A's prefixes, routes, and forwarding tables are disjoint from tenant B's.
- **VXLAN** (RFC 7348) — a 24-bit VNI (VXLAN Network Identifier) carried in a UDP-encapsulated overlay. Each VNI is a tenant bridge domain.
- **EVPN** (RFC 7432 + RFC 8365) — the BGP control plane that advertises MAC / IP reachability per VNI across the underlay. Route-targets map to VNIs; route-distinguishers keep prefixes disjoint in the BGP tables.
- **Underlay** — a classical IP fabric (eBGP unnumbered, OSPF, or iBGP RR) that provides reachability between VTEPs.

Each tenant gets:

- One or more VNIs (bridging + routing).
- A dedicated VRF on every switch that terminates the tenant's VTEPs.
- A route-target (and route-distinguisher) that keeps its routes from leaking into other tenants' BGP tables.

On modern AI-fabric NOSes (Cumulus, SONiC, NX-OS, Arista EOS, Cisco NX-OS, Juniper Junos) the config idiom looks approximately like:

```
# per-tenant VRF
vrf tenantA
  vni 10100
  route-distinguisher auto
  route-target import 10100:10100
  route-target export 10100:10100

# per-tenant SVI + L2 VNI
vlan 100
  vni 10100 l2

# VXLAN VTEP
interface vxlan0
  vxlan-src-ip 10.0.0.1
  vxlan-mac-learning off           # EVPN control-plane does learning, not data-plane
  bridge-access 10100

# EVPN control plane
router bgp 65000
  address-family l2vpn evpn
    advertise-vni 10100
    neighbor spine activate
```

### What EVPN-VXLAN + VRF closes

- **Reachability isolation**: tenant A's VRF has no routes to tenant B's prefixes. A host in tenant A cannot ARP, ping, or RDMA to a host in tenant B — the VTEP has no reachability.
- **L2 domain isolation**: broadcast / unknown-unicast / multicast in tenant A's VNI stays in tenant A; EVPN controls flooding.
- **MAC / IP mobility correctness**: EVPN handles VM / container mobility within a tenant without breaking the per-tenant routing instance.
- **Operational boundary**: tenant A's ARP storm or BUM flood is scoped to tenant A's VNI; the underlay carries it as unicast VXLAN frames and does not blast tenant B.

### What EVPN-VXLAN does *not* close on its own

- **Shared physical links**: the underlay carries both tenants' VXLAN-encapsulated frames. Without per-tenant QoS, a tenant A burst head-of-line-blocks tenant B's priority 3.
- **Shared buffer pools on the switch**: Spectrum-X / Tomahawk shared headroom is a per-switch resource. One tenant's PFC storm drains the headroom pool for all tenants on that leaf.
- **Flow-table and ACL exhaustion**: shared TCAM for per-VRF ACL/PBR is a shared resource; tenant A's ACL explosion degrades tenant B.
- **Control-plane isolation**: BGP sessions, EVPN RIB, CPU on the switch — still shared across tenants. Overload tenant A's VRF with 1M host routes and the switch's control plane slows for everyone.

The last point is the one most often missed: EVPN-VXLAN is a *data-plane* separation plus a *route-table* separation. It is not a *control-plane-cpu* separation. Chapter 3 picks this up by moving tenant-side control-plane work to a DPU — a different trust domain than the shared switch CPU.

### VXLAN MTU and performance notes

VXLAN adds 50 bytes to each frame (outer IPv4 + UDP + VXLAN header). This drives the same MTU headroom conversation MACsec did — the underlay MTU must be ≥ tenant MTU + 50 bytes, more if MACsec is also enabled on the underlay links. In AI-fabric practice:

| Component | Bytes added |
|---|---|
| VXLAN header | 8 |
| UDP header | 8 |
| Outer IPv4 (no options) | 20 |
| Outer Ethernet header (no VLAN) | 14 |
| MACsec SecTAG + ICV (if enabled) | 32 |
| **Total worst case** | **82** |

For a 9000-byte tenant MTU with both VXLAN and MACsec, the underlay physical MTU must be ≥ 9082. This is a hard constraint and a classic rollout failure.

### RoCEv2 specifics

RoCEv2 is a UDP-encapsulated transport. VXLAN encapsulates it a second time. Encapsulated RoCEv2 still has to find a lossless path on the underlay — meaning the underlay has to respect ECN (RFC 3168) and PFC (IEEE 802.1Qbb) on the DCB priority the inner RoCE is running on. ECN marking must be done on the outer header so the inner congestion-notification path still works; this is the EVPN-VXLAN "ECN-in-outer" discipline covered in your switch vendor's RoCE-over-VXLAN documentation.

## Per-tenant QoS: the resource-isolation layer

Path isolation (pKeys, VRFs) prevents tenants from reading or reaching each other. Only resource isolation prevents them from *starving* each other. On an AI fabric that is lossless by construction, starving is the actual dominant failure.

Four levers:

### 1. Traffic classes (TCs) — assignment

Map each tenant to one or more TCs. The simplest model is a single "compute" TC per tenant plus a shared "storage" TC; more sophisticated designs break it down per collective (AllReduce vs AllGather vs p2p) per tenant. The `mod-107` four-class policy is the baseline; multi-tenant adds a tenant axis on top.

The pitfall: eight 802.1p priorities and sixteen IB VLs mean you cannot allocate a full TC per tenant when tenant count exceeds ~5–6 (after accounting for storage, management, best-effort). Instead, you allocate TC *tiers* — gold / silver / bronze — and bind tenant SLAs to tiers.

### 2. ETS (Enhanced Transmission Selection, IEEE 802.1Qaz)

ETS allocates a *minimum bandwidth share* per TC when the TC-group is non-empty. Example on an 8-TC port: TC3 (tenant-A-compute) gets 40%, TC4 (tenant-B-compute) gets 40%, TC1 (storage) gets 15%, TC0 (best-effort) gets 5%. Under load with all classes offering, each gets at least its share. When a class is quiet, the others share its reservation.

ETS is the only lever that prevents a bursty tenant from consuming bandwidth another tenant was promised. Per-tenant SLAs that do not back onto ETS reservations are decorative.

### 3. Buffer / headroom reservations

On a Tomahawk / Trident / Spectrum ASIC, PFC headroom is a shared pool by default. Under heavy PFC storm, one tenant can drain the pool and cause PFC-watchdog-triggered pauses that visibly affect other tenants. Vendor-specific mitigations:

- **Per-TC headroom reservation.** Reserve a minimum headroom budget per TC so no single TC can drain the pool. Spectrum-SX "ingress buffer" config; Tomahawk "ingress service pool" config.
- **Per-port/per-TC PFC watchdog thresholds.** Trip faster on a runaway tenant so the watchdog quarantines that tenant's TC, not the whole priority on the port.
- **Per-tenant ECN thresholds (K_min / K_max / p_max).** If tenant A's workload is tuned for aggressive marking and tenant B's is not, differentiated ECN thresholds per TC are the control.

### 4. Policers at the ingress

An absolute cap on the bandwidth a tenant can offer the fabric. Classical rate limiters on the leaf switch's tenant-facing ports, or DPU-side policers if the tenant is DPU-fronted (Chapter 3). These are the control of last resort — they protect the fabric from a runaway tenant control plane.

### The failure mode you are actually defending against

The headline tenant-isolation failure is not "tenant B observed tenant A's traffic" (pKeys or VRFs block that). It is: "tenant A's hot collective overwhelmed a shared leaf's TC3 headroom; the PFC watchdog fired; tenant B's collective p99 doubled for two minutes." The defense is per-TC headroom reservations and ETS, not better path isolation. Every multi-tenant AI fabric incident you will read about turns on this axis.

## Putting the three layers together — the single-page policy

A production multi-tenant AI fabric ships three things in one policy document:

1. **Reachability policy.** pKey or VRF mapping, per tenant. Who can talk to whom.
2. **Priority policy.** SL/VL mapping or TC assignment, per tenant. Who runs on which class.
3. **Resource policy.** ETS reservations, headroom reservations, policer caps, per tenant / per TC.

The three must be *consistent*: if tenant A's compute TC is TC3, every leaf on the path has TC3 reserved; every HCA negotiates the mapping; the underlay (if EVPN-VXLAN) carries the outer DSCP that maps back to TC3 on the next hop. A design that is correct on one leaf and wrong on the next produces mysterious, intermittent, p99-visible pathologies that are expensive to debug.

Exercise 2 is the drill for this: prove path isolation (pKey + VRF), then prove resource isolation (ETS under contention), then prove the two compose under a combined load.

## Where this chapter sits

Chapter 1 secured the *wire* (MACsec). Chapter 2 separated the *tenants* on a shared wire (pKeys, VRFs, QoS). Chapter 3 gives each tenant a *trust boundary on the host side* — the DPU — so that even if a tenant's host is compromised, the fabric does not silently absorb the compromise. These are three orthogonal controls that must all be in place; none is a substitute for the others. Chapter 4 maps them to the SP 800-207 Zero Trust pillars; Chapter 5 maps them to the MITRE ATLAS techniques they defeat.

## Summary

- Multi-tenant fabric isolation has three measurable goals: confidentiality (A cannot read B), reachability isolation (A cannot send to B), and resource isolation (A cannot starve B).
- **pKeys** on InfiniBand provide reachability isolation via a 15-bit partition tag enforced at every port. `defmember=limited` on the default partition is a hardening posture; per-tenant pKeys plus a shared storage pKey is the typical allocation. SM-driven SL/VL plus VL arbitration is the companion QoS layer.
- **VRFs + EVPN-VXLAN** (RFC 7432, RFC 8365) provide reachability isolation and L2/L3 separation on Ethernet fabrics. VXLAN adds 50 bytes of overhead; with MACsec the headroom climbs to ~82 bytes — budget this in the underlay MTU.
- **Per-tenant QoS** is what prevents starvation on shared buffers: TC assignment, ETS reservations, per-TC headroom reservations, PFC watchdog per-class thresholds, ingress policers.
- Path isolation is necessary but not sufficient. Every multi-tenant AI-fabric incident worth studying is a *resource* failure on a correctly path-isolated fabric.
- A multi-tenant fabric ships one three-part policy — reachability, priority, resource — consistent end-to-end across every leaf, spine, and HCA. Chapter 3 extends the policy onto the host via the DPU trust boundary.
