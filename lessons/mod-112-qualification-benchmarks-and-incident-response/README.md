# mod-112-qualification-benchmarks-and-incident-response: Fabric Qualification, Benchmarking, and AI-Specific Incident Response

**Estimated effort:** 14 hours.
**Role:** AI Network Engineer (level 35, AI Infrastructure family).
**Prerequisite modules:**

- [`mod-101-ai-cluster-network-position-and-fundamentals`](../mod-101-ai-cluster-network-position-and-fundamentals/) — the five-fabric model qualification validates.
- [`mod-102-intra-node-gpu-fabric-nvlink-nvswitch`](../mod-102-intra-node-gpu-fabric-nvlink-nvswitch/) — NVLink / NVSwitch physics that Chapter 2's intra-node burn-in exercises.
- [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) — IB PortCounters, SM, SMPs that Chapters 3 and 7 pull signal from.
- [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — PFC, ECN, DCB counters Chapter 8 correlates against.
- [`mod-105-collective-communication-engineering`](../mod-105-collective-communication-engineering/) — NCCL internals and env variables Chapters 4 and 7 build on.
- [`mod-106-topology-and-rail-engineering`](../mod-106-topology-and-rail-engineering/) — rail / leaf / spine labels straggler-identification depends on.
- [`mod-107-congestion-control-and-routing`](../mod-107-congestion-control-and-routing/) — DCQCN tuning whose misconfiguration Chapter 8 diagnoses.
- [`mod-109-fabric-observability-and-telemetry`](../mod-109-fabric-observability-and-telemetry/) — the SLI catalogue and correlation protocol every chapter re-uses.
- [`mod-111-scheduler-and-platform-integration`](../mod-111-scheduler-and-platform-integration/) — the launcher stack under which burn-in and incident reproduction run.

## What this module does

A new 4,096-GPU pod lands on the floor. The vendor says it meets spec. Your training team will not run on it until you — the AI network engineer — can sign off. The sign-off is an artefact: a burn-in protocol whose pass / fail output stands up to engineering review, product review, and (where regulated) regulator review. Six months later the same pod will develop an incident; incident response is the same discipline run under pager-time pressure.

This module teaches both. It teaches the burn-in protocol — the layered qualification sweep every new pod must pass — and the three incident-response playbooks (NCCL hang, RoCE microburst, silent data corruption) that dominate AI-fabric pager traffic. It teaches the acceptance gate: the pass / fail rules, the hand-back-to-vendor criteria, and the straggler-identification step that decides whether a short-of-spec node ships or goes back. And it teaches the feedback loop: every confirmed incident regression gets a permanent gate added to the burn-in, so the next pod cannot ship the same bug.

By the end you will:

- **Author a burn-in protocol** for a new AI cluster across four layers — intra-node (`nvbandwidth`, `cuda-samples/p2pBandwidthLatencyTest`), inter-node (`perftest`'s `ib_write_bw` / `ib_read_bw` / `ib_send_bw` / `ib_write_lat` across message sizes and QP counts), collective (`nccl-tests` `all_reduce_perf` / `all_gather_perf` / `reduce_scatter_perf` / `broadcast_perf` / `sendrecv_perf` at multiple node counts), and end-to-end (OSU microbenchmarks, MLPerf Training, MLPerf HPC, HPL / HPL-MxP, HPCG).
- **Engineer the acceptance gate** — pass / fail thresholds grounded in vendor spec, the straggler-identification pass that catches the one slow node in the pod, link-level qualification (bit-error rate, symbol errors, retrain counts), and the hand-back-to-vendor criteria that keep you from accepting a short-of-spec node.
- **Diagnose NCCL hangs end-to-end** — reproduce with `nccl-tests` + `NCCL_DEBUG=INFO`, pin to the specific collective and rank pair with the PyTorch Flight Recorder or NCCL async-error trace, cross-check with Nsight Systems, map to IB counter signatures (symbol errors, `PortRcvDiscards`) or RoCE evidence (PFC pause storms, CNP spikes), and decide between fabric / software / GPU root cause.
- **Diagnose RoCE microbursts** — map NCCL tail-latency outliers to specific port ECN mark rates and PFC pause durations using UFM, NetQ, or gNMI telemetry, and produce a fixed-vs-flapping-link decision that triages between config change and physical remediation.
- **Diagnose silent data corruption and link-level errors** — DCGM XID codes, HCA counters, forward-error-correction (FEC) counters, link retrain events, mapped to joint SRE / vendor-engagement actions.
- **Author post-mortems jointly with `ai-infra-sre`** (peer, level 35) that survive engineering, product, and (where applicable) regulator review; feed every confirmed regression into the burn-in protocol as a permanent gate so the fault class cannot re-ship.

This module does not replace vendor qualification or compliance certification; it is the *operator's* qualification layered on top. It does not design new benchmarks; it integrates the industry-standard ones. And it does not set the SLOs — the SRE peer owns those; see Chapter 10 for the boundary.

## Lecture chapters

1. [`01-burn-in-philosophy-and-protocol-shape.md`](01-burn-in-philosophy-and-protocol-shape.md) — Why burn-in exists; the four layered tiers (intra-node → inter-node → collective → end-to-end); the two sweep dimensions (scale and duration); the pass/fail evidence contract.
2. [`02-intra-node-burn-in-nvbandwidth-and-p2pbandwidthlatency.md`](02-intra-node-burn-in-nvbandwidth-and-p2pbandwidthlatency.md) — NVLink / NVSwitch validation; `nvbandwidth` matrices, `p2pBandwidthLatencyTest`, the DGX-class baseline numbers, and how to spot a bad NVSwitch or a degraded NVLink lane.
3. [`03-inter-node-burn-in-perftest-sweep.md`](03-inter-node-burn-in-perftest-sweep.md) — `perftest` fundamentals (`ib_write_bw`, `ib_read_bw`, `ib_send_bw`, `ib_write_lat`), the message-size / QP-count sweep matrix, multi-rail parallel runs, and reading the host and HCA counters alongside the bandwidth number.
4. [`04-collective-burn-in-nccl-tests.md`](04-collective-burn-in-nccl-tests.md) — `nccl-tests` at 2 / 4 / 8 / 16 / 32 / N nodes; AllReduce / AllGather / ReduceScatter / Broadcast / SendRecv; algbw / busbw distinction; the shape of a clean curve vs a straggler-contaminated one.
5. [`05-end-to-end-burn-in-mlperf-hpl-hpcg-osu.md`](05-end-to-end-burn-in-mlperf-hpl-hpcg-osu.md) — OSU microbenchmarks, MLPerf Training, MLPerf HPC, HPL and HPL-MxP, HPCG; what each tests, published rules and reference baselines, and how they close the acceptance envelope.
6. [`06-acceptance-gate-thresholds-and-handback.md`](06-acceptance-gate-thresholds-and-handback.md) — Vendor-spec thresholds, the straggler-identification pass, link-level qualification (BER, symbol-error, retrain count), the hand-back-to-vendor criteria, and the sign-off packet format.
7. [`07-nccl-hang-triage-end-to-end.md`](07-nccl-hang-triage-end-to-end.md) — Reproducing hangs with `NCCL_DEBUG=INFO` + Flight Recorder; pinning to collective + rank pair; the IB vs RoCE signature table; Nsight Systems cross-check; the fabric / software / GPU decision.
8. [`08-roce-microburst-triage.md`](08-roce-microburst-triage.md) — Tail-latency outliers correlated to port ECN mark rate and PFC pause duration; UFM / NetQ / gNMI query recipes; the fixed-vs-flapping-link decision tree.
9. [`09-silent-data-corruption-and-link-level-errors.md`](09-silent-data-corruption-and-link-level-errors.md) — DCGM XIDs, HCA / NIC counters (`symbol_error_counter`, `port_rcv_errors`, local link integrity), FEC uncorrectable blocks, link retrain events, and the joint SRE / vendor-engagement playbook.
10. [`10-joint-postmortem-with-sre-and-feedback-loop.md`](10-joint-postmortem-with-sre-and-feedback-loop.md) — Writing the fabric contribution to a post-mortem; the review audiences (engineering, product, regulator); the gate-authoring step that promotes every confirmed regression to a permanent burn-in check.

## Exercises

1. [`exercise-01-burn-in-protocol-authoring-for-a-new-cluster.md`](exercises/exercise-01-burn-in-protocol-authoring-for-a-new-cluster.md) — Author the full four-tier burn-in protocol for a specified reference cluster, with pass/fail thresholds and sign-off packet template. **2 hours.**
2. [`exercise-02-perftest-and-nccl-tests-sweep-automation.md`](exercises/exercise-02-perftest-and-nccl-tests-sweep-automation.md) — Build the automation that drives `perftest` across (message-size × QP-count × rail) and `nccl-tests` across (collective × node-count × message-size); emit a machine-readable results file and a reviewer-friendly report. **2 hours.**
3. [`exercise-03-mlperf-and-hpl-acceptance-gate-drill.md`](exercises/exercise-03-mlperf-and-hpl-acceptance-gate-drill.md) — Run an HPL / HPL-MxP / HPCG triple on a captured dataset; author an acceptance gate that weighs end-to-end efficiency against the vendor-spec envelope and renders a pass / fail / needs-handback verdict. **2 hours.**
4. [`exercise-04-nccl-hang-reproduction-and-triage-drill.md`](exercises/exercise-04-nccl-hang-reproduction-and-triage-drill.md) — Given a captured (or synthesised) hang scenario, walk the Chapter 7 protocol end-to-end, pin the root cause, and produce the vendor-engagement artefact. **2 hours.**
5. [`exercise-05-roce-microburst-triage-drill.md`](exercises/exercise-05-roce-microburst-triage-drill.md) — Given tail-latency + port-telemetry traces, correlate to the offending port, and author the fixed-vs-flapping decision with acceptance evidence. **2 hours.**
6. [`exercise-06-silent-data-corruption-triage-drill.md`](exercises/exercise-06-silent-data-corruption-triage-drill.md) — Given a DCGM XID trace + HCA counter deltas + FEC history, triage a silent-data-corruption candidate and produce the quarantine + RMA decision packet. **2 hours.**
7. [`exercise-07-joint-postmortem-with-sre-and-vendor.md`](exercises/exercise-07-joint-postmortem-with-sre-and-vendor.md) — Author the fabric contribution to a joint post-mortem (with SRE peer and vendor); promote the confirmed regression into a new burn-in gate. **2 hours.**

Solutions for the exercises live in the paired [`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) repository and are authored separately.

## Labs and quizzes

- [`labs/`](labs/) — long-form hands-on labs (scaffolded; authored on a subsequent autonomous cycle).
- [`quizzes/`](quizzes/) — knowledge checks (scaffolded; authored under the autonomous fill-in loop).

## Resources

- [`resources.md`](resources.md) — primary references: `nvbandwidth`, `cuda-samples`, `perftest`, `nccl-tests`, OSU benchmarks, MLPerf Training / HPC rules, HPL / HPL-MxP, HPCG, DCGM, NCCL documentation, PyTorch Flight Recorder, Nsight Systems, UFM, NetQ, IBTA PortCounters, IEEE 802.3 FEC references.

## How to work through it

Suggested path (14 hours):

1. **Hour 1.** Read Chapter 1. The four-tier structure and the sweep-dimension framing are the frame everything else fits into.
2. **Hours 1–3.** Read Chapters 2 and 3 (intra-node, inter-node). Start Exercise 2 (the sweep automation) — it will be the most-reused deliverable.
3. **Hours 3–5.** Read Chapters 4 and 5 (collective, end-to-end). Finish Exercise 2.
4. **Hours 5–7.** Read Chapter 6 (acceptance gate). Do Exercise 1 (burn-in protocol authoring) and Exercise 3 (MLPerf / HPL drill).
5. **Hours 7–9.** Read Chapter 7 (NCCL hang). Do Exercise 4 (hang drill). Where possible, pair with someone from your SRE peer org — the handoff practice is half the point.
6. **Hours 9–11.** Read Chapter 8 (microburst). Do Exercise 5 (microburst drill).
7. **Hours 11–13.** Read Chapter 9 (silent data corruption). Do Exercise 6 (SDC drill).
8. **Hours 13–14.** Read Chapter 10 (post-mortem). Do Exercise 7 (joint post-mortem). Produce the gate-promotion artefact that closes the loop.

If you finish early, start reading [`mod-113-cross-functional-program-and-vendor-engagement`](../mod-113-cross-functional-program-and-vendor-engagement/) — vendor engagement on counter deficiencies and roadmap items this module's incidents surfaced.

## What comes next

- [`mod-113-cross-functional-program-and-vendor-engagement`](../mod-113-cross-functional-program-and-vendor-engagement/) — the vendor-facing half of hand-back and roadmap engagement. Chapter 6's hand-back criteria and Chapter 9's RMA packet are the inputs.

## The peer boundary at a glance

```
┌──────────────────────────────────────────────────────────┐
│  ai-infra-sre (peer, level 35)                           │
│  ─ Owns SLO targets + error-budget policy                 │
│  ─ Runs the on-call rotation and incident declaration     │
│  ─ Owns the post-mortem review calendar                   │
│  ─ Closes the incident; publishes the report              │
│                                                           │
│      ┌─────────────────────────────────────────────┐      │
│      │  ai-network-engineer (this module)          │      │
│      │  ─ Owns the burn-in protocol                │      │
│      │  ─ Owns the acceptance gate + hand-back      │      │
│      │  ─ Drives fabric-side incident triage        │      │
│      │  ─ Authors the fabric contribution to       │      │
│      │    the post-mortem                           │      │
│      │  ─ Promotes every confirmed regression       │      │
│      │    into a permanent burn-in gate             │      │
│      └─────────────────────────────────────────────┘      │
└──────────────────────────────────────────────────────────┘
```

Chapter 10's joint post-mortem template is the operational seam.
