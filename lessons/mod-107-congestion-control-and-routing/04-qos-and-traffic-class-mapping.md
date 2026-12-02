# QoS and Traffic-Class Mapping for AI Pods

A production AI pod carries four kinds of traffic on the same (or closely related) fabric:

1. **Compute** — RoCE / IB for collective communication (AllReduce, AllGather, ReduceScatter).
2. **Storage** — NFS/RDMA, parallel file-system traffic (GPFS, Lustre, WekaIO, VAST), object storage.
3. **Control** — CNPs, BGP, LLDP, OpenSM subnet administration, DCBX, keepalives.
4. **Management** — SSH, Ansible, Prometheus exporters, syslog, container-registry pulls.

If you let them share the fabric without a class policy, the loudest one preempts the others — storage bursts starve a collective, CNPs are held behind elephant data flows, management SSH to a leaf becomes unavailable at the exact moment you most need it. **Quality of Service (QoS) and traffic-class mapping is the mechanism that keeps the classes from eating each other.**

The role's specific competency is translating a traffic-class *policy* into:

- The per-packet 802.1p / DSCP / IB Service Level (SL) marking the host and NIC produce.
- The switch-side mapping from that marking into a Traffic Class / egress queue.
- The ETS or SL-to-VL bandwidth allocation per class.
- The per-class ECN / PFC / WRED config matched to class semantics (lossless vs. lossy, strict-priority vs. DWRR).

This chapter is the recipe for doing that on both InfiniBand (PCP / SL / VL) and Ethernet (PCP / DSCP / TC), as a coherent policy, with the explicit aim of **isolating control, storage, management, and compute traffic cleanly on a shared fabric.**

Primary references:

- IEEE 802.1Q (VLANs + priorities) and 802.1Qaz (ETS + DCBX) — [standards.ieee.org/standard/802_1Q-2022](https://standards.ieee.org/standard/802_1Q-2022.html).
- IEEE 802.1Qbb (PFC) — [standards.ieee.org/standard/802_1Qbb-2011](https://standards.ieee.org/standard/802_1Qbb-2011.html).
- IETF RFC 2474, *Definition of the Differentiated Services Field (DS Field) in the IPv4 and IPv6 Headers* (DSCP) — [rfc-editor.org/rfc/rfc2474](https://www.rfc-editor.org/rfc/rfc2474).
- IETF RFC 4594, *Configuration Guidelines for DiffServ Service Classes* — [rfc-editor.org/rfc/rfc4594](https://www.rfc-editor.org/rfc/rfc4594). The DSCP-class vocabulary.
- InfiniBand Architecture Specification Volume 1, Chapter 7 (Flow Control) and Chapter 11 (Service Level to Virtual Lane Mapping) — [infinibandta.org](https://www.infinibandta.org/).
- NVIDIA *RoCE Configuration Guide* — [enterprise-support.nvidia.com](https://enterprise-support.nvidia.com/s/article/roce-configuration).
- Microsoft Azure *Lossless RDMA Networks* operational experience — Guo et al., SIGCOMM 2016, [doi.org/10.1145/2934872.2934908](https://doi.org/10.1145/2934872.2934908). The DSCP table every subsequent operator cites.

## The marking vocabularies

Three marking systems exist. You must speak all three, and translate between them.

| Marking | Field | Range | Scope | Who sets it |
|---|---|---|---|---|
| **802.1p PCP** | 3 bits in 802.1Q VLAN tag | 0–7 | L2 Ethernet frame | NIC egress or switch |
| **DSCP** | 6 bits in IPv4 TOS / IPv6 Traffic Class | 0–63 | L3 IP header | Application, socket option, NIC |
| **IB Service Level (SL)** | 4 bits in LRH (Local Route Header) | 0–15 | IB packet | IB application / HCA |

### Why three

- **PCP (L2)**: survives inside a single L2 broadcast domain. Lost on L3 routing unless the switch explicitly copies PCP to PCP on egress (and the egress-side is VLAN-tagged).
- **DSCP (L3)**: survives across routed hops. The canonical marking for an Ethernet fabric that crosses more than one L2 domain. Required for RoCE on a leaf-spine fabric that is BGP-routed.
- **SL (IB)**: the IB equivalent. Maps to Virtual Lanes (VLs) on each link, which are the per-link independent queues that give IB its lossless + multi-class behaviour. SL-to-VL mapping is per-link, configured by the Subnet Manager.

The three mappings must be consistent: the host sets DSCP at socket level, the NIC derives PCP from DSCP (or vice versa) at egress, and every switch on the path maps PCP or DSCP to a TC. If the three disagree, traffic lands in the wrong class and the whole policy is a fiction.

## The canonical AI-pod traffic-class policy

Four classes, deliberately kept small. More classes than this and the policy becomes impossible to reason about at 2 AM.

| Class | Traffic | PCP (L2) | DSCP (L3) | IB SL | TC / Queue | ETS (Ethernet) | VL (IB) |
|---|---|---|---|---|---|---|---|
| **Compute** | RoCE / IB data | 3 | 26 (AF31) | 1 | TC3 | 85% DWRR, lossless | VL1 (lossless credit) |
| **Storage** | NFSoRDMA, GPFS, Lustre, etc. | 1 | 10 (AF11) | 2 | TC1 | 10% DWRR, lossy | VL2 |
| **Control** | CNP, BGP, LLDP, SM traffic, DCBX | 6 or 7 | 48 (CS6) | 0 | TC7 | **strict priority** | VL0 (special) |
| **Management** | SSH, syslog, monitoring | 0 | 0 (BE) | 3 | TC0 | 5% DWRR, lossy | VL3 |

This is the *starting* policy for an AI RoCE pod. Deviate only with documented reason.

### Where these numbers come from

- **DSCP 26 (AF31)** for RoCE data — the Microsoft reference from Guo et al., SIGCOMM 2016, picked because AF3x is the "elastic priority" class in RFC 4594 that is defined for "bulk data with signalling."
- **DSCP 48 (CS6)** for CNPs — follows the "network control" convention of RFC 4594. Many deployments use CS7 (DSCP 56) for CNPs on fabrics where CS6 is already taken by BGP; the key constraint is that CNP has a dedicated DSCP that *no other class uses*, and that DSCP maps to strict priority at every hop.
- **PCP 3 for data** — matches the long-standing IEEE 802.1 recommendation for "lossless storage" (originally FCoE's class). Preserved on RoCE because the switch ASICs' lossless-PG state machines are keyed on this priority historically.
- **PCP 6 or 7 for CNP/control** — the two IEEE 802.1 priorities reserved for network control; CNPs ride here because they need strict priority and absolute preemption of data.
- **IB SL mappings** — chosen so SL 1 (compute) maps to VL 1 (the primary lossless credit-flow VL after VL0/SM traffic), SL 0 (control) maps to VL 0 (the SM VL), SL 2 (storage) and SL 3 (management) map to additional VLs. IB's VL arbitration table in the SM is what then enforces bandwidth.

### The per-class semantics, explained

- **Compute (TC3 / SL 1, DSCP 26).** Lossless. PFC enabled. ECN-marked by switch. DCQCN at NIC. Highest bandwidth share after control. This is where almost all the fabric's bytes live.
- **Storage (TC1 / SL 2, DSCP 10).** Lossy. PFC *not* enabled (storage traffic tolerates loss because NFSoRDMA / GPFS-RDMA do their own retries at the application layer and are resilient to occasional drops; forcing lossless on storage expands PFC's blast radius for no benefit). DWRR share small (10%) so a storage burst cannot starve compute. Important: **storage can still *go fast*** within its DWRR share — DWRR allocates minimums, not maximums. When compute is idle, storage can use the full link.
- **Control (TC7 / SL 0, DSCP 48).** Strict priority. Tiny volume (CNPs are 64 B; BGP keepalives are rare). Latency-critical: a CNP delayed by 100 μs is 100 μs of extra queue growth at the sender. Must preempt everything. Lossless *or* lossy depending on the specific sub-class (CNPs are lossy because they are rate-limited and re-arrivable; BGP is lossy because TCP handles it).
- **Management (TC0 / SL 3, DSCP 0).** Best effort. Small DWRR share. The reason this class exists at all: management SSH during a congestion storm. If management shares a class with storage, a storage burst can starve your terminal. Give it a tiny guaranteed share and move on.

### The three classes you deliberately don't have

- **"Tenant priority" classes.** In a multi-tenant AI pod, isolate tenants at the *VLAN / VRF / VXLAN* layer, not the TC layer. TC is a fabric-wide resource; tenant isolation is a routing concern. See `mod-110`.
- **Backup / replication class.** Folded into storage. Separate class only if volume and bursts justify it.
- **Elephant / mice separation at the DSCP level.** The temptation to give small latency-sensitive flows their own DSCP is strong. The reality is that identifying elephant flows at marking time is hard; the robust thing is one data class, and use the L7 or application-level information to shape within it if needed.

## Ethernet implementation

### Host side: setting DSCP

The sender application marks DSCP via a socket option (`IP_TOS` on IPv4, `IPV6_TCLASS` on IPv6), or the NIC rewrites egress DSCP via a static per-QP policy.

For RoCE on ConnectX, the RoCE QP's DSCP is configured in the QP context:

```bash
# Set DSCP to 26 for all RoCE QPs on this device
cma_roce_tos -d mlx5_0 -t 104   # 104 in TOS field = DSCP 26 (DSCP is upper 6 bits)
```

The `tos` value is the full 8-bit DS field value; DSCP 26 << 2 = 104.

To verify:

```bash
cma_roce_tos -d mlx5_0
# Should return "RoCE TOS Default is 104"
```

For CNPs, the receiver NIC's notification-point parameter sets the CNP DSCP:

```bash
echo 48 > /sys/class/net/enp1s0f0/ecn/roce_np/cnp_dscp
```

### Host side: DSCP → PCP → TC inside the NIC

The NIC must then map DSCP (what the socket set) to PCP (what the NIC puts in the 802.1Q tag on egress) and to the internal TC (which drives PFC enable, buffer selection, and QoS):

```bash
# Map DSCP 26 to priority 3 (TC3)
mlnx_qos -i enp1s0f0 --dscp2prio set,26,3

# Enable PFC on priority 3 (RoCE data) only
mlnx_qos -i enp1s0f0 --pfc 0,0,0,1,0,0,0,0

# Trust DSCP (not PCP) on ingress
mlnx_qos -i enp1s0f0 --trust dscp

# Verify
mlnx_qos -i enp1s0f0
```

Verification critically checks that:
- `priority` for DSCP 26 maps to 3.
- `prio_tc` for priority 3 is 3 (priority → TC identity on 8-TC NICs).
- `pfc` row shows `1` only on prio 3.
- `trust` is `dscp`.

Classic silent-failure: `trust pcp` leaves DSCP marking ignored by the NIC, and RoCE data lands in TC 0 regardless of what the socket layer set. The fabric then marks TC3 but no traffic uses it.

### Switch side: DSCP → TC

Each NOS has its own way of spelling "map DSCP 26 to TC3 and enable PFC on it." Examples:

**SONiC** (`config_db.json`):

```json
"DSCP_TO_TC_MAP": {
  "AI_DSCP_TC_MAP": {
    "10": "1",
    "26": "3",
    "48": "7"
  }
},
"TC_TO_QUEUE_MAP": {
  "AI_TC_QUEUE_MAP": {
    "0": "0",
    "1": "1",
    "3": "3",
    "7": "7"
  }
},
"TC_TO_PRIORITY_GROUP_MAP": {
  "AI_TC_PG_MAP": {
    "3": "3"
  }
}
```

**Cumulus Linux / NVOS**:

```
nv set qos egress-scheduler strict-priority tc 7
nv set qos egress-scheduler weighted-round-robin tc 3 weight 85
nv set qos egress-scheduler weighted-round-robin tc 1 weight 10
nv set qos egress-scheduler weighted-round-robin tc 0 weight 5
nv set qos congestion-control ecn tc 3 min-threshold 150000 max-threshold 1500000 probability 5
nv set qos switch-priority-flow-control tc 3
nv set qos pool shared buffer-profile roce-ai
nv config apply
```

**Arista EOS**:

```
qos tx-queue 3 bandwidth percent 85
qos tx-queue 7 priority strict
qos map dscp 26 to traffic-class 3
qos map dscp 48 to traffic-class 7
qos map dscp 10 to traffic-class 1
priority-flow-control enabled interface Ethernet1-32
priority-flow-control priority 3 lossless
```

Chapter 3 of `mod-104` has the full NOS-by-NOS table. This chapter's point: the policy above (four classes, canonical DSCP values, strict + DWRR + lossless + lossy mix) is the one you implement; the *syntax* is per-NOS.

### ETS on the switch — the bandwidth-share plumbing

Enhanced Transmission Selection is 802.1Qaz's bandwidth-allocation half of DCB. It assigns a *minimum guaranteed bandwidth share* to each TC under contention. Under the policy above:

| TC | Share | Mode |
|---|---|---|
| TC0 (management) | 5% | DWRR |
| TC1 (storage) | 10% | DWRR |
| TC3 (compute RoCE) | 85% | DWRR |
| TC7 (control + CNP) | n/a | Strict priority |

The TC7 strict-priority treatment means TC7 traffic gets the port before any DWRR is computed. On a link with sustained TC7 traffic ≥ the link rate, the DWRR classes starve — but this condition is unreachable in practice because TC7 volumes are tiny. CNP is 64 B per emission, rate-limited to one every 4 μs per QP; even a thousand concurrent QPs' worth is kilobytes per second per link.

### DCBX

The 802.1Qaz Dynamic Capability Exchange (DCBX) is the LLDP sub-protocol that lets a NIC and switch advertise their PFC and ETS configurations to each other. On an AI fabric, the operational mode is **non-willing on both sides with static configs**, and DCBX is used *only* for consistency monitoring. Willing mode (auto-apply from peer) creates silent propagation failures.

```bash
# Switch side (Cumulus)
nv set interface swp1 qos lldp dcbx-enabled true
nv set interface swp1 qos lldp dcbx-willing-pfc false
nv set interface swp1 qos lldp dcbx-willing-ets false
```

```bash
# NIC side
lldptool -T -i enp1s0f0 -V PFC enableTx=yes willing=no
lldptool -T -i enp1s0f0 -V ETS-CFG enableTx=yes willing=no
```

Monitor `lldptool -i enp1s0f0 -t -V PFC` to confirm the NIC-advertised and switch-advertised PFC configurations agree on priority 3.

## InfiniBand implementation

### PCP → SL → VL

On InfiniBand, 802.1p PCP does not exist in the IB header — instead, the Local Route Header (LRH) carries a 4-bit SL field. The sender sets SL at QP-creation time; the Subnet Manager configures each link's SL-to-VL mapping; each VL is an independent credit-flow queue on each port.

The canonical mapping, matching the Ethernet policy above:

| Traffic | SL | VL | Treatment |
|---|---|---|---|
| Compute RoCE / IB | 1 | 1 | DWRR weight high, lossless |
| Storage | 2 | 2 | DWRR weight medium, lossless (IB VLs are credit-flow, so lossless is implicit) |
| Control (SM, keepalives) | 0 | 0 | Strict priority on VL 0 |
| Management | 3 | 3 | DWRR weight low |

### Configuring SL → VL in OpenSM

OpenSM assigns SL-to-VL mappings via QoS policy files or via the `partition.conf` + `qos-policy` file. Example:

```
# /etc/opensm/qos-policy.conf
qos-ulps
{
    default                        : 0, 1    # unspecified ULPs → VL 1
    any, tcp, sport 22            : 3        # SSH → VL 3
    nfs                           : 2        # NFS over RDMA → VL 2
    any, udp, sport 4791          : 1        # RoCEv2 UDP port → VL 1 (compute)
}
qos-levels
{
    name: compute
    sl: 1
}
```

And the SL-to-VL mapping table (per switch port) is set via `-Q` arguments to opensm or pushed via UFM; see the `opensm.conf` `qos_sl2vl` parameter.

### VL arbitration

On IB, bandwidth between VLs on a single port is controlled by the **VL arbitration table** (Volume 1 Chapter 7). Two sets of weights:

- **High-priority table**: VLs that should always be serviced first (SM traffic, CNPs if present).
- **Low-priority table**: weighted round-robin among the rest.

Each VL gets a 4-bit weight (0–15). Configured per switch port via OpenSM:

```
# opensm.conf
qos_high_limit     : 4          # how many high-priority packets before switching
qos_vlarb_high_0   : 0:4,1:4    # high prio: VL0 and VL1 each get weight 4
qos_vlarb_low_0    : 1:10,2:4,3:1,4:0,5:0,6:0,7:0  # low: VL1 85%, VL2 10%, VL3 5%
```

The arithmetic matches the Ethernet ETS DWRR shares above (85/10/5 roughly).

### IB CNPs?

On IB, the equivalent of a CNP is less commonly surfaced because IB's native link-layer credit-flow + per-VL SL-arbitration keeps queues shallow. IB ECN / IB-CC exists (IBTA Annex A17 / Volume 1 chapter on explicit congestion notification) and is used on some newer fabrics; it uses SL/VL already so no additional priority mapping is needed.

## The end-to-end walk of a RoCE write

To make the mappings concrete, here is the per-hop state for a single RoCE WRITE from a compute flow:

```
1. Socket:            sockopt IP_TOS = 104 (DSCP 26)
2. NIC egress:        DSCP 26 observed; NIC consults dscp2prio → priority 3;
                      frame egress tagged with PCP 3; internal TC3;
                      PFC-enabled on TC3 → use lossless pool
3. Leaf ingress:      TC3 decoded from PCP 3 (if PCP-trusted) or from DSCP 26
                      (if DSCP-trusted — preferred for RoCE); lossless PG3 ingress
4. Leaf egress:       TC3 → queue 3 → DWRR 85% share; WRED ECN-mark if queue > Kmin;
                      PFC XOFF if ingress-PG-3 > XOFF
5. Spine ingress:     same mapping, lossless PG3 ingress
6. Spine egress:      same as (4)
7. Leaf ingress at destination:  same
8. Destination NIC:   Priority 3 → TC3 → verbs receive path → application
```

If any link on this path has a different PCP↔TC mapping, the packet silently drops out of the lossless class. **Consistency across every hop is the policy's correctness condition.**

## Validating the mapping end-to-end

Before signoff, the mapping must be observable at every hop. The validation protocol:

1. **Dump the DSCP/PCP/TC maps on every switch:**
   ```
   # SONiC
   sudo show qos dscp-to-tc-map
   sudo show qos tc-to-queue-map
   sudo show qos pfc-asym
   # Cumulus
   nv show qos
   # EOS
   show qos interface Ethernet1 | section Traffic-class
   ```
   Confirm identical mappings on every switch in the fabric.

2. **Send test traffic marked at a known DSCP and inspect:**
   ```bash
   # DSCP 26 (RoCE data) test
   iperf3 -c <peer> -S 0x68      # 0x68 = DSCP 26 << 2
   # On the receiver side's switch, check TC3 counters
   nv show interface swp1 counters qos-tc
   ```
   TC3's byte counter should increment; TC0's should not.

3. **Validate PFC is per-priority:**
   ```bash
   # Deliberately overload TC3 only
   nccl-tests/build/all_reduce_perf -b 1G -e 1G -g 8 -c 0 -n 100 -w 10
   # In parallel, monitor
   watch -n 1 'nv show interface swp1 counters pfc'
   ```
   `tx_prio3` PFC counters should appear under load; `tx_prio0`, `tx_prio6`, `tx_prio7` should stay zero.

4. **Validate CNP does not share a class with data:**
   ```bash
   # In parallel with the above, check the receiver's CNP counters
   ethtool -S enp1s0f0 | grep -E 'cnp|np_'
   # And the switch's TC7 queue counters — CNPs should go here
   ```
   `np_cnp_sent` nonzero; TC7 egress on the leaf should carry small (64 B) frames exclusively.

5. **Negative test — DSCP misclassification:**
   ```bash
   # Set a client to send RoCE at DSCP 0 (misconfigured)
   cma_roce_tos -d mlx5_0 -t 0
   # Observe: TC0 on the leaf grows under RoCE load; PFC does not fire
   # (because lossless is only on TC3); drops may appear on TC0 under congestion
   ```
   This validates the policy *fails safe* — a misconfigured host does not take down the pod; it just degrades its own traffic.

## Isolating the four classes under storm

The real test of the policy is what happens when one class misbehaves. Three scenarios to walk through on a staging pod:

1. **Storage burst at line rate.** A GPFS rebalance saturates the leaf uplink with TC1 traffic. Compute TC3's ETS DWRR share of 85% is enforced; `nccl-tests/all_reduce_perf` continues at >85% of line-rate busbw. Management SSH remains responsive (TC0's 5% share is small but real).

2. **Compute runaway**. A rogue training job emits 10× the normal CNP rate (misconfigured RoCE hosts in a loop). TC7 strict-priority absorbs them; data TC3 loses a few percent to CNP preemption but does not collapse. CNP rate-limit per QP (4 μs default) protects against pathological CNP floods.

3. **Management attack.** A monitoring agent accidentally generates a 10 Gb/s syslog stream over TCP from every host. TC0's 5% DWRR share caps it on the uplinks; compute TC3 is unaffected. The management plane itself degrades (its share is tiny), which is the correct trade — the alternative is compute degrading, which would stop training.

These three scenarios are the *reason* the policy exists. If you cannot defend them, the policy is incomplete.

## Multi-tenant considerations

Multi-tenant AI pods (two or more training tenants sharing a fabric; see `mod-110`) layer tenant isolation *on top of* this traffic-class policy. The pattern:

- Every tenant's compute traffic is still TC3 / SL 1 / DSCP 26. Tenant isolation is *within* TC3 via VLAN / VXLAN / VRF.
- The per-tenant bandwidth share within TC3 is managed by egress scheduling at the leaf uplinks (per-VLAN shaper or per-VXLAN VNI shaper, depending on the NOS).
- Storage and management share across tenants (usually — unless tenants have strict storage SLAs, in which case a per-tenant storage class may be needed, which adds a TC2 — avoid if possible).

The decoupling is important: traffic-class policy is **fabric-wide**, tenant isolation is **per-tenant overlays**. Trying to collapse them into a single policy produces unmanageable configs.

## The anti-patterns

1. **Too many classes.** Four is enough. A pod with ten TCs quickly runs out of switch ETS slots, has class-boundary bugs, and no human can reason about the policy under incident pressure.
2. **PFC on storage.** NFSoRDMA and GPFS-RDMA work fine without lossless. Enabling PFC on storage expands PFC's blast radius and gives you nothing in return; a PFC storm on storage will blockade compute via shared ingress buffers.
3. **CNP on the same class as data.** The CNP must preempt data; data on strict-priority is the *wrong* preemption direction. Keep them separated.
4. **Trust PCP on RoCE.** DSCP is what the socket layer sets; PCP is what the NIC derives. Trusting PCP breaks cases where the NIC's dscp2prio is misconfigured or the host emits untagged frames. **Trust DSCP on routed RoCE fabrics.**
5. **Different DSCP values per NOS.** One of the most common incident-chain causes. Standardise on the Microsoft reference (DSCP 26 for data, 48 for CNP) across every NOS in the fabric and codify it in your QoS config template.
6. **No per-TC byte counter dashboard.** If you cannot see per-TC traffic volumes, you cannot tell whether a class is being used; policy divergence is silent.
7. **DCBX in willing mode.** Willing mode means a misconfigured NIC can push bad config to the switch. Non-willing on both sides, static configs.

## What belongs here vs. elsewhere

- **This chapter:** the traffic-class policy — four classes, PCP/DSCP/SL mappings, ETS/VL arbitration, PFC-per-class decisions.
- **Chapter 2:** DCQCN tuning *within* the compute class (TC3). This chapter picks the class; Chapter 2 tunes the CC inside it.
- **Chapter 3:** adaptive routing (orthogonal; each TC is routed independently).
- **`mod-103` Chapter 5:** pkey + SL isolation on IB (tenant isolation, which layers on top).
- **`mod-104` Chapters 2 and 3:** the DCB mechanics and per-NOS syntax.
- **`mod-108`:** storage fabric specifics (the TC1 class).
- **`mod-109`:** per-TC counter dashboards and the SLI catalogue.
- **`mod-110`:** multi-tenant isolation that layers on this policy.

## Summary

- **Three marking vocabularies** — PCP (L2), DSCP (L3), SL (IB) — must be consistent at every hop.
- **Four classes, deliberately** — compute (TC3 / SL1 / DSCP 26, lossless, DWRR 85%), storage (TC1 / SL2 / DSCP 10, lossy, DWRR 10%), control + CNP (TC7 / SL0 / DSCP 48, strict priority), management (TC0 / SL3 / DSCP 0, DWRR 5%).
- **Compute RoCE is PFC-enabled on priority 3** only; storage is *not* PFC-enabled (NFSoRDMA / GPFS do application retries; forcing PFC expands blast radius for no benefit).
- **CNP has its own DSCP, PCP, and TC** — strict priority at every hop so it preempts data.
- **Trust DSCP, not PCP**, on routed RoCE fabrics. Preserves marking across L3 hops.
- **DCBX in non-willing mode on both sides**, with static per-side config; use DCBX for monitoring, not config propagation.
- **Validate end-to-end at every hop.** Dump the DSCP/PCP/TC maps on every switch and NIC; run a test flow at a known DSCP and verify the TC counter increments on the intended queue.
- **The three storm scenarios** — storage burst, compute CNP-flood, management runaway — are the correctness test of the policy.
- **Multi-tenant isolation** layers on top of the TC policy via VLAN / VXLAN / VRF, not by adding more TCs.
- **Document the mapping once** and codify it in every NOS's template. Every NOS speaks a different syntax; the policy is one.
