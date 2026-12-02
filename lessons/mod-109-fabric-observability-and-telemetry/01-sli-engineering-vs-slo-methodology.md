# SLI Engineering vs SLO Methodology — What This Module Owns

A training run is slow. Loss has not blown up, gradients are finite, the pipeline parallel group has not hung. But the step time crept from 1.8 s to 2.4 s over an hour and the loss curve is now lagging the schedule by about 15%. Who do you page, and what counter do you ask them to look at?

That is the only question this module is for. The AI network engineer's job in this scenario is **not** "write the SLO" and **not** "run the on-call rotation that consumes it" — those belong to the `ai-infra-sre` peer (level 35, SRE family). This module's job is the **fabric side of the signal**: the catalogue of numbers that *mean something*, measured at the right rate, correlated to the right event, pushed into a pipeline that the SRE peer can turn into an SLO and that the on-call rotation can read at 3 a.m. with confidence.

Primary references for the SRE boundary:

- Google SRE Workbook, Chapter 2 "Implementing SLOs" — [sre.google/workbook/implementing-slos](https://sre.google/workbook/implementing-slos/). The SLI → SLO → error-budget distinction is theirs.
- Google SRE Book, Chapter 4 "Service Level Objectives" — [sre.google/sre-book/service-level-objectives](https://sre.google/sre-book/service-level-objectives/).

## SLI vs SLO vs error budget — the only terminology distinction that matters here

The three words get used interchangeably in incident retros; they are not interchangeable.

| Term | What it is | Who owns it (this track) |
|---|---|---|
| **SLI** (Service Level Indicator) | A measured numeric quantity that reflects user-visible correctness or performance of a specific aspect of the service. "Rate of CRC errors on port X per minute." | **This module** (`ai-network-engineer`). |
| **SLO** (Service Level Objective) | A target for an SLI over a rolling window: "CRC rate < 10⁻¹² bits per leaf port, 99.9% of 5-min windows over 30 days." | `ai-infra-sre` peer. |
| **Error budget** | `(1 − SLO target) × window length` = how much you are *allowed* to be bad. Consumed when SLO breaks; blocks launches when depleted. | `ai-infra-sre` peer. |

Analogy: this module is the lab that calibrates the thermometer and installs it. The SRE peer is the doctor who decides what temperature is a fever, what the escalation is, and how many fever-days per month warrants a specialist. A doctor without a thermometer guesses. A thermometer without a doctor is a decoration.

The common mistake is to *conflate* them. "Our link-flap SLI is 99.9%" is a category error — SLIs are not percentages; the SLO on the SLI is. "We breached the CRC SLO" is correct. "We breached the CRC SLI" is not.

## Why AI fabrics need a different catalogue

A standard Ethernet-shop SLI catalogue — uptime, average packet loss, interface error rate — misses almost everything that *actually* matters on an AI fabric. Three reasons:

### 1. The payload is collective, not request/response

On a web-serving fabric, user impact is "my request failed" or "my request was slow." A single flow. On an AI fabric, the user is an NCCL AllReduce ring with 1024 participants and the impact is *tail-latency sensitivity*: the collective takes as long as the slowest link in the ring. A fabric that averages 99.99% loss-free is fine for request/response; it is *crippling* for a straggler-sensitive collective, where one bad link on one leaf takes the whole 1024-GPU step down.

The SLI catalogue therefore has to be **per-link** and **per-TC**, not aggregated. "Mean fabric loss" is useless; "worst-leaf-port CRC rate in the last minute" is diagnostic.

### 2. The lossless substrate has new failure modes

RoCE and InfiniBand are lossless by design. Lossless means the substrate pushes back — PFC XOFF propagates upstream, buffers fill, and *latency* becomes the primary user-visible pathology rather than packet loss. The SLI catalogue needs counters for:

- **Pause duration per class** — how long priority 3 spent in XOFF in the last minute. On a healthy fabric this is near zero. Sustained nonzero pause on TC3 under NCCL load means the DCQCN tuning (`mod-107` Chapter 2) is wrong, and the step time is rising because the fabric is intermittently frozen.
- **ECN mark rate and CNP generation rate** — the *working* signal of healthy congestion control. A fabric that marks ECN at ~0.1–1% of packets under load is in the goldilocks zone; zero marks + nonzero PFC is PFC-hot; many marks + zero PFC is the goldilocks zone or the fabric is not actually under load.
- **Adaptive-routing reroute events** — how often the switch re-chose an output port because the originally selected port was congested. A healthy adaptive-routing fabric sees modest reroute counts under load; sudden spikes tell you a specific link or path pair has gone bad.

None of these SLIs exist in a classical datacentre-Ethernet catalogue.

### 3. The user-visible signal lives in the application, not the switch

A classical fabric's SLI catalogue ends at the switch counters. On an AI fabric, the SLO that matters — "a training step completes in < X seconds, 99.9% of the time" — is measured *in NCCL* or on the GPU, not at the switch. So the catalogue has to extend end-to-end:

- **NCCL collective-tail latency** — p99 completion time of AllReduce / AllGather across a ring, per message size, per training job. This is the SLI the SRE peer puts an SLO on. The fabric's job is to ensure it stays low; **measuring** it (dumping the per-collective time histogram) belongs to this module's pipeline.
- **NCCL hang signature** — proxy-thread stall patterns, no-progress timers. A collective that hangs for more than the training job's deadlock-detection threshold is a hard failure, and the hang signature (which rank, which collective, which message size, which fabric path) is this module's deliverable.

A fabric team that only owns switch counters cannot answer "why is training slow." A fabric team that owns the full stack of SLIs — switch + NIC + OS + GPU + NCCL — can.

## The ownership split with `ai-infra-sre`

The `ai-infra-sre` peer (level 35, SRE family) is this module's primary consumer. The split is:

```
┌───────────────────────────────────────────────────────┐
│  ai-infra-sre (peer, level 35)                        │
│  ─────────────────────────────                        │
│  • Picks which SLIs promote to SLOs                   │
│  • Sets per-SLO targets (99.9% / 99.99% / etc.)       │
│  • Defines the rolling window (24h / 7d / 30d)        │
│  • Runs error-budget policy + launch gating           │
│  • Owns on-call rotation + playbook structure         │
│                                                       │
│      ┌──────────────────────────────────────────┐     │
│      │  ai-network-engineer (this module)        │    │
│      │  ─────────────────────────────            │    │
│      │  • Designs the SLI catalogue              │    │
│      │  • Defines per-SLI thresholds             │    │
│      │  • Owns the telemetry pipeline:           │    │
│      │      UFM / NetQ / DOCA / gNMI /           │    │
│      │      Prometheus / DCGM / INT              │    │
│      │  • Correlates fabric signal cross-layer   │    │
│      │  • Delivers the signal; does not define   │    │
│      │    the SLO target                         │    │
│      └──────────────────────────────────────────┘     │
└───────────────────────────────────────────────────────┘
```

Concretely, the handoff is a **catalogue document** this module delivers to `ai-infra-sre`:

- Each SLI: name, definition, measurement source, measurement rate, aggregation window, thresholds (critical / warning / normal), known-good range, false-positive modes, alert-chaining notes.
- A per-SLI pointer: where in the pipeline this metric lives (dashboard, Prometheus series name, UFM counter, NCCL log field).
- Known correlations: "if SLI-A fires, check SLI-B first." (These are the cross-layer correlations Chapter 6 teaches.)

The SRE peer takes the catalogue, picks ~10–20 SLIs to promote to SLOs, writes targets, and runs the error-budget policy. Chapter 7 closes with the full handoff-doc template.

## The three failure modes a bad SLI catalogue causes

A poorly designed catalogue produces three distinct outages. Avoiding them is the practical purpose of the next six chapters.

### Failure mode 1: alert fatigue from per-port counters

Rolling up link-flap, CRC, PortRcvDiscards as individual alerts across 10,000 ports produces a noise wall. The on-call rotation turns the alerts off and misses the one real event. The fix is **thresholded aggregation**: the SLI is "count of ports with CRC rate > T in the last 5 min," not "every port's CRC rate." The threshold `T` and the aggregator are *this module's engineering choice*. Chapter 2 is the catalogue of thresholds.

### Failure mode 2: training is slow and nobody knows where to look

NCCL tail-latency rose, PFC counters are elevated on three leaves, link-flap is zero, symbol-error is low. Which is the cause? Without cross-layer correlation (Chapter 6), the on-call engineer runs five queries in series and gets to the right answer in 90 minutes. With correlation, the dashboard links NCCL tail → PFC class → specific port in one view and the right answer is 90 seconds.

### Failure mode 3: telemetry gaps nobody noticed

UFM is running on the IB fabric; NetQ is running on the Spectrum-X leaf; DCGM is running on the GPU hosts. Each is a working pipeline *in isolation*. But the aggregator (Prometheus? a vendor dashboard? Grafana?) misses the fact that NetQ emits priorities as `prio_0..prio_7` and UFM emits them as `VL0..VL15`, so a correlation query that expects a single schema silently produces wrong joins. The fix: **one schema, one timebase, one aggregator**. Chapters 3 and 4 are the pipeline construction that makes this true.

## What this module does cover

The remaining chapters:

| Chapter | Topic | Primary objective it serves |
|---|---|---|
| 2 | The SLI catalogue with per-SLI thresholds | Design the catalogue |
| 3 | Platform-native telemetry: UFM, NetQ, DOCA | Build the pipeline (vendor side) |
| 4 | Vendor-neutral streaming: gNMI/OpenConfig, Prometheus, DCGM | Build the pipeline (open side) |
| 5 | Flow telemetry: sFlow, IPFIX, INT/P4 | Engineer flow-based telemetry |
| 6 | Cross-layer correlation | Correlate NCCL → port |
| 7 | Boundary with `ai-infra-sre` | Cite the SLI/SLO contract |

## What this module does *not* cover

- **Error-budget policy, SLO target setting, on-call rotation design.** `ai-infra-sre` peer owns these. Chapter 7 cites the handoff; the SLO design methodology belongs to the Google SRE Workbook and your org's SRE playbook, not to this module.
- **Training-job performance tracing (Nsight Systems, PyTorch Profiler at the app layer).** `training-pipeline-engineer` peer (the one `mod-108` named) owns the training-side profiling surface. This module exposes the fabric-side signals that profile consumers correlate with.
- **Incident response playbooks for the pathologies these SLIs surface.** `mod-112-qualification-benchmarks-and-incident-response` writes those; this module provides the triggers.
- **Security auditing + tenant isolation of the telemetry pipeline itself.** `mod-110-fabric-security-and-multi-tenant-isolation` owns multi-tenant isolation of telemetry.

## Summary

- An **SLI** is a measured quantity; an **SLO** is a target on the SLI; an **error budget** is the allowance for breaking the SLO. This module owns the SLI side; `ai-infra-sre` peer owns SLO + error budget.
- AI fabrics need a *different* SLI catalogue than classical fabrics — because the payload is collective (straggler-sensitive, per-link), the substrate is lossless (new pause/mark-based failure modes), and the user-visible signal lives in the application (NCCL), not the switch.
- The handoff to `ai-infra-sre` is a **catalogue document** — per-SLI name, source, rate, threshold, aggregation, known correlations. Chapter 7 is the full template.
- A bad catalogue produces three distinct outage classes: alert fatigue, "slow training with no signal," and silent telemetry gaps. The next six chapters are engineered to prevent each.

Chapter 2 is the catalogue itself.
