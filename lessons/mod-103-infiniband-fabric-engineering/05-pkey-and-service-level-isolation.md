# Partition Keys and Service Levels — Multi-Tenant Isolation on InfiniBand

A multi-tenant AI cluster runs multiple training jobs — often for different customers, teams, or tiers of service — on one physical InfiniBand fabric. Isolation is not optional. Tenant A's traffic must not see, inject into, or starve tenant B's; a tenant's job on pKey X must not be able to reach another tenant's job on pKey Y. InfiniBand has native primitives for this — **partition keys (pKeys)** at the transport layer and **service levels (SLs)** at the QoS layer — and the IBTA specifies how they are enforced. This chapter is the full engineering picture.

If your fabric is single-tenant (one customer, one training job class) you can run with the defaults and move on. If it is anything else, this chapter is the module's most operationally consequential one.

## Motivation: isolation that is both correct and fast

The hard constraint: isolation that costs performance is isolation nobody uses. Enterprises on VXLAN have learned this — VNI-per-tenant works but encapsulation overhead scales linearly with tenants. InfiniBand's answer is different: pKeys are a **stateless 16-bit filter** enforced at hardware ingress on every HCA and switch port, with no per-packet encapsulation and no per-flow table lookups beyond a membership check.

Three implications:

1. **pKeys cost nothing on the data plane.** The HCA's membership check is a constant-time operation. You can give every tenant its own pKey without perf penalty.
2. **pKey enforcement is centrally administered.** The SM pushes the per-port pKey table on every topology change and partition update. There is no distributed consensus — no VTEP, no BUM flooding.
3. **The model requires discipline.** A pKey is a 16-bit integer; there is no built-in "tenant identity" string; mapping pKey → tenant is your directory's job. Lose the map, lose the isolation audit trail.

A fabric that does pKey isolation right can run 50 training tenants at line rate. A fabric that does it wrong leaks traffic or drops legitimate traffic in equal measure.

## The pKey, from the spec down

Per IBTA Volume 1 Section 3.9 and Section 10.9:

- A **pKey** is a 16-bit value, carried in the **Base Transport Header (BTH)** of every IB data packet.
- The high bit (bit 15, the **"full membership" bit**) distinguishes **full** members (can send and receive) from **limited/partial** members (can send/receive to full members only, not to other limited members). In practice full membership is the norm; the limited/full distinction is used only for specific hub-and-spoke topologies like the IB default partition shared between management and compute.
- The low 15 bits are the **partition number**.
- Each HCA port maintains a **pKey table** of up to 128 entries (implementation-dependent — ConnectX-7 supports 128). The SM pushes this table via a `SubnSet(P_KeyTable)` SMP.
- A QP is created with a **pKey index** (an index into the port's pKey table, not the pKey value directly). All packets sent by that QP carry the indexed pKey.

### Two default pKeys

Every IB fabric reserves two pKeys:

- **0xFFFF** — the full default partition. Every port is a full member unless explicitly removed. This is the fabric-management partition.
- **0x7FFF** — the limited default partition. Every port can be a limited member for discovery / bring-up.

In a single-tenant cluster everything runs on 0xFFFF and you never touch pKeys. In a multi-tenant cluster you create one or more tenant-specific pKeys and remove 0xFFFF from the tenant's ports.

### Scope of a pKey

A pKey has no implicit topology — it is not a VLAN with a broadcast domain. It is a filter on *which QPs can communicate with which QPs*. A QP on pKey 0x0A01 can send to a QP on pKey 0x0A01 on any port that is a member of 0x0A01; it cannot send to a QP on pKey 0x0A02.

## Enforcement — the two-layer model

The IBTA defines pKey enforcement at two points:

### At the HCA (always, by the ASIC)

Every send-side HCA checks that the outgoing packet's pKey is in the sending port's pKey table before transmitting. This is a hard check in silicon; a QP configured with a pKey index that is not in the table cannot transmit. On the receive side, the HCA also drops packets whose pKey is not in its table.

HCA-side enforcement is *always on*. There is no knob. It is "the first line of defence" and depends on the SM having pushed the correct pKey table to every port.

### At the switch (configurable, via the SM)

The second line of defence is at the switch. When `part_enforce` is set to `both` (OpenSM) or equivalent in UFM, every switch port *also* checks the pKey against the port's pKey table. A packet arriving on a port whose table does not include the packet's pKey is dropped at the switch.

Operationally, `part_enforce both` is the production setting. It protects against:

- A compromised HCA firmware that would otherwise ignore the HCA check.
- A misconfigured QP that tries to send on a pKey its port has access to but the destination port does not.
- A tenant that tries to spoof a different pKey.

Three modes:

- **`part_enforce no`** — no switch-side check. Only HCA enforcement. Not acceptable for production multi-tenant.
- **`part_enforce in`** — switch checks ingress only.
- **`part_enforce out`** — switch checks egress only.
- **`part_enforce both`** — the default production setting.

### Limitations

- pKey enforcement does not prevent a side-channel observation — a tenant *can see* congestion-induced effects of another tenant's traffic sharing the same physical link. Full performance isolation also requires SL/VL separation (below).
- pKey enforcement protects *membership*, not *identity*. If two tenants are both full members of the same pKey — a configuration mistake — the fabric treats them as one tenant. Your directory must own the pKey → tenant mapping.
- **Multicast in pKey'd fabrics requires joining the multicast group with the right pKey.** IPoIB broadcast, SHARP trees, and any custom multicast are all pKey-scoped.

## Defining partitions — the SM's partitions.conf

OpenSM reads `/etc/opensm/partitions.conf`. UFM exposes the equivalent via its policy API / UI. The syntax for both follows the same model.

Minimal single-tenant file:

```ini
# Default partition — all ports, full members
Default=0xFFFF, ipoib, defmember=full : ALL ;
```

Multi-tenant example — three tenants, one per pKey, one shared storage partition:

```ini
# Management / default — limited by default; full on management hosts only
Default=0x7FFF, ipoib, defmember=limited :
    ALL, SELF=full,
    0x0002c90300aa0000=full, 0x0002c90300aa0001=full ;

# Tenant A compute — pKey 0x0A01
PartA=0x0A01, ipoib, rate=7, mtu=5, defmember=full :
    0x0002c90300a10000, 0x0002c90300a10001, 0x0002c90300a10002, 0x0002c90300a10003 ;

# Tenant B compute — pKey 0x0A02
PartB=0x0A02, ipoib, rate=7, mtu=5, defmember=full :
    0x0002c90300a20000, 0x0002c90300a20001, 0x0002c90300a20002, 0x0002c90300a20003 ;

# Tenant C compute — pKey 0x0A03
PartC=0x0A03, ipoib, rate=7, mtu=5, defmember=full :
    0x0002c90300a30000, 0x0002c90300a30001, 0x0002c90300a30002 ;

# Shared storage partition — every tenant's HCA, limited; storage nodes full
Storage=0x0B01, ipoib, rate=7, mtu=5, defmember=limited :
    ALL=limited, 0x0002c90300ab0000=full, 0x0002c90300ab0001=full ;
```

Key syntactic knobs:

- **GUIDs** — ports are named by their 64-bit Node GUIDs (visible in `ibstat`). Not LIDs — LIDs change when the SM re-assigns.
- **`defmember=full` vs. `limited`** — default membership status for ports listed.
- **`rate=` / `mtu=`** — enforce the IB rate and MTU for this partition. `rate=7` means 4x FDR+ (56 Gb/s); use `rate=7`+ for modern fabrics. `mtu=5` means 4096 bytes.
- **`ipoib`** — enable IPoIB subnet access on this pKey, with a corresponding multicast group.

After editing, reload:

```bash
# OpenSM
kill -HUP $(pidof opensm)       # re-read without restart
# UFM
ufm_rest /ufmRest/resources/partitions  # push via API
```

### Validating the result

Verify the SM pushed the partition correctly:

```bash
# Per-port pKey table
smpquery pkeys -D 0 1          # pkeys at port 1 of local HCA
smpquery pkeys <node_guid>     # pkeys at a specific port
ibdiagnet --pc --pc_mode pkey_check
```

Or on a node:

```bash
cat /sys/class/infiniband/mlx5_0/ports/1/pkeys/*
```

The expected output is a table of 128 entries, most 0x0000, a handful populated with the pKeys the port is a member of. If the tenant expects pKey 0x0A01 and the table does not list it, the SM has not pushed the config — the partitions.conf has a syntax error, or the port is not in a group the SM mapped to that pKey.

## Service Levels and Virtual Lanes — the QoS layer

pKeys isolate *reachability*. **Service Levels (SLs) and Virtual Lanes (VLs)** isolate *bandwidth and queueing*, which is the other half of a real tenant SLO.

Recap from Chapter 1:

- An IB port has up to 15 data VLs (VL0–VL14) plus VL15 for management.
- Each VL has **independent credit-based flow control**. Congestion on one VL does not back-pressure another.
- The SL is a 4-bit field in the IB packet header; every port has an SL-to-VL mapping table that the SM pushes.

### SL assignment at QP creation

When a QP is set to `RTR` (ready-to-receive), the `qp_attr.ah_attr.sl` field names the SL for the connection. NCCL defaults to SL 0 unless `NCCL_IB_SL` is set. MPI implementations expose `btl_openib_sl` or equivalent. SHARP has a reserved SL in the UFM policy.

Operationally the pattern is:

- **SL 0 / VL 0** — bulk compute traffic (NCCL, MPI).
- **SL 1 / VL 1** — storage traffic (NFS-over-RDMA, GPUDirect Storage, Lustre).
- **SL 2 / VL 2** — SHARP control.
- **SL 3 / VL 3** — low-latency "fast lane" for small-message operations (research use).
- **SL 15** — reserved for management-plane / VL15 traffic.

### The SL-to-VL table in OpenSM qos-policy.conf

```ini
qos-ulps
    default                : 0, 1, 2, 3  # SL -> VL mapping for default ULP
end-qos-ulps

qos-setup
    ca-qos-level : standard  :
        sl2vl=0,1,2,3,0,0,0,0,0,0,0,0,0,0,0,0
    switch-qos-level : standard :
        sl2vl=0,1,2,3,0,0,0,0,0,0,0,0,0,0,0,0
end-qos-setup

qos-level
    standard :
        vl_high_limit=4
        vl_arb_high=0:32,1:32,2:32,3:16
        vl_arb_low=0:1,1:1,2:1,3:1
    end-qos-level
```

Two things to notice:

- The SL-to-VL table has 16 entries (one per possible SL). Here SL 0-3 map to VL 0-3, SL 4-15 all map to VL 0. If you assigned SL 7 to some tenant hoping for a separate VL, that assignment would silently collapse to VL 0 — a very common misconfiguration.
- The **VL arbitration tables** (`vl_arb_high`, `vl_arb_low`) are where bandwidth percentages are enforced. Higher-weight VLs get more link credit per arbitration round; low-weight VLs get what is left.

UFM lets you express the same thing through a policy GUI / API.

### Combining SL and pKey for real isolation

The production pattern for a multi-tenant AI cluster:

1. **Each tenant gets its own pKey** (reachability isolation).
2. **Each class of traffic within a tenant maps to a distinct SL** (QoS isolation).
3. **The SL-to-VL table maps SLs to VLs that have distinct credits** (bandwidth isolation).
4. **VL arbitration weights set the bandwidth share** (fairness).

This stacks into a per-(tenant, traffic-class) VC. A noisy neighbour on tenant A's bulk SL cannot starve tenant B's bulk SL (they are on different VLs on the same link), and neither can touch the storage fabric's SL (a third VL). SHARP on its own VL avoids being blocked behind either.

The tax is that you need to choose and validate the mapping deliberately. The SM must know it; every endpoint library must honour it (NCCL uses `NCCL_IB_SL`; SHARP uses its own); every switch must support the required number of VLs (Quantum-2 supports 8 data VLs).

## The GID question

Some tenants will also want **GID-level isolation** — a per-tenant subnet prefix so tenant A's GIDs are distinguishable from tenant B's. The IBTA supports this: `show_gids` reveals the GID table, and the SM can be configured for per-pKey subnet prefixes. This is rare in AI clusters — pKey + SL covers the practical needs — but comes up in managed-service offerings where tenants bring their own IP space.

## Tenant-by-tenant workflow

The operational playbook for provisioning a new tenant on a multi-tenant IB fabric:

1. **Allocate a pKey from your directory.** Assign a unique 16-bit value; record pKey → tenant mapping in your source-of-truth system.
2. **Enumerate the tenant's HCA ports by GUID.** Each GPU node contributes 1-8 HCA ports.
3. **Add the tenant's partition to `partitions.conf` / UFM policy.** Include all the tenant's GUIDs.
4. **Reload the SM** (`kill -HUP` or UFM API push).
5. **Verify on a tenant node:** `cat /sys/class/infiniband/mlx5_0/ports/1/pkeys/*` includes the new pKey.
6. **Verify isolation negatively:** try an `ib_write_bw` from the tenant's node to a port in *another* tenant's pKey. It should fail with a routing error.
7. **Configure the tenant's job launcher** to pass the right pKey index (`NCCL_IB_PKEY_INDEX` for NCCL; equivalent for MPI).
8. **If using SHARP**, confirm the tenant's pKey has the SHARP service pKey in its table.
9. **Document** the pKey → tenant mapping in your runbook / CMDB.

Reverse the steps on tenant deprovisioning. Leaving stale pKeys is not harmful but muddies the audit trail.

## Common failure modes

| Symptom | Cause |
|---|---|
| Tenant A's job cannot form connections across nodes. | Tenant pKey missing from one or more HCAs' pKey tables — SM reload didn't reach that port, or that port's GUID is missing from partitions.conf. |
| Tenant A's job works but is cross-contaminated with Tenant B's. | Both tenants accidentally listed in the same partition. Audit partitions.conf. |
| SHARP falls back to Ring for all tenants after a partition update. | SHARP service pKey (often a reserved pKey like `0x7FFF`) was removed from tenants' pKey tables. Add it back. |
| IPoIB on a tenant pKey has no multicast. | Missing `ipoib` flag in the partition definition; or the multicast join is on 0xFFFF (default) instead of the tenant's pKey. |
| Collectives work but are slow and jitter is high. | SL-to-VL table collapses the tenant's SL to VL 0 and it is sharing credits with the noisy storage fabric. Fix the mapping. |
| Tenant node's pKey table is correct, but `ib_write_bw` still refuses to run. | Switch-side `part_enforce` dropped the first packet because the intermediate switch's pKey table lacks the tenant's pKey — common on fresh SM restarts; sweep again. |

## Audit and compliance

In a multi-tenant deployment, isolation is auditable:

```bash
# Who is a member of each partition?
cat /etc/opensm/partitions.conf

# What pKeys is this port actually programmed with?
for p in /sys/class/infiniband/mlx5_0/ports/1/pkeys/*; do
    echo "$p: $(cat $p)"
done

# Per-switch enforcement counters — did any traffic get dropped for pKey mismatch?
perfquery -x <switch_lid> 1   # extended counters; PortRcvDiscards includes pKey drops
```

UFM's audit log records every partition change, who made it, and when. The equivalent in an OpenSM-only deployment is your own version control on `partitions.conf` — put it in Git with signed commits.

## Boundary with `mod-110`

Chapter 5 covers the IB-native primitives. `mod-110` (Fabric Security and Multi-Tenant Isolation) covers the broader multi-tenant story:

- **Here (`mod-103`).** pKey + SL + VL mechanics; HCA/switch enforcement model; partitions.conf; audit.
- **`mod-110`.** Cross-protocol isolation (pKey + MACsec on Ethernet equivalents), BlueField DPU trust boundaries, pod-level isolation, encryption, cluster-wide identity and policy.

## Summary

- **pKey** is InfiniBand's native 16-bit partition membership primitive, carried in every data packet's BTH, enforced at **HCA** (always) and **switch** (with `part_enforce both`, the production default).
- Two default pKeys (**0xFFFF** full, **0x7FFF** limited) exist on every fabric; tenant pKeys are *additional* partitions the SM distributes via `partitions.conf`.
- The **full-membership bit (bit 15)** distinguishes full members from limited members; most tenants are full members.
- **Service Levels** (4-bit field) + the **SL-to-VL mapping table** + per-VL credits + **VL arbitration weights** give per-traffic-class QoS isolation on top of pKey reachability isolation.
- The production pattern: **per-tenant pKey** + **per-traffic-class SL** + **SL mapped to a dedicated VL** + **VL arbitration weights expressing the bandwidth share**.
- Validation commands: `smpquery pkeys`, `cat /sys/class/infiniband/.../pkeys/*`, `ibdiagnet --pc_mode pkey_check`, negative `ib_write_bw` cross-pKey test.
- Audit is your responsibility — pKey → tenant mapping lives in your directory; partitions.conf lives in version control.
