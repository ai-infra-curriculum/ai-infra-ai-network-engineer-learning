# Operating the Subnet Manager — OpenSM, UFM, and Routing Algorithms

InfiniBand switches are dumb by design. They forward on 16-bit LIDs out of a per-switch Linear Forwarding Table (LFT); they do not run OSPF, BGP, or any dynamic distributed protocol. The fabric is *routed* by a **subnet manager (SM)** — a centralised process that discovers every port, assigns LIDs, computes the LFTs, pushes them to every switch, and keeps sweeping for topology changes.

If the SM is down, the fabric is down. Even if every switch is powered on and every cable is seated, with no SM the ports never leave the `INIT` state; `ibv_devinfo` reports `LID: 0`; no RC connection can be established. Operating the SM is the operating of the fabric.

This chapter: what the SM does, the two implementations you will run (OpenSM, UFM), the routing algorithms you will choose between, the configuration knobs that matter at AI scale, and the failover model.

## Motivation: the SM is the control plane, singular

Every change that reshapes the forwarding state of an InfiniBand fabric — a port coming up, a cable being pulled, a new switch joining, a route-engine change — originates from the SM. That is a different operating model from Ethernet, where every switch runs STP/EVPN and reacts locally. In IB, if the SM is slow (long sweep interval), new ports stay down longer. If the SM is misconfigured (wrong routing engine for the topology), the fabric routes but hot-spots. If the SM is single-instance and crashes, the fabric stops reacting.

Three operational rules:

1. **Always run at least two SM instances.** Primary active, one or more standbys. Mellanox/NVIDIA UFM supports clustered deployment; OpenSM supports standby mode via `priority`. A single-SM fabric is an outage waiting to happen.
2. **Pick the routing algorithm for the topology you actually have, not the default.** `fat-tree` works for full-fat Clos; `up-down` for unbalanced; `dfsssp` for arbitrary. The default (`minhop`) is almost never the right answer on an AI fabric.
3. **Instrument SM sweep times.** Long sweeps are a leading indicator of fabric churn (flapping links, firmware thrash) and of controller resource exhaustion.

## What the SM actually does

Per the IBTA spec Volume 1 Chapter 14 (Subnet Management), the SM is responsible for:

| Responsibility | What it looks like operationally |
|---|---|
| **Discovery** | Walk the subnet via subnet management packets (SMPs) over VL15; find every HCA port and every switch port. `ibnetdiscover` dumps the discovered topology. |
| **LID assignment** | Assign a unique LID (subnet-local, 16-bit) to every HCA port and switch port. Written to the port via a `SubnSet(PortInfo)` SMP. |
| **Routing** | Compute the Linear Forwarding Table for each switch — for every destination LID, which output port does the switch forward on? Push via `SubnSet(LinearForwardingTable)`. |
| **SL-to-VL mapping** | Push the SL-to-VL table to every port, controlling how Service Levels map to Virtual Lanes. |
| **pKey table distribution** | Push the per-port pKey table (Chapter 5). |
| **Multicast join handling** | Manage the Multicast Forwarding Tables when hosts join/leave IPoIB broadcast groups or SHARP trees. |
| **Trap handling** | Listen for subnet-manager traps (link up, link down, port state change, GID in/out of service) and re-sweep as needed. |
| **Periodic sweep** | Walk the subnet on a timer (`sweep_interval`) to catch missed events and refresh state. |
| **SA (Subnet Administration)** | Answer path queries from CM-based connection setup. `rdma_cm` and `librdmacm` talk to this interface via `libibumad`. |

A subnet has exactly one *active* SM at a time, elected by priority among all configured SMs. Chapter's end of this discussion: that election is real, and getting it right is Operational Rule #1.

## OpenSM — the open-source implementation

[OpenSM](https://github.com/linux-rdma/opensm) is the reference SM, part of the `rdma-core` project. It is a userspace daemon that runs on any host with an HCA in the fabric. The host does not have to be a switch — any attached server with an IB NIC can host OpenSM.

Deployment pattern: run OpenSM on two or three dedicated management hosts (or on two edge GPU nodes you accept as sacrificial). Configure them with different priorities. At any moment one is the master SM; the others sit in standby, pinging VL15 to confirm the master is alive, and take over on failure.

### A minimal opensm.conf

```ini
# /etc/opensm/opensm.conf — annotated
#
# Priority among SM instances, 0-15. Highest wins the master election.
# Give primary hosts 15, standby hosts 10, so topology changes don't
# accidentally promote a standby.
sm_priority 15

# Routing engine. Pick exactly one of: minhop, updn, dnup, ftree,
# torus-2QoS, dor, sssp, dfsssp, chain, nue.
# For a full-fat Clos AI cluster, ftree is the correct answer.
routing_engine ftree

# Sweep interval in seconds. Trade-off: shorter → faster reaction to
# link events; longer → less SMP traffic. 10s is a common AI setting.
sweep_interval 10

# Enable partition enforcement so pKey membership is enforced on
# switch ingress. Chapter 5 discusses the enforcement model.
partition_config_file /etc/opensm/partitions.conf
part_enforce both

# SL-to-VL mapping; see Chapter 1 for context.
qos TRUE
qos_policy_file /etc/opensm/qos-policy.conf

# Fat-tree-specific knobs:
# ftree_max_hops is not a real knob; use topology hinting via the
# root GUID file for rail-aware fat-tree routing.
root_guid_file /etc/opensm/root_guids.conf

# Multicast table size — relevant for SHARP and IPoIB.
subnet_prefix 0xfe80000000000000
```

Start it:

```bash
systemctl enable --now opensm
journalctl -u opensm -f    # watch the first sweep
```

The first successful sweep will log a `Subnet UP` line and announce the LID range it has assigned. If `ibv_devinfo` on any node reports `LID: 0` after that, something in `partitions.conf` or `root_guids.conf` is stopping the SM from reaching that port.

### Standby and failover in OpenSM

Two SMs in a subnet means two `opensm` daemons on different hosts, each with a priority. The daemon with the higher priority wins the master election at SM start; if the master disappears (host down, process killed), the standby detects via its own sweep and promotes itself within one `sweep_interval`.

Operational rule: during planned maintenance of the master, *lower the master's priority first, wait for the standby to take over, then stop the daemon*. Yanking the master without letting the handover happen causes a few seconds of SA unavailability — long enough that new connection setups fail, though established QPs keep running on their last-pushed LFT.

### `opensm.log` and `osm.subnets.cache`

OpenSM writes a periodic log; `osm.subnets.cache` is the on-disk record of the last successful sweep. The cache lets OpenSM come up fast after a restart — it reuses the previous LID assignments rather than renumbering the subnet. Preserve this file across upgrades; deleting it forces a full re-LID of the fabric, which can cause transient connection failures.

## UFM — the NVIDIA stack

[UFM (Unified Fabric Manager)](https://docs.nvidia.com/networking/display/ufmenterpriseumdocumentationv63) is NVIDIA's commercial SM and fabric manager. It wraps OpenSM-equivalent SM functionality with:

- **A clustered, HA SM** (active/standby with automatic failover).
- **Fabric telemetry** — PortCounters, PerfMgr, link health, PAM4 FEC — collected at centralised scale.
- **A policy engine** — per-tenant partition definitions, QoS templates, auto-remediation for marginal links.
- **REST and gRPC APIs** — the integration surface for schedulers (`mod-111`) and observability stacks (`mod-109`).
- **UFM SHARP integration** — the SHARP aggregation manager (Chapter 4) is a UFM component.
- **UI / dashboards** — operator consoles, fabric visualisation.

UFM runs on dedicated management nodes (typically 3-node HA cluster). The SM component and the telemetry/management plane are logically separate but ship together. Primary source: [UFM Enterprise documentation](https://docs.nvidia.com/networking/display/ufmenterpriseumdocumentationv63).

### UFM vs. OpenSM — when to pick which

| Dimension | OpenSM | UFM |
|---|---|---|
| Licence | Free, open source | Commercial, per-port licensed |
| Scale | Reliable up to ~2,000 nodes with care | Tested at 10,000+ node clusters |
| Telemetry | External (Prometheus + exporters) | Built-in, correlated with routing state |
| Auto-remediation | Manual scripts | Policy-driven (e.g., auto-isolate a marginal link) |
| SHARP | Possible, less integrated | First-class |
| Multi-tenant policy | Manual partitions.conf | Policy API, scheduler integration |
| Support | Community | NVIDIA, with vendor SLAs |

The honest decision: single-tenant research cluster ≤1,000 GPUs on a stable topology → OpenSM is fine. Multi-tenant neocloud, >1,000 GPUs, SHARP in play, any schedule-side policy ambitions → UFM pays for itself in the first fabric-level incident it avoids.

The protocol is the same in either case — both are subnet managers that speak SMPs over VL15. Routing engines, pKey enforcement, SL-to-VL tables, sweep interval all have equivalents in UFM configuration files or in its policy UI.

## Routing algorithms — pick the right engine for your topology

The SM's most consequential job is computing LFTs. The IBTA does not standardise *which* algorithm; OpenSM ships a catalogue, and UFM exposes the same set plus some proprietary additions. The right algorithm is a function of the topology.

### The common engines

| Engine | Topology | How it works | When to pick it |
|---|---|---|---|
| **minhop** | Any | Dijkstra by hop count. Ties broken arbitrarily. | Never — the default is wrong for AI. |
| **ftree** (Fat-Tree) | Strict multi-rail Clos / fat-tree | Downward paths from a root GUID; balances across root-tier spines. | **The default correct choice for AI Clos fabrics.** |
| **updn** (Up-Down) | Trees with irregularity | Classifies links as "up" or "down"; forbids down-then-up to prevent credit deadlocks. | Legacy HPC, or temporary topologies during build-out. |
| **dor / dor-updn** | Mesh / torus | Dimension-order routing. | Mesh / torus topologies — rare in AI, common in older HPC. |
| **torus-2QoS** | 2D/3D torus | Credit-deadlock-safe torus routing with two QoS classes. | Only if you actually run a torus (Blue Gene / K-computer heritage). |
| **dfsssp** (Deadlock-Free SSSP) | Arbitrary | Computes shortest paths with deadlock-free virtual-channel assignment. | Irregular topologies; "the safe general-purpose" engine. Research-published. |
| **sssp** | Arbitrary | Shortest-path first, no deadlock guarantee. | Rarely production. |
| **chain** | Linear chain | For small chains; mostly a diagnostic. | Testing. |
| **nue** | Tree + multipath | Enhancements over `ftree` in some OpenSM versions. | Only if you need its specific property. |

Primary references: the OpenSM routing documentation in the [linux-rdma / rdma-core tree](https://github.com/linux-rdma/opensm/blob/master/doc/opensm_release_notes-3.3.txt) and the academic DFSSSP paper cited in OpenSM's man page.

### The AI-cluster rule

Full-fat Clos fabrics (AI's dominant topology — see `mod-106`) use **`ftree`** with:

- A `root_guid_file` listing the GUIDs of all top-of-fabric (spine) switches.
- A `cn_guid_file` listing the compute-node HCA GUIDs if you want deterministic rail-affine routing.
- `lmc 0` — single LID per port.
- Adaptive routing enabled at the switch level (NVIDIA Quantum / Quantum-2 feature; see `mod-107`).

A common mistake is leaving the SM on `minhop` after a topology build-out and then wondering why collectives hot-spot on a specific spine. `minhop` tie-breaking is deterministic but not topology-aware; `ftree` spreads flows across spines by construction.

### Rail-aware routing

In a rail-optimised Clos (`mod-106`), each GPU's NIC is assigned to one rail, and each rail is a separate top-of-fabric spine group. For `ftree` to respect this, the SM needs the rail assignment either via a GUID file or via UFM's rail-aware policy. UFM does this automatically if you tell it the rail layout; OpenSM requires a hand-authored file. Getting this right matters because an AllReduce that was *supposed* to run intra-rail ending up cross-rail is a 2-5× latency regression.

## Key configuration knobs

Memorise these; every production incident in a non-trivial fabric touches at least one.

### `sweep_interval` (OpenSM) / sweep policy (UFM)

Seconds between periodic topology sweeps. Shorter = faster reaction to topology changes = more SMP traffic. AI-cluster defaults: 10–30 seconds. In a very large fabric (>5,000 nodes), 30-60 seconds is more realistic because a full sweep itself takes non-trivial time; UFM instruments the sweep duration and lets you alert on it.

### `routing_engine` / routing policy

As covered above. This is the knob you most often misset on a new build.

### `priority` / SM election

Used to control which host is the master. In a two-SM setup, 15 (primary) and 10 (standby) is the typical pattern. Never run both at the same priority.

### `partition_config_file` + `part_enforce`

`part_enforce` can be `both`, `in`, `out`, or `no`. `both` is what you want in production: enforce pKey membership on both ingress and egress at every port. See Chapter 5 for the full pKey story.

### `qos_policy_file` / SL-to-VL mapping

The per-port SL-to-VL table and the VL arbitration weights live here. Default (`qos FALSE`) runs everything on VL0; you get no isolation between collective, storage, and management traffic. In an AI cluster with SHARP + bulk storage you want `qos TRUE` with at least three SLs mapped to at least three VLs. UFM's QoS policy API is the same functionality in a managed wrapper.

### `max_op_vls`

The number of operational data VLs the SM will negotiate. Must be supported by every switch and HCA in the fabric (ConnectX-7 supports 8 data VLs, Quantum-2 supports 8). Default 4; raise to 8 if you need the full SL-to-VL diversity.

### `lmc` (LID Mask Control)

0 by default. Non-zero LMC assigns `2^LMC` consecutive LIDs per port, which `updn` and some other engines use for ECMP-like multipath. On NVIDIA fabrics with adaptive routing enabled, keep `lmc 0`; adaptive routing is the modern answer.

### `force_link_speed` / `force_link_width`

Normally leave at defaults so links train to their maximum. Use these to force a known-bad link down to a slower rate for triage.

## Failover model — the operational detail

In a two-SM OpenSM deployment, failover works as follows:

1. Both SMs start; the one with higher `priority` becomes master.
2. The standby polls the master via SMP every `sminfo_polling_timeout`.
3. If the standby fails `polling_retry_number` times, it declares the master gone and promotes itself.
4. The standby runs a full sweep as part of promotion, re-asserting LIDs (from the cache) and re-pushing LFTs.

Default timers give a 20-60 second failover window — enough that long-running RC QPs keep running (switches still have the LFTs), but short enough that new connections succeed within under a minute.

UFM's HA cluster model is similar but faster (sub-10-second failover) and includes heartbeating via a separate network, not just the IB VL15.

## Diagnostic commands for SM state

The SM-centric part of Chapter 6:

```bash
sminfo                       # who is the master SM, what's the current SM LID
saquery                      # subnet admin queries (path records, node records)
ibhosts                      # list HCA ports discovered by the SM
ibnetdiscover                # full topology from the SM's perspective
iblinkinfo                   # per-switch, per-port link rate / state
ibdiagnet                    # full subnet health report
```

`sminfo` must be run from a host in the subnet and tells you which host is the master and what sweep state it is in. If `sminfo` reports a different master than you expect, a standby has taken over — investigate the previous master before accepting the new state as permanent.

`ibnetdiscover` dumps the discovered topology as a text tree. Diff two runs over time: any difference is a topology change the SM detected and reacted to.

## When the SM is the incident

Four specific SM-level incident modes to recognise:

1. **"Nothing came up after reboot."** Check `sminfo`. Is an SM actually running? Priority high enough to win election? partitions.conf valid syntax? `journalctl -u opensm` or UFM event log will have the first error.
2. **"New GPU node is `INIT`, not `ACTIVE`."** The SM is not reaching it. Check the physical link first (`iblinkinfo`); then check that the node's pKey assignment in `partitions.conf` includes a pKey the SM knows about.
3. **"Sweep interval drifted to 300 seconds."** The fabric is thrashing — link flaps, firmware churn, or the master host is under-resourced. UFM graphs sweep time; a trending-up sweep time is a *very* early warning.
4. **"Routing changed and now collective X is slow."** Someone changed the routing engine, or added a new spine that is reachable by `minhop` tie-breaking but not by `ftree` root-GUID list. Compare `ibnetdiscover` + `dump_lfts.sh` before/after.

## What belongs here vs. what belongs elsewhere

- **Here.** The SM's model, the two implementations, routing algorithm choice, the knobs, failover, SM-centric diagnostics.
- **Chapter 5.** pKey *policy* and enforcement — the partitions.conf file is a Chapter 3 knob; its *content* and semantics are Chapter 5.
- **Chapter 6.** `ibdiagnet`, PortCounters, and the deeper diagnostics that cross the SM / data-plane boundary.
- **`mod-107`.** Adaptive routing at the switch level, which interacts with but is distinct from the SM's static LFT.
- **`mod-109`.** Telemetry collection and the SLI/SLO view of SM health.

## Summary

- The SM is the control plane — centralised, singular at any moment, mandatory.
- Run at least two SM instances with different priorities; UFM's clustered HA is the production answer at scale.
- Pick the routing engine for the topology: **`ftree` for AI Clos**, `dfsssp` for irregular, `updn` for legacy. `minhop` is almost never right.
- Six knobs matter: `routing_engine`, `sweep_interval`, `priority`, `partition_config_file` + `part_enforce`, `qos_policy_file`, `max_op_vls`.
- Failover is 20-60 s on default OpenSM timers, sub-10 s on UFM HA. Established QPs survive; new connection setups during the window may fail and retry.
- `sminfo`, `saquery`, `ibhosts`, `ibnetdiscover`, `iblinkinfo` are the SM-side scan commands. Memorise their output shape.
- Four SM incident modes — SM not elected, port stuck in INIT, sweep time trending, route change — cover the vast majority of fabric incidents that start at the control plane.

The SM determines whether your fabric exists as a fabric. Operate it deliberately.
