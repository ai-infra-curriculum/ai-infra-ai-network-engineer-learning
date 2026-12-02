# exercise-04: QoS Traffic-Class Mapping for an AI Pod

**Estimated effort:** 2 hours

## Objective

Produce a **traffic-class mapping worksheet** — a single document that translates a four-class traffic policy into (a) the host-side DSCP marking, (b) the NIC-side DSCP→priority→TC mapping, (c) the switch-side PCP/DSCP→TC map, PFC enable per priority, ETS allocation, and WRED curves, and (d) the end-to-end validation protocol that confirms it is coherent on every hop. End state: a config template a peer can apply to a new pod without inventing any numbers.

## Prerequisites

- Chapter `04-qos-and-traffic-class-mapping.md` (the recipe).
- Chapter `06-ecn-aqm-pfc-standards.md` (RFC 3168, RFC 7567, 802.1Qbb grounding).
- `mod-104` Chapters 2 and 3 for DCB mechanics and per-NOS syntax.
- `mod-103` Chapter 5 for IB pkey / SL / VL isolation.
- Vendor documentation: your chosen NOS (SONiC / Cumulus / EOS / NX-OS / Junos — pick one and cite the relevant RoCE QoS configuration guide).

## Problem statement

The same 1024-GPU H100 pod from exercises 2 and 3, but now with four coexisting traffic classes:

- **Compute**: NCCL AllReduce + AllGather over RoCEv2. High-volume, elephant flows.
- **Storage**: NFSoRDMA to a WekaIO cluster at 400 Gb/s per storage leaf. Burstier.
- **Control**: CNPs + BGP + LLDP + DCBX. Tiny volume, latency-critical.
- **Management**: SSH + Prometheus + container-registry pulls. Small, bursty, low-priority.

All four share the compute fabric (no separate storage fabric for this exercise — the purpose is to test that the TC policy actually isolates). The pod is Spectrum-4 switches + ConnectX-7 NICs; pick one NOS for the switch side (SONiC or Cumulus).

You must produce the mapping and validation protocol such that a storage burst cannot starve compute, a rogue CNP flood cannot starve data, and management SSH remains usable during a congestion event.

## Requirements

Deliver `tc-mapping.md` structured as the following six sections.

### Section 1 — The policy table

Produce the canonical four-row table from Chapter 4, but filled in for *this* pod (not an abstract one):

| Class | Traffic sources | DSCP | PCP | IB SL (if applicable) | TC / Queue | PFC-enabled? | ETS treatment | Lossy / Lossless |
|---|---|---|---|---|---|---|---|---|

Every cell filled. Any deviation from the Chapter 4 canonical values must be explicitly flagged with a reason.

### Section 2 — Host-side configuration

For each class:

- Which socket option / which application hook sets the DSCP.
- For RoCE: the `cma_roce_tos` value (full DS byte, including ECN bits). Show the computation.
- Any Linux `tc` or `mqprio` requirements.
- The command sequence for the NIC side: `mlnx_qos --trust`, `--dscp2prio set`, `--pfc`, DCBX non-willing.

A command block that could be run as a bash script to configure one host.

### Section 3 — Switch-side configuration

Per chosen NOS, produce the config fragments that:

1. Define the DSCP-to-TC map.
2. Define the TC-to-queue map.
3. Define the TC-to-priority-group map (lossless PG assignment for TC3).
4. Enable PFC on the right priority only.
5. Configure PFC watchdog (detection 100–200 ms; restoration 400–500 ms).
6. Apply the vendor buffer profile.
7. Apply the ECN WRED curve per TC.
8. Apply the ETS schedule (strict on TC7; DWRR with specified weights on the rest).
9. Configure DCBX in non-willing mode.

Per-NOS syntax; one NOS, done fully.

### Section 4 — The end-to-end mapping walk

Produce an annotated per-hop walk for a single RoCE WRITE from one compute host to another through two leaves and one spine. At every hop, show:

- What marking is on the packet (DSCP, PCP, inside-switch TC).
- Which queue it enters, which buffer pool.
- Which scheduler (strict or DWRR) decides when it egresses.
- What event triggers an ECN mark or a PFC XOFF.

Chapter 4's "end-to-end walk of a RoCE write" is the template. Yours should be concrete to this pod's switches and NICs.

### Section 5 — Validation protocol

A step-by-step protocol with commands:

1. **Dump the DSCP/PCP/TC map on every switch in the pod.** Confirm identical.
2. **Send test traffic marked at each DSCP (26, 48, 10, 0) and verify** the corresponding TC byte counter increments and no other. Include the `iperf3 -S <DS_byte>` commands and the `nv show interface <port> counters qos-tc` commands.
3. **Verify PFC is per-priority.** Deliberately overload TC3 only (NCCL all_reduce_perf) and confirm `tx_prio3` PFC counter grows while `tx_prio0`, `tx_prio6`, `tx_prio7` stay zero.
4. **Verify CNP routing.** Generate a known CNP-trigger (sustained incast); confirm CNPs are visible on TC7 queue counters at every hop, not on TC3.
5. **Negative test — DSCP misconfiguration.** Set one host's `cma_roce_tos` to 0; observe RoCE traffic from that host lands on TC0, drops under congestion, does *not* trigger PFC on TC3.
6. **Three-storm scenario drill.** Run three experiments:
   - Storage burst at 400 Gb/s, compute running NCCL. Measure busbw loss: should be < 15%.
   - CNP flood (synthetic): confirm TC3 busbw does not collapse.
   - Management runaway: 10 Gb/s syslog from every host. Confirm NCCL continues at >90% busbw.

### Section 6 — Multi-tenant note

Two paragraphs:

- **If this pod later hosts two training tenants** (one per VLAN or per VXLAN VNI), how does the TC policy stay the same and the tenant isolation happen elsewhere? Reference `mod-110`.
- **Do you add a TC2 for per-tenant storage?** Argue one way or the other; state the condition under which you would.

## Starter guidance

- **DSCP values first, then PCP, then TC.** The host sets DSCP; everything else derives. Don't try to pick PCP values independently.
- **DS byte computation is the common bug.** DSCP 26 ← DS byte = `(26 << 2) | 2 = 106`. DSCP 48 ← DS byte = `(48 << 2) | 0 = 192`. Show the arithmetic once.
- **Trust DSCP, not PCP.** Non-negotiable on a routed RoCE fabric. If your NOS defaults to PCP trust, explicitly override.
- **Non-willing DCBX.** Every section must preserve this. Willing mode auto-apply is a production hazard.
- **Section 4 is the chapter's example re-written for your switch.** Don't invent anything unexpected.
- **Section 5's "three-storm drill" is the exercise's defining test.** If your policy can't pass all three, Section 1–3 is wrong.
- **For IB SL mapping**, Chapter 4's table is a starting point. If you have an IB fabric *and* an Ethernet fabric (Spectrum-X on some leaves, Quantum-2 on others), produce both mappings in Section 1; but default is pick one fabric and stick with it.

## Acceptance criteria

You pass if `tc-mapping.md` has **all** of:

- [ ] Section 1's policy table is complete, with four classes, every column filled, deviations flagged.
- [ ] Section 2 produces a runnable bash sequence for host-side config.
- [ ] Section 3 is a complete per-NOS config fragment (your chosen NOS) that applies all nine configuration areas.
- [ ] Section 4's walk covers at least three hops with per-hop annotations.
- [ ] Section 5 includes concrete commands for all six validation steps (minimum 15 commands total).
- [ ] Section 6 addresses multi-tenant isolation.
- [ ] DS byte values for every DSCP are computed explicitly.
- [ ] CNP DSCP is 48 (or justified deviation).
- [ ] Compute DSCP is 26 (or justified deviation).
- [ ] PFC is enabled on priority 3 only.
- [ ] CNPs are not on the PFC-enabled priority.
- [ ] Total length 2,500–4,500 words.

## Stretch goals

- **IB variant**: produce a parallel Section 1 and Section 4 for an IB Quantum-2 fabric. Show SL → VL mapping and VL arbitration table in OpenSM.
- **Multi-fabric pod**: the pod has a Spectrum-X compute leaf stack and a separate Quantum-2 storage fabric. Produce the mapping for both and the DSCP/SL translation table at the gateway.
- **Validation automation**: write a Python script that, given a switch inventory, SSHes to each switch, dumps the QoS maps, and reports mismatches.
- **Failure-mode table**: a per-class table of "what breaks if DSCP is wrong on host X?" and "what breaks if TC is wrong on switch Y?" — the cross-class failure matrix.

## Submission format

Commit to your paired solutions repo as `mod-107/exercise-04/`:

- `tc-mapping.md` — the main deliverable.
- `configs/` — the per-NOS config file snippets (e.g. SONiC `config_db.json` fragment, Cumulus `nv config` script).
- `host-configure.sh` — the Section 2 host-side configuration as a runnable bash script.
- `validate.sh` — the Section 5 protocol as a runnable or pseudo-runnable script.
