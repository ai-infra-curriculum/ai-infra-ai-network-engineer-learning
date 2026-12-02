# mod-103 — InfiniBand Fabric Engineering (NDR / XDR, Quantum, UFM, SHARP)

**Estimated effort:** 18 hours.
**Role:** AI Network Engineer (level 35, AI Infrastructure family).
**Prerequisite modules:**
- [`mod-101-ai-cluster-network-position-and-fundamentals`](../mod-101-ai-cluster-network-position-and-fundamentals/) — the five-fabric mental model and the role's position on the ladder.
- [`mod-102-intra-node-gpu-fabric-nvlink-nvswitch`](../mod-102-intra-node-gpu-fabric-nvlink-nvswitch/) — the intra-node GPU fabric; Chapter 4 (GPUDirect RDMA) is the PCIe-side plumbing this module consumes.

## What this module does

`mod-102` ended at the HCA. This module **starts** at the HCA and goes to engineering depth on the InfiniBand inter-node fabric. By the end you will:

- Read the **IBTA InfiniBand Architecture Specification** as an engineer — the link layer, transport layer, QP types (RC / UC / UD / XRC), service levels, VLs, MTU classes, and link rate generations (EDR / HDR / NDR / XDR).
- Qualify an IB link end-to-end on real silicon — **ConnectX HCA operation**, OFED / rdma-core / verbs stack, memory-region registration, `nvidia_peermem`, perftest.
- Operate a **subnet manager** — OpenSM and UFM, routing algorithms (ftree / up-down / torus-2QoS / DFSSSP), SM failover, the configuration knobs that actually matter.
- Engineer **SHARP** in-network reduction — SHARPv3 trees, SAT (Streaming Aggregation Trees), NCCL integration, aggregation-group sizing.
- Engineer **multi-tenant isolation** with partition keys (pKeys) and service levels, including the HCA + switch enforcement model.
- Diagnose at **fluency** — `ibdiagnet`, `perfquery`, `mlxlink`, `mst`, `flint`, PortCounters / PerfMgr, the symbol-error / FEC / `PortRcvDiscards` interpretation.
- Hold the **boundary with `ai-infra-sre`** (peer, level 35): fabric diagnosis is yours; incident command is theirs; joint ownership lives in the runbook.

This is the longest single-fabric deep-dive in the track. Every subsequent module (`mod-104` through `mod-113`) assumes these primitives.

## Lecture chapters

1. [`01-ibta-architecture-spec.md`](01-ibta-architecture-spec.md) — Reading the IBTA spec as an engineer. Layer cake, link rates, LIDs, VLs, SLs, MTU classes, QP service types, pKeys at first mention.
2. [`02-ib-data-plane-ofed-rdma-core-perftest.md`](02-ib-data-plane-ofed-rdma-core-perftest.md) — ConnectX HCA, OFED / rdma-core / verbs, MR registration, `nvidia_peermem`, perftest qualification run, the five-command operational scan.
3. [`03-subnet-manager-opensm-ufm.md`](03-subnet-manager-opensm-ufm.md) — OpenSM and UFM as subnet-manager implementations; routing engines (ftree, dfsssp, updn, torus-2QoS); SM election and failover; the six knobs that matter.
4. [`04-sharp-in-network-reduction.md`](04-sharp-in-network-reduction.md) — SHARPv3, SAT, aggregation-group sizing, NCCL CollNet integration, failure modes.
5. [`05-pkey-and-service-level-isolation.md`](05-pkey-and-service-level-isolation.md) — Partition keys and service levels; HCA + switch enforcement; `partitions.conf` and SL-to-VL mapping; the per-tenant partition workflow.
6. [`06-ib-diagnostics-and-counters.md`](06-ib-diagnostics-and-counters.md) — The diagnostic toolbox — `ibdiagnet`, `perfquery`, `mlxlink`, `mst`, `flint`, `mlxconfig`; the ten PortCounters that matter; the 90-second scan and the canonical triage order.
7. [`07-boundary-with-ai-infra-sre.md`](07-boundary-with-ai-infra-sre.md) — The chord with `ai-infra-sre`: joint ownership of runbooks, SLOs, incident command, change management, chaos engineering, post-mortems; the four-sentence handoff.

## Exercises

- [`exercise-01-ibta-spec-readthrough-with-annotations.md`](exercises/exercise-01-ibta-spec-readthrough-with-annotations.md) — Engineer's annotation guide for a targeted read of the IBTA spec.
- [`exercise-02-ofed-rdma-core-and-perftest-qualification.md`](exercises/exercise-02-ofed-rdma-core-and-perftest-qualification.md) — Full per-link qualification report with a durable CSV baseline.
- [`exercise-03-opensm-vs-ufm-subnet-manager-operation.md`](exercises/exercise-03-opensm-vs-ufm-subnet-manager-operation.md) — OpenSM vs. UFM operational dossier with a Pod R config and Pod P policy outline.
- [`exercise-04-sharp-in-network-reduction-configuration.md`](exercises/exercise-04-sharp-in-network-reduction-configuration.md) — SHARP enablement checklist, on-vs-off evaluation, aggregation-group sizing.
- [`exercise-05-pkey-and-partition-isolation-drill.md`](exercises/exercise-05-pkey-and-partition-isolation-drill.md) — Three-tenant partition design, positive and negative isolation tests, audit trail.
- [`exercise-06-ib-diagnostics-and-counter-triage.md`](exercises/exercise-06-ib-diagnostics-and-counter-triage.md) — Simulated incident triage, four-sentence handoff, runbook entry, post-mortem skeleton.
- [`exercise-07-fabric-routing-engine-comparison.md`](exercises/exercise-07-fabric-routing-engine-comparison.md) — Routing engine design-review memo for one of four reference topologies.

Solutions for the exercises live in the paired [`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) repository and are authored separately.

## Labs and quizzes

- [`labs/`](labs/) — long-form hands-on labs (scaffolded).
- [`quizzes/`](quizzes/) — knowledge checks (scaffolded; authored under the autonomous fill-in loop).

## Resources

- [`resources.md`](resources.md) — curated primary references for the chapters and exercises.

## How to work through it

Suggested path (18 hours):

1. **Hours 1–3.** Read Chapter 1. Do `exercise-01` (spec annotations).
2. **Hours 3–6.** Read Chapter 2. Do `exercise-02` (perftest qualification). This exercise needs a live pair of HCAs if at all possible — book the hardware now.
3. **Hours 6–9.** Read Chapter 3. Do `exercise-03` (SM dossier).
4. **Hours 9–11.** Read Chapter 4. Do `exercise-04` (SHARP evaluation).
5. **Hours 11–13.** Read Chapter 5. Do `exercise-05` (partition isolation drill).
6. **Hours 13–16.** Read Chapter 6. Do `exercise-06` (triage + runbook). This is the longest exercise; it synthesises everything above.
7. **Hours 16–17.** Read Chapter 7. Revisit `exercise-06`'s handoff writeup with the Chapter 7 framework in mind.
8. **Hour 18.** Do `exercise-07` (routing engine design review) — a capstone-style design exercise.

If you finish early, start reading [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — the Ethernet-side compare-point to this module.

## What comes next

- [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — the Ethernet-side deep-dive. Many of the Chapter 6 diagnostic habits transfer; the congestion-control story diverges sharply.
- [`mod-105-collective-communication-engineering`](../mod-105-collective-communication-engineering/) — NCCL / RCCL / MSCCL depth. Chapter 4 (SHARP) is the bridge.
- [`mod-106-topology-and-rail-engineering`](../mod-106-topology-and-rail-engineering/) — the physical fat-tree design that Chapter 3's `ftree` engine consumes.
- [`mod-107-congestion-control-and-routing`](../mod-107-congestion-control-and-routing/) — adaptive routing on top of the SM's static LFT.
- [`mod-109-fabric-observability-and-telemetry`](../mod-109-fabric-observability-and-telemetry/) — the SLI/SLO catalogue that Chapter 6's ad-hoc counters feed.
- [`mod-110-fabric-security-and-multi-tenant-isolation`](../mod-110-fabric-security-and-multi-tenant-isolation/) — the full multi-tenant story on top of Chapter 5's pKey primitive.
- [`mod-112-qualification-benchmarks-and-incident-response`](../mod-112-qualification-benchmarks-and-incident-response/) — pod-wide qualification and incident playbooks that use Chapter 2's per-link baseline as a building block.
