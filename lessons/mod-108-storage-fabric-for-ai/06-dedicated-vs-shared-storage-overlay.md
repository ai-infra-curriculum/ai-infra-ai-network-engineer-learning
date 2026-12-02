# Dedicated Storage Overlay vs. Shared AI Fabric — the Decision

The capacity plan from Chapter 5 says "storage must deliver X GB/s peak." The question this chapter answers: **does that traffic ride the compute fabric (shared, as TC1 class) or a dedicated storage network?** The answer is not always one; most pods start one way and migrate as workload density or PFC incidents push them to the other.

The decision has three axes:

1. **Cost** — NIC count, switch count, cabling, optics.
2. **Risk** — PFC blast radius, cross-class interference, failure correlation.
3. **Operational** — observability, independent scaling paths, tenant isolation.

This chapter is the decision framework, the math that drives it, and the QoS policy that makes the shared case safe when you pick it.

Primary references:

- `mod-107-congestion-control-and-routing` Chapter 4 — the four-class QoS policy that the shared case uses.
- NVIDIA DGX SuperPOD Reference Architecture (dedicated storage network design) — [docs.nvidia.com/dgx-superpod](https://docs.nvidia.com/dgx-superpod/).
- Meta Engineering, *"Building Meta's GenAI Infrastructure,"* March 2024 — [engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/](https://engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/). Describes Meta's RoCE-based AI storage posture.
- Guo et al., *"RDMA over Commodity Ethernet at Scale,"* SIGCOMM 2016 — [doi.org/10.1145/2934872.2934908](https://doi.org/10.1145/2934872.2934908). The PFC-storm story that frames the risk argument.

## The two shapes

### Dedicated storage overlay

Separate NIC per host for storage, separate switches, separate topology.

```
                       ┌──────── compute spine ────────┐
                       │                               │
             ┌─────────┴─────────┐           ┌─────────┴─────────┐
             │  compute leaf 1   │   ...     │  compute leaf N   │
             └─────────┬─────────┘           └─────────┬─────────┘
                       │ compute NICs (×N GPUs)        │
                       │                               │
       ┌───────────────┴───────────┐       ┌───────────┴───────────────┐
       │        GPU host           │       │        GPU host           │
       │   (×2 NIC class)          │       │   (×2 NIC class)          │
       └───────────────┬───────────┘       └───────────┬───────────────┘
                       │ storage NICs (×M)             │
                       │                               │
             ┌─────────┴─────────┐           ┌─────────┴─────────┐
             │  storage leaf 1   │   ...     │  storage leaf K   │
             └─────────┬─────────┘           └─────────┬─────────┘
                       │                               │
                       └────────── storage spine ──────┘
                                       │
                               ┌───────┴───────┐
                               │ Storage farm  │
                               │ (WEKA / VAST /│
                               │  Lustre)      │
                               └───────────────┘
```

### Shared fabric with TC1

Same NIC per host carries both compute and storage. QoS classes separate them.

```
                       ┌────────────── spine ──────────────┐
                       │                                   │
             ┌─────────┴─────────┐             ┌───────────┴───────┐
             │       leaf 1      │             │       leaf N      │
             │ TC0 / TC1 / TC3 / │   ...       │ TC0 / TC1 / TC3 / │
             │       TC7         │             │       TC7         │
             └─────────┬─────────┘             └─────────┬─────────┘
                       │ unified NICs (×8/GPU host)      │
                       │                                 │
       ┌───────────────┴─────────┐           ┌───────────┴─────────┐
       │        GPU host         │           │        GPU host     │
       └─────────────────────────┘           └─────────────────────┘

       Storage farm attaches at specific leaves,
       marks TC1 on upstream traffic.
```

## Cost math

Per 1024-GPU pod, the NIC + switch cost delta is roughly:

| Component | Dedicated overlay | Shared | Delta |
|---|---|---|---|
| NICs per GPU host | 8 compute + 2 storage = 10 | 8 compute+storage = 8 | +25% NIC count |
| Switch count | +4–8 storage leaves + 2 storage spines | 0 incremental | +6–10 switches |
| Optics / cabling | Separate storage cables | 0 incremental | +40–60% of storage-side optics |
| GPU-host form factor | PCIe slot cost — DGX H100 has slots | — | Need the slot |
| Power / rack space | +1–2 U per storage leaf | — | Modest |
| CapEx uplift | 15–25% of compute-fabric CapEx | 0 | Substantial for big pods |

The TCO argument for shared is strongest at smaller scales (< 256 GPUs); the TCO argument for dedicated is strongest where storage BW is a large fraction of compute BW, which is unusual but happens for image + video training.

## Risk math — PFC blast radius

Chapter 1's failure mode 2: slow-drain storm. The slow-drain blast radius differs:

### In a dedicated overlay

A slow storage server causes:

1. PFC XOFF to its peer switch port.
2. If sustained, back-propagates to the client's storage NIC.
3. PFC watchdog on the storage leaf fires at 200 ms, contains the blast to that port.
4. **Compute traffic is unaffected.** Different fabric.

Blast radius: one or more storage leaf ports. Recovery: PFC watchdog restoration (400 ms) + storage-side fix.

### In a shared fabric

A slow storage server causes:

1. PFC XOFF to its peer switch port.
2. Back-propagates toward the client. On a shared uplink, PFC on TC1 pauses only TC1 **if** per-TC PFC is correctly configured. **If per-TC PFC is misconfigured** (e.g. switch applies PFC on the full link, not per-priority), all TCs stall.
3. Correct case: TC3 is unaffected. Incorrect case: compute stalls across the uplink.
4. If the switch's ingress buffer is shared across TCs (common on cheaper silicon), even per-TC PFC can cause **cross-class head-of-line blocking**.

Blast radius: at minimum the storage leaf TC1 priority; at worst, compute traffic on shared uplinks.

The shared case is only as safe as:

- Per-TC PFC thresholds correctly set (switch ingress buffer admission is per-pool).
- Per-TC WRED with thresholds that fire before buffer exhaustion.
- PFC watchdog per-TC, per-port.

Spectrum-X, Tomahawk-5, and Jericho-3-AI silicon all support this. Older silicon may not. This is a **silicon-selection constraint** for the shared case.

## When dedicated wins

The dedicated-overlay case is strongest when **any** of these hold:

1. **PFC-storm sensitivity is critical.** Mission-critical training that cannot tolerate a 500 ms stall caused by storage-side slow-drain. Dedicated gives isolation at the fabric layer.
2. **Storage traffic is a large fraction of compute.** Video / image training with ckpt burst > 30% of spine capacity when TC1 is at peak. ETS budget is tight.
3. **Vendor requires it.** Some WEKA + Lustre deployments explicitly want a separate storage fabric to isolate their RDMA from compute.
4. **Cross-fabric connectivity.** Storage is an IB fabric (DDN EXAScaler), compute is a RoCEv2 fabric. You need separate infrastructure anyway.
5. **Independent scaling paths.** Storage capacity grows faster than compute (adding storage nodes, not GPUs). A shared fabric means every storage-capacity bump is a fabric uplink bump too.
6. **Procurement reality.** Compute NICs are 400 Gb/s ConnectX-7; storage NICs can be cheaper 100 Gb/s ConnectX-6. NIC-class cost savings on storage.
7. **Regulatory / compliance split.** Storage servers in a secure tenant; separate fabric is the simpler compliance posture.
8. **Multi-tenant pod with hard isolation.** Per-tenant storage overlays via VRF or VXLAN — can be done on shared, but cleaner on dedicated.

## When shared wins

The shared case is strongest when **any** of these hold:

1. **Small to medium pod (< 256 GPUs).** Dedicated overlay CapEx is disproportionate.
2. **Storage BW < 10% of compute BW.** LLM text pretraining is the classic example.
3. **Modern silicon with per-TC admission.** Spectrum-X / Tomahawk-5 / J3-AI done right.
4. **Workload homogeneity.** All jobs look alike; burst-coincidence is predictable; policy enforcement is tractable.
5. **Simpler topology preferred.** One fabric, one NOS, one DCQCN tune, one set of counters. Operational simplicity.
6. **PCIe slot constraint.** The GPU host doesn't have slots for another NIC. Sometimes this is the decider.
7. **NIC parity.** All NICs are 400 Gb/s ConnectX-7; no cost savings on cheaper storage NICs.

## The hybrid

Many deployments go hybrid:

- **Dedicated storage within a scaling unit** (pod of 1024 GPUs with its own storage leaves and a dedicated storage spine).
- **Shared at the super-spine** or at the inter-pod level.

This gives in-pod isolation (compute vs. storage within the scaling unit) and out-of-pod sharing (less infrastructure between pods and the data lake).

Hybrid is also the common retrofit pattern: an existing pod adds storage via second NIC per host (dedicated inside the rack) and the storage spine ties back into the main pod spine at specific links.

## The decision matrix

| Question | Dedicated | Shared | Hybrid |
|---|---|---|---|
| Pod size | ≥ 1024 GPUs | < 512 GPUs | Multi-pod campus |
| Storage BW / compute BW | > 30% | < 10% | 10–30% |
| PFC-sensitivity | Mission-critical | Tolerable | Mixed |
| Silicon | Any | Must be per-TC admission-capable | Mixed |
| Workload homogeneity | Heterogeneous / multi-tenant | Homogeneous | Mixed |
| CapEx headroom | Yes | Constrained | Phased |
| Vendor requirement | Lustre / DDN-opinionated, DAOS/Slingshot | WEKA / VAST (both work shared) | Any |
| PCIe slot | Available for second NIC | None | Either |

Three questions dominate: **pod size**, **storage/compute BW ratio**, and **PFC risk tolerance**. If two of three favour dedicated, go dedicated. If two of three favour shared, go shared. The third tie-breaker is almost always TCO.

## The TC1 QoS policy on a shared fabric

If you pick shared, this is the policy you must enforce — no shortcuts. Each row is one configuration item at the switch and NIC.

### At the NIC (ConnectX-7 / Spectrum-X)

```bash
# DSCP marking for TC1 (storage) — PCP 1 maps to DSCP 10.
# Set per-queue DSCP for the storage flow.

# Enable per-TC PFC on the lossless priorities (1 and 3)
mlnx_qos -i enp1s0f0 --pfc 0,1,0,1,0,0,0,0

# Confirm the ToS ↔ PCP mapping
mlnx_qos -i enp1s0f0 --prio_tc 0,1,2,3,4,5,6,7

# Assign the storage qdisc to PCP 1 / TC1
tc qdisc add dev enp1s0f0 root mqprio num_tc 4 \
    map 0 1 0 3 0 0 0 7 \
    queues 1@0 1@1 1@2 1@3 \
    hw 1
```

### At the switch — per-TC config

For each port carrying storage (either client-facing or uplink-to-spine):

```bash
# Spectrum / Cumulus
nv set qos congestion-control mode ecn-dcqcn

nv set qos traffic-class 1 pfc true
nv set qos traffic-class 1 ets-weight 30
nv set qos traffic-class 1 wred min 150
nv set qos traffic-class 1 wred max 1500
nv set qos traffic-class 1 wred probability 5
nv set qos traffic-class 1 watchdog detection-time 200
nv set qos traffic-class 1 watchdog restoration-time 400

# TC3 (compute) must have independent thresholds
nv set qos traffic-class 3 pfc true
nv set qos traffic-class 3 ets-weight 40
nv set qos traffic-class 3 wred min 150
nv set qos traffic-class 3 wred max 1500
nv set qos traffic-class 3 wred probability 5
```

Key points:

1. **Independent WRED curves per TC.** TC1 and TC3 WRED thresholds are set to the same values here, but they are **tracked independently** — queue depth on TC1 does not raise the mark probability on TC3.
2. **Independent PFC watchdog counters per TC.** The alert `pfc_watchdog_storm_detected[TC=1]` is different from `pfc_watchdog_storm_detected[TC=3]`.
3. **ETS weights.** TC1 at 30%, TC3 at 40%, TC0 at 20%, TC7 strict-priority at 10%. Chapter 1's policy from `mod-107` Chapter 4. ETS enforces that **no TC can starve another** at the egress scheduler: if TC3 is at 60% and TC1 wants 40%, both get proportional slices of the remaining egress bandwidth.
4. **Buffer admission.** The lossless pool (dedicated + headroom) is **shared** between TC1 and TC3 unless you explicitly carve. On Spectrum-4 + Cumulus the default pool size is per-port and shared between PFC priorities. For heavy storage workloads, carving a per-TC pool via vendor-specific config may be needed. Check vendor docs.

### Oversubscription math

For a 1024-GPU pod with 128 leaves (each leaf = 8 GPU hosts, 64 host-side NICs at 400 Gb/s uplink to spine = 25.6 Tb/s per leaf), with a 2:1 oversubscription to spine:

```
per_leaf_upstream_cap    = 25.6 Tb/s / 2 = 12.8 Tb/s
per_leaf_TC1_allocation  = 12.8 Tb/s × 30% = 3.84 Tb/s = 480 GB/s per leaf
```

With the storage farm attached via 4 storage-attached leaves (storage farm not every leaf), the TC1 traffic concentrates at those 4 leaves. 480 GB/s per leaf × 4 leaves = 1.92 TB/s total TC1 capacity before uplink congestion. For the Chapter 5 worst-case 142 GB/s pod peak, this is 13× headroom — plenty.

If the pod were 4096 GPUs and the storage BW scaled 4×, suddenly the math is 568 GB/s / (480 × 16 storage leaves) — still fine but the margin is tighter, and now the dedicated case is more attractive.

### Burst isolation

The one thing ETS + per-TC PFC doesn't give you: **the storage ckpt burst briefly raises TC3's latency**. Not because the TCs cross-pollinate on PFC, but because they share the same egress port, and a short-term TC1 burst means TC3 shares the egress buffer during that window. Measured p99 on NCCL AllReduce rises by 10–50 μs during a ckpt write.

For most workloads this is invisible. For latency-critical inference-plus-training, it is detectable. If detected and unacceptable, dedicated.

## The QoS validation protocol

Before declaring the shared fabric safe, run the **three-storm validation**:

1. **TC1 storm.** Force the storage server into a slow-drain mode (write to a mount that is backed by slow storage, filling the WRED threshold on TC1). Watch `pfc_tx[TC=1]` fire; watch `pfc_tx[TC=3]` stay at zero; watch NCCL AllReduce throughput remain unaffected.
2. **TC3 storm.** Run NCCL AllReduce at peak on all ranks. Watch `pfc_tx[TC=3]` fire if load crosses the WRED threshold; watch `pfc_tx[TC=1]` stay at zero. Storage I/O continues at its own rate.
3. **Dual storm.** Both simultaneously. Confirm neither class interferes with the other's throughput beyond the ETS fair-share.

If any storm causes cross-class latency or throughput impact, the policy is not isolating. Fix the config, retest. This is a prerequisite for shared-fabric signoff.

## The written decision

When you commit to one approach, write a one-page decision document. It should list:

- **Pod size** and the per-pod storage BW budget from Chapter 5.
- **Choice** (dedicated / shared / hybrid) and the one-sentence rationale.
- **Topology diagram** (leaf count, uplink count, storage attachment points).
- **TC1 QoS policy** (ETS weight, WRED curve, PFC watchdog thresholds).
- **Oversubscription math** showing the TC1 headroom.
- **Three-storm validation plan** and dates.
- **Monitoring** (per-TC SLIs, alert thresholds).
- **Escalation path** when the budget is exceeded (add uplinks, convert to dedicated).

Without this document, the next pod expansion will be an unstructured debate. With it, the trade-off is legible to the broader team.

## Common anti-patterns

1. **Shared fabric without per-TC PFC.** The whole lossless pool paused at once. A single slow storage server stalls NCCL. Chapter 1's failure mode 2 at scale.
2. **Dedicated overlay with no separate observability.** Still one dashboard. A storage-leaf PFC storm doesn't correlate with any visible training impact; nobody diagnoses it. Separate the SLIs when you separate the fabric.
3. **Picking shared because "it's cheaper" without the budget math.** Chapter 5's per-pod BW roll-up may exceed the ETS allocation. Verify, then commit.
4. **Picking dedicated because "safer" without the TCO justification.** On a 256-GPU pod with 1 GB/s steady storage BW, the dedicated overlay is 20% of pod CapEx for a problem that doesn't happen. Match the solution to the risk.
5. **One ETS weight for both lossless TCs.** TC1 and TC3 should have ETS weights that reflect their steady-state demand, not symmetric. If TC3 steady-state is 10× TC1, ETS weights should reflect that (so TC3 can recover share faster after a TC1 burst).
6. **Running the three-storm validation only once, at commissioning.** Do it quarterly and after every silicon / firmware upgrade. Admission-policy regressions are a thing.
7. **No written decision doc.** The next pod grows without the reasoning carrying over. Policy drifts; engineers argue; the expansion is 2× more complicated than it needs to be.

## Summary

- **Dedicated storage overlay** — separate NICs + switches, separate QoS domain, independent failure blast radius. ~20% CapEx uplift; essential when storage BW is a large fraction of compute or PFC-storm risk is mission-critical.
- **Shared fabric with TC1** — single fabric, QoS-class separation, lower CapEx. Safe only on silicon that supports per-TC PFC + per-TC WRED + per-TC watchdog counters.
- **Hybrid** — dedicated within scaling unit, shared across the super-spine. Common retrofit pattern.
- The decision is driven by **pod size, storage/compute BW ratio, PFC risk tolerance**. CapEx is the tie-breaker when two of three agree.
- On a shared fabric, the **TC1 QoS policy** is non-negotiable: ETS weight 30%, independent WRED (`Kmin`/`Kmax`/`Pmax`), per-TC PFC watchdog, DSCP 10, PCP 1, `mod-107` Chapter 4 as the reference.
- The **three-storm validation** (TC1 storm, TC3 storm, dual storm) is the acceptance protocol — no cross-class impact, no cross-class PFC bleed.
- Write the **one-page decision document** before committing. The math, the topology, the policy, the escalation. Lore is not an option.

Chapter 7 closes the module: the boundary with `training-pipeline-engineer` — who owns what, what the handoff document looks like.
