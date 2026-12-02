# Burn-In Philosophy and the Shape of the Protocol

A fresh pod arrives: 512 DGX-class hosts, 4,096 GPUs, two or three rails, one storage fabric. The vendor sends a "system health report" — PDF, 60 pages, lots of green checkboxes. Your training team sends you an email: "When can we run on it?" Nothing between those two emails is self-evidently sufficient. Vendor acceptance tests passed. That does not mean *your* workloads will survive on this pod. The burn-in protocol is what sits between vendor acceptance and user hand-off.

This chapter is the frame for the rest of the module. It answers four questions: what qualification is for; what the four tiers are; what the two sweep dimensions are (scale and duration); and what evidence the sign-off packet has to carry. Chapters 2–5 fill in the specific tools for each tier; Chapter 6 is the gate; Chapters 7–9 handle the incident-response equivalent of the same discipline run under pager pressure; Chapter 10 closes the feedback loop.

Primary references:

- MLCommons, *MLPerf Training Rules* — [github.com/mlcommons/training_policies](https://github.com/mlcommons/training_policies).
- MLCommons, *MLPerf HPC Rules* — [github.com/mlcommons/hpc_policies](https://github.com/mlcommons/hpc_policies).
- NVIDIA, *nvbandwidth* — [github.com/NVIDIA/nvbandwidth](https://github.com/NVIDIA/nvbandwidth).
- NVIDIA, *cuda-samples* `p2pBandwidthLatencyTest` — [github.com/NVIDIA/cuda-samples](https://github.com/NVIDIA/cuda-samples).
- Linux RDMA, *perftest* — [github.com/linux-rdma/perftest](https://github.com/linux-rdma/perftest).
- NVIDIA, *nccl-tests* — [github.com/NVIDIA/nccl-tests](https://github.com/NVIDIA/nccl-tests).
- Jack Dongarra et al., *HPL FAQ* — [netlib.org/benchmark/hpl](https://www.netlib.org/benchmark/hpl/).
- *HPL-MxP (formerly HPL-AI)* — [hpl-mxp.org](https://hpl-mxp.org/).
- *HPCG Benchmark* — [hpcg-benchmark.org](https://www.hpcg-benchmark.org/).
- OSU microbenchmarks — [mvapich.cse.ohio-state.edu/benchmarks](https://mvapich.cse.ohio-state.edu/benchmarks/).

## What burn-in is for

A burn-in is not a performance tuning exercise and it is not a vendor validation. It is **a bounded, repeatable test that produces a pass / fail decision about whether the pod is ready to be handed to users at the specified SLO.** Three properties flow from that definition and discipline every design decision below.

1. **It must be reproducible.** The same protocol, re-run six weeks later after a power event, must produce a result that is directly comparable. If your run script bakes in today's date, today's software stack, and today's seed, then two runs cannot be compared. The protocol is a committed artefact; the inputs it accepts and the outputs it produces are both schemas.
2. **It must be falsifiable.** The acceptance thresholds are in the protocol, not in a reviewer's head. "Looks about right" never ships; "AllReduce busbw at 1 GB on 64 nodes ≥ 185 GB/s" ships because the next reviewer can disagree with the number, not with the intuition.
3. **It must be total.** A burn-in that measures only the GPU without the fabric, or only the fabric without the collectives, or only the collectives without the end-to-end training loop, has an escape route — a bug class the protocol never visits. The four-tier structure exists to eliminate those escape routes.

The protocol is also the **substrate for incident response**. Every confirmed incident has to feed back into the protocol as a permanent new gate; otherwise the same fault class ships twice. Chapter 10 formalises that feedback step, but the design decisions in this chapter — version-controlled protocol, machine-readable results, acceptance thresholds in code — are the enabling conditions.

## The four-tier structure

```
┌────────────────────────────────────────────────────────┐
│ Tier 4 — End-to-end                                    │
│    OSU microbench, MLPerf Training, MLPerf HPC,        │
│    HPL / HPL-MxP, HPCG                                 │
│                                                        │
│    ├── Tier 3 — Collective                             │
│    │       nccl-tests: AllReduce, AllGather,           │
│    │       ReduceScatter, Broadcast, SendRecv          │
│    │                                                   │
│    │       ├── Tier 2 — Inter-node                     │
│    │       │       perftest: ib_write_bw, ib_read_bw,  │
│    │       │       ib_send_bw, ib_write_lat            │
│    │       │                                           │
│    │       │       ├── Tier 1 — Intra-node             │
│    │       │       │       nvbandwidth,                │
│    │       │       │       p2pBandwidthLatency         │
└────────────────────────────────────────────────────────┘
```

The tiers are **run in order, bottom up.** No tier runs against hosts that have not passed the one below it. The reason is diagnostic: if the end-to-end MLPerf run under-performs, you need to be able to say with confidence that the NVLink fabric, the IB / RoCE fabric, and the collectives were all qualified independently before the full-stack run began. If a Tier 4 failure can be caused by any of three lower-tier faults, the triage has three unknowns instead of one.

### Tier 1 — Intra-node

Validates the NVLink / NVSwitch fabric and the GPU-to-CPU PCIe paths inside each host. The tools are `nvbandwidth` (the modern replacement for several legacy benchmarks) and `cuda-samples/p2pBandwidthLatencyTest`. The signal is a GPU × GPU bandwidth matrix with a well-known expected shape (full NVSwitch: every off-diagonal entry near line rate; partial / broken NVLink: diagonal stripes where one GPU or one NVSwitch is degraded). A failure here is a chassis-level issue; the host is not ready for inter-node tests.

### Tier 2 — Inter-node

Validates the HCA / NIC, the cables, the leaf attachment, and the loss-less / lossless substrate for a pair of hosts at a time. The tool is `perftest`: `ib_write_bw`, `ib_read_bw`, `ib_send_bw`, `ib_write_lat`. The sweep dimensions are message size and QP count. Per rail. For a cluster with N rails, you get N parallel matrices. A failure here is a per-link issue; the leaf, the cable, or the HCA is short of spec, and the cluster is not ready for collective tests involving that host.

### Tier 3 — Collective

Validates NCCL's collective algorithms — AllReduce, AllGather, ReduceScatter, Broadcast, SendRecv — against the real multi-rail, multi-switch topology. The tool is `nccl-tests`. The sweep dimensions are message size and node count (2, 4, 8, 16, 32, up to the full cluster). The signal is **algbw** (algorithm bandwidth) and **busbw** (bus bandwidth); the chapter on collectives teaches what each means. A failure here is a scheduling, routing, or ECMP issue; the burn-in exposes it before the researchers do.

### Tier 4 — End-to-end

Validates the whole machine — compute, fabric, storage, scheduler — against industry-standard workloads with public reference numbers. OSU for microbenchmarks that stress a single pattern (one-sided, two-sided, collectives at higher-level MPI); MLPerf Training and MLPerf HPC for application-shaped signals; HPL and HPL-MxP for dense linear algebra; HPCG for sparse. A failure here is almost always already surfaced in tier 2 or 3; the end-to-end layer is the integrating check and the public number you can cite.

## The two sweep dimensions

Every tier sweeps along at least two axes. **Scale** and **duration**. Both exist because AI fabrics fail in ways that only appear when one axis grows.

### Scale sweep

- **Tier 1:** per-GPU-pair bandwidth across all pairs; no scale sweep in the formal sense, but the matrix must be exhaustive.
- **Tier 2:** sweep message size (4 B to 8 MB) and QP count (1, 2, 4, 8, 16). A failure that appears only at 1 KB with 4 QPs is a real class of fault (small-message tail, buffer management).
- **Tier 3:** sweep node count (2 → 4 → 8 → 16 → 32 → ... → N). Collective efficiency is not linear in node count; the 64-node collective often exposes an ECMP imbalance or a rail-crossing path that 8 nodes do not. Also sweep message size (4 KB to 8 GB).
- **Tier 4:** run MLPerf and HPL at the cluster-native node count; also at half-scale to catch straggler-driven regressions.

### Duration sweep

- **Short burn-in:** every tier runs a short (minutes-scale) sweep across its message-size / scale axis.
- **Soak:** the cluster-wide Tier 3 AllReduce is also run for 4–8 hours at the worst message size identified in the short run. Many fabric defects — thermal runaway in an optic, slow memory leak in an operator — only show after an hour.
- **Diurnal / overnight:** the end-to-end Tier 4 training loop runs for ≥ 24 hours. MLPerf's reference models (ResNet, BERT, DLRM, GPT, etc.) are not the goal; the goal is "no step-time regression, no NCCL error, no job crash in 24 hours." 24 hours is the smallest window that reliably catches daily-drift faults.

A protocol that includes only the short-sweep axis is called *half-done* by every engineer I have ever worked with. Soak is where the expensive-to-catch bugs live.

## The sign-off evidence contract

Each tier produces a machine-readable results file and a human-readable summary. The schema for a tier result:

```yaml
tier: 2                    # 1-4
tool: perftest
version: 24.10.0           # tool version, exact
cluster: pod-east-07       # cluster identifier
start: 2026-12-02T03:05:17Z
end:   2026-12-02T03:41:42Z
sweep:
  - { host_pair: [dgx-001, dgx-002], rail: 0, msg_size: 64,     qp: 1,  bw_gbps: 1.3 }
  - { host_pair: [dgx-001, dgx-002], rail: 0, msg_size: 65536,  qp: 4,  bw_gbps: 98.4 }
  - ...
thresholds:
  - { metric: bw_gbps, msg_size: 65536, qp: 4, min: 90.0, source: "vendor-spec-nd-h100.pdf v1.3 p12" }
pass_count: 5112
fail_count: 8
fail_hosts: [dgx-317, dgx-317, dgx-317, dgx-317, dgx-512, dgx-512, dgx-512, dgx-512]
verdict: fail
remediation: "dgx-317, dgx-512 → hand-back to vendor; see hand-back packet"
```

Three properties matter.

- **Every reported number has a threshold with a cited source.** "Min 90 Gbps at 64K message, 4 QP, per vendor spec" is what the next reviewer disagrees with, not the interpretation.
- **Every failure names a host, not a statistic.** "One rank slow" is a bug in someone else's post-mortem; "dgx-317 and dgx-512 under-perform at the 64K / 4QP corner" is actionable.
- **The verdict is derived, not opinion.** A tool reads the results YAML and emits `pass` / `fail` / `fail_with_handback`. No one eyeballs a chart to decide whether the pod ships.

Chapter 6 is the full acceptance-gate chapter; this is the evidence-shape that it will insist on.

## Protocol lifecycle

A burn-in protocol has a lifecycle, not a release date. At minimum:

1. **Initial authoring** — before the first pod lands. This is Exercise 1 of this module. Draft the sweep, cite the thresholds, write the sign-off packet template.
2. **First-pod calibration** — the initial run on the first real pod will surface threshold values that were "roughly spec" but need concrete numbers. Update the thresholds; version-bump the protocol.
3. **Per-pod execution** — every subsequent pod runs the current protocol. No edits to the protocol are allowed during a pod's run; the run is a signed-off reproducible artefact.
4. **Gate promotion** — every confirmed field incident with a counter signature is promoted into the protocol as a new gate (Chapter 10). The protocol grows over time; this is the central feedback loop of the role.
5. **Deprecation** — tools go end-of-life (e.g., legacy `cuda_perftest`); the protocol migrates to the replacement (`nvbandwidth`). This is a version bump, not a silent change.

The protocol is tracked in a repository. Thresholds are in YAML. Scripts are in `bash` or `python`. Results from every run are archived. Approval of a pod is a git-signed tag.

## Where burn-in sits relative to vendor acceptance

Vendor acceptance tests validate the *hardware against the vendor spec*. Your burn-in validates the *integrated system against your SLO*. The two overlap but do not substitute for each other.

| Concern | Vendor | Operator (this module) |
|---|---|---|
| Per-GPU memory ECC | ✓ | optional spot-check |
| NVLink bandwidth per pair | ✓ | ✓ (recheck) |
| Per-HCA line rate | ✓ | ✓ (recheck) |
| Node-pair RDMA throughput | partial | ✓ |
| Cluster-wide NCCL AllReduce busbw | no | ✓ |
| 24-hour MLPerf training stability | no | ✓ |
| Rail-level ECMP balance | no | ✓ |
| Storage-fabric bandwidth under training IO | no | ✓ |
| Topology label correctness (`topology.conf` vs ibnetdiscover) | no | ✓ |

The right default: **trust the vendor's Tier-1 results for hardware component health, re-verify everything integrated.** You are not insulting the vendor by rerunning `nvbandwidth`; you are producing a reproducible artefact in your tool, versioned with your cluster, that you can point at six months from now when a fault appears.

## Who owns what — the boundary with SRE

The `ai-infra-sre` peer owns:

- **SLO targets** — what step-time, what AllReduce p99, what job failure rate the protocol aims at.
- **Error-budget policy** — what the cluster is permitted to spend before launch-gating kicks in.
- **The on-call rotation and incident declaration** — when a user complaint becomes an incident.

This module owns:

- **The burn-in protocol** — the layered sweep, the thresholds, the sign-off packet.
- **The fabric-side incident triage** — how we walk from "step time regressed" to "port 17 on leaf-07."
- **The fabric contribution to the post-mortem** — the counter chain, the chosen remediation, the proposed new gate.

The two meet in Chapter 10's joint post-mortem template. Failing to keep the boundary explicit — "who declared the incident?" "who signs the RCA?" — is the single most common operational failure mode in this role, and the thing Chapter 10 defends against.

## Common framing mistakes

- **"Benchmarking vs qualification."** They are not synonyms. Benchmarking produces a number to publish; qualification produces a pass / fail decision against a threshold. The benchmarks in Tier 4 are *inputs* to qualification; they are not qualification themselves.
- **"One big MLPerf run is sufficient."** It is not. MLPerf can pass with one slow node that gets amortised in a long reduce; Tier 3 catches that node; Tier 4 does not. The MLPerf number is comforting, not diagnostic.
- **"The vendor already ran this."** The vendor ran the hardware test on the chassis before it shipped. They did not run your version of CUDA / NCCL / IB driver / scheduler on your cluster labels. The vendor's number gives you confidence the hardware is not defective; it does not give you confidence the integrated system is ready.
- **"We don't need soak if the short-sweep is clean."** A fabric that fails after 90 minutes of thermal rise is a common fault class. Soak is non-optional. Budget for it.
- **"Incidents are a separate practice."** They are the same practice, re-run under pager pressure on a running pod. If your burn-in protocol is clean, your incident triage will be fast; if your burn-in protocol has gaps, your incident triage will re-discover the gap in anger.

## Summary

- Burn-in is the operator's bounded, reproducible, falsifiable pass / fail decision that a new pod is ready for users.
- Four tiers, bottom-up: intra-node (Tier 1), inter-node (Tier 2), collective (Tier 3), end-to-end (Tier 4). No tier runs until the one below it passes.
- Two sweep dimensions: **scale** (message size, QP count, node count) and **duration** (short sweep, soak, 24-hour).
- Every tier emits a machine-readable results file and a verdict derived from cited thresholds — no eyeballing.
- The protocol has a lifecycle: initial authoring → first-pod calibration → per-pod execution → gate promotion from confirmed incidents → tool-deprecation migrations.
- Vendor acceptance validates the hardware against the vendor spec; operator burn-in validates the integrated system against the SLO; they are not substitutes.
- The SRE peer owns SLO and error budget; this module owns the protocol, the gate, and the fabric contribution to the post-mortem. Chapter 10 is the seam.

Chapter 2 is the Tier 1 mechanics — what `nvbandwidth` and `p2pBandwidthLatencyTest` actually measure and what a bad matrix looks like.
