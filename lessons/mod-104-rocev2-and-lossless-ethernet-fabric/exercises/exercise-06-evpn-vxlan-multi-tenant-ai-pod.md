# exercise-06: EVPN-VXLAN Multi-Tenant AI Pod

**Estimated effort:** 3 hours

## Objective

Design — and, if possible, stand up in sim — a **three-tenant EVPN-VXLAN overlay** on a 4-leaf + 2-spine RoCE fabric. Produce the configuration for one leaf, the per-tenant VNI plan, and a verification playbook that proves the RoCE lossless property holds across the overlay.

The design does not have to be innovative. It has to be **correct**: inner DSCP preserved, inner ECN propagated on decap (RFC 6040), MTU budget accurate, and no accidental tenant cross-talk.

## Prerequisites

- Chapter 2 (DCB / PFC / ECN) and Chapter 6 (EVPN-VXLAN) of this module.
- RFC 7432 (EVPN), RFC 8365 (EVPN for VXLAN), RFC 9135 (EVPN IRB), RFC 6040 (ECN in tunnels). Keep all four in tabs.
- One NOS of your choice — SONiC, Cumulus, or EOS. The exercise does not require all three.
- Optional: a sim lab (Cumulus VX, SONiC-VM, cEOS-lab, or containerlab).

## Problem statement

Your organisation operates a shared AI pod serving three internal AI teams:

- **Tenant A** — pretraining, needs full 400 Gb/s per node, uses 10.10.0.0/16 for GPUs.
- **Tenant B** — fine-tuning, moderate load, uses 10.10.0.0/16 (yes, deliberately the same range as A).
- **Tenant C** — experimental serving, bursty, uses 10.20.0.0/16.

Fabric: 4 leaves × 2 spines, 400 Gb/s uplinks, 9216 B MTU, BGP-unnumbered underlay, Chapter 2's DCB policy applied on all transit interfaces. Each tenant has 16 hosts; A is on leaves 1 and 2, B is on leaves 2 and 3, C is on leaves 3 and 4.

Design the EVPN-VXLAN overlay.

## Requirements

Deliver one document (`evpn-vxlan-design.md`) plus a `config/` directory, structured as:

### 1. VNI and route-target plan

A table:

| Tenant | VRF name | L3 VNI | L2 VNI(s) | Route-Target (import/export) | VLAN(s) in tenant |

Explain the numbering scheme in 2–3 sentences. It must be deterministic (someone reading the numbers can derive the tenant).

### 2. Underlay sanity

A paragraph describing the underlay BGP topology (AS numbers for each leaf / spine, BGP-unnumbered interfaces, IPv4-over-IPv6 next-hop as per RFC 5549 / 8950), and confirming that **the underlay MTU (9216)** is large enough for a worst-case encapsulated RoCE jumbo (with the VXLAN 50 B overhead + room for a VLAN tag).

### 3. Leaf 2 configuration

The full config file for Leaf 2 (which serves hosts from both Tenant A and Tenant B). Must cover:

- Underlay (BGP-unnumbered sessions to each spine).
- Overlay EVPN enablement (L2VPN/EVPN address family).
- One L3 VRF per tenant with its L3 VNI.
- At least one L2 VNI per tenant with its symmetric IRB IP gateway.
- DCB policy (PFC on priority 3, ETS, WRED) copied from Chapter 2 / exercise-02.
- Inner-DSCP-to-outer-DSCP copy enabled on the VTEP.
- RFC 6040 "normal mode" ECN propagation on decap.

Place this in `config/leaf2.{cfg,json,yaml}`.

### 4. Verification playbook

A `verify.md` that lists the specific commands and expected outputs for:

- **BGP EVPN sessions established** — one command per NOS.
- **Type 2 route learned from the remote leaf for a specific tenant MAC** — one command.
- **Type 5 route learned for the tenant's remote subnet** — one command.
- **A live trace of a packet** (via `perftest` or `ibv_write_bw` across tenants) showing that:
  - The outer IP header carries DSCP 26 (NOT DSCP 0).
  - The inner IP header is unchanged from source.
  - When the outer is CE-marked at a spine, the inner is CE-marked on decap at the egress leaf.
- **A tenant isolation test** — attempt to ping / RDMA write between Tenant A and Tenant B hosts. Confirm it fails (no shared VRF route).
- **MTU test** — send a 9000 B frame; confirm end-to-end delivery without fragmentation.

### 5. Common pitfalls section

A short checklist (~200 words) of the five bugs you avoided and how. Reference Chapter 6's "Common pitfalls" section as the starting point.

## Starter guidance

- **Pick symmetric IRB with Type 2 + Type 5.** It's the right pattern for multi-subnet tenants.
- **Use the same route-target format for every tenant.** `1:<vni>` or `<ASN>:<vni>`. Document and stick to it.
- **Do not hand-write every leaf.** Build the config for Leaf 2 carefully, then Jinja-template it for Leaves 1, 3, 4. The templating is a stretch goal but useful.
- **Verify DSCP preservation early.** It is the single most common silent bug. On Cumulus, `nv show qos buffer-pool` and `nv show qos remark` help. On SONiC, verify the `TUNNEL_DECAP` and `TUNNEL_ENCAP` table entries. On EOS, inspect `show qos interfaces ... counters`.
- **Keep the verification playbook terse.** Every bullet is a shell/CLI command plus expected output; nothing extra.

## Acceptance criteria

You pass this exercise if your package meets **all** of:

- [ ] The VNI plan has deterministic numbering and covers L3 + at least one L2 VNI per tenant.
- [ ] The underlay MTU math is explicit and correct (9216 − 50 = 9166 ≥ 9000 inner + headers).
- [ ] Leaf 2's config is complete and compilable on the target NOS. Someone else can apply it.
- [ ] Inner DSCP → outer DSCP copy is explicitly configured, not assumed.
- [ ] RFC 6040 normal-mode ECN behaviour is explicitly configured or explicitly noted as the NOS default (with citation).
- [ ] The verification playbook has at least six distinct checks and each check has an expected output described (not just "verify this").
- [ ] The tenant isolation test is included and uses an actual ping / perftest / netcat command.
- [ ] You cite the four RFCs (7432, 8365, 9135, 6040) at least once each where relevant.

## Stretch goals

- **Templatise.** Produce a Jinja2 / Ansible template for all 4 leaves. 2 spines included. Run through the templating in your submission.
- **Per-tenant QoS.** Build an ingress policer per tenant VRF that limits Tenant B to 50% of the leaf uplink bandwidth. Validate.
- **ARP suppression.** Enable EVPN ARP-ND suppression consistently on all VTEPs for one of the VNIs, and confirm ARP resolution still works. Test what happens when a tenant VM's MAC changes.
- **Multi-pod stretch.** Describe (no config) how you'd extend this design to two pods with Type 5 stitching at the pod edge. Draw the topology and name the routing policy.
- **Observability.** Specify the three NetQ / gNMI queries you'd pin to a Grafana dashboard for tenant-aware fabric health.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-104/exercise-06/`:

- `evpn-vxlan-design.md` — the design document.
- `config/leaf2.*` — the full leaf config.
- `config/templates/` — if you did the templating stretch goal.
- `verify.md` — the verification playbook.
- `sources.md` — RFCs, NOS docs, access dates.
