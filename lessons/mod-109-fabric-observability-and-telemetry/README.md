# mod-109-fabric-observability-and-telemetry: Fabric Observability, Telemetry, and SLI Engineering

**Estimated effort:** 12 hours.
**Role:** AI Network Engineer (level 35, AI Infrastructure family).
**Prerequisite modules:**

- [`mod-101-ai-cluster-network-position-and-fundamentals`](../mod-101-ai-cluster-network-position-and-fundamentals/) — the five-fabric mental model this module instruments.
- [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) — IB PortCounters, SM / PM, UFM substrate.
- [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — DCB counters (PFC pause, ECN marks), RoCE verbs counters.
- [`mod-105-collective-communication-engineering`](../mod-105-collective-communication-engineering/) — NCCL, the collective whose tail-latency SLI the catalogue centres on.
- [`mod-106-topology-and-rail-engineering`](../mod-106-topology-and-rail-engineering/) — rails, leaves, spine labels this module's SLIs are joined on.
- [`mod-107-congestion-control-and-routing`](../mod-107-congestion-control-and-routing/) — PFC / ECN / DCQCN / AR counters; the TC policy the SLI catalogue segments on.
- [`mod-108-storage-fabric-for-ai`](../mod-108-storage-fabric-for-ai/) — the TC1 storage class counters this module exposes.

## What this module does

Training is slow. Who do you page, and what counter do you ask them to look at? This module is the answer surface: the catalogue of SLIs, the pipeline that carries them, the correlation protocol that turns a collective-tail outlier into "port 17 on leaf-07."

By the end you will:

- **Design the AI-fabric SLI catalogue** — link flap, symbol / CRC / FEC rates, PFC pause per class, ECN marks, CNP generation, PortRcvDiscards / PortXmitDiscards, AR reroute events, congested-queue events, NCCL collective-tail latency, NCCL hang signature — and define per-SLI thresholds grounded in physical-layer specs and goldilocks tuning.
- **Build the fabric observability pipeline** across the three platform-native streams (UFM for IB, NetQ for Spectrum-X / Cumulus, DOCA Telemetry for BlueField) and the vendor-neutral layer (gNMI / OpenConfig for switches, Prometheus + node_exporter + mlxlink for hosts, DCGM / dcgm-exporter for GPUs) under one shared schema.
- **Engineer flow-based telemetry** — sFlow sampling, IPFIX per-flow records, In-band Network Telemetry (INT / P4) — and know when flow telemetry supplements vs replaces per-port telemetry.
- **Correlate signal across layers** — walk from an NCCL tail-latency outlier through rank → host → NIC → transport → link → port in a reproducible eight-step protocol wired into one Grafana dashboard.
- **Cite the boundary to `ai-infra-sre`** (peer, level 35) — this module owns the SLI catalogue and the telemetry pipeline; that peer owns the SLO targets, error-budget policy, and on-call rotation. The handoff is a document template.

This module does not design SLOs, does not run on-call, does not write post-mortem templates. It produces the signal the SRE peer uses to do those things.

## Lecture chapters

1. [`01-sli-engineering-vs-slo-methodology.md`](01-sli-engineering-vs-slo-methodology.md) — SLI vs SLO vs error budget; why AI fabrics need a different catalogue (collective payload, lossless substrate, user-visible signal in NCCL); the boundary with the `ai-infra-sre` peer.
2. [`02-the-ai-fabric-sli-catalogue.md`](02-the-ai-fabric-sli-catalogue.md) — The catalogue. Six families (link integrity, lossless fabric, discards, routing, end-to-end collective, host NIC/GPU); ~15 SLIs each with definition, source, rate, thresholds, false-positive filters, correlation peers.
3. [`03-platform-native-telemetry-ufm-netq-doca.md`](03-platform-native-telemetry-ufm-netq-doca.md) — UFM on IB; NetQ on Cumulus / Spectrum-X; DOCA Telemetry Service on BlueField. Deployment shapes; counter-family mapping; the single-Prometheus fan-in.
4. [`04-vendor-neutral-streams-gnmi-openconfig-prometheus.md`](04-vendor-neutral-streams-gnmi-openconfig-prometheus.md) — gNMI / OpenConfig for the switch side; Prometheus + node_exporter + mlxlink text collector for the OS; DCGM / dcgm-exporter for the GPU. The single-schema label convention.
5. [`05-flow-telemetry-sflow-ipfix-int-p4.md`](05-flow-telemetry-sflow-ipfix-int-p4.md) — sFlow sampled packets; IPFIX per-flow records; INT / P4 per-packet-per-hop metadata (including NVIDIA WJH). When flow telemetry supplements vs replaces per-port.
6. [`06-cross-layer-correlation-nccl-to-port.md`](06-cross-layer-correlation-nccl-to-port.md) — The eight-step correlation protocol with a worked walk: NCCL p99 up → rank 173 → `dgx-22 mlx5_3` → PFC-hot on `leaf-rail3-07 Ethernet17` → degraded optic. Dashboard-level binding.
7. [`07-boundary-with-ai-infra-sre.md`](07-boundary-with-ai-infra-sre.md) — The handoff document template; what the SRE peer does with the catalogue; versioning and change-coupling discipline; the two most common boundary-failure modes.

## Exercises

1. [`exercise-01-ai-fabric-sli-catalogue-authoring.md`](exercises/exercise-01-ai-fabric-sli-catalogue-authoring.md) — Author the full SLI catalogue for a specified pod, in the handoff-document format. **2 hours.**
2. [`exercise-02-ufm-and-netq-pipeline-build.md`](exercises/exercise-02-ufm-and-netq-pipeline-build.md) — Deploy UFM Telemetry and NetQ remote-write into one Prometheus with the common-label schema, and walk two SLIs end-to-end. **3 hours.**
3. [`exercise-03-gnmi-and-openconfig-streaming-telemetry.md`](exercises/exercise-03-gnmi-and-openconfig-streaming-telemetry.md) — Stand up a `gnmic` → Prometheus subscription against a lab (or softswitch) target; stream a ten-SLI subset and verify sample cadence + label hygiene. **2 hours.**
4. [`exercise-04-p4-int-flow-telemetry-primer.md`](exercises/exercise-04-p4-int-flow-telemetry-primer.md) — Read the INT v2.1 spec, write a one-page design for an INT-based straggler-attribution tool, and sketch the collector-side plan with cost / coverage trade-offs. **2 hours.**
5. [`exercise-05-cross-layer-correlation-drill.md`](exercises/exercise-05-cross-layer-correlation-drill.md) — Given a captured incident trace (provided or synthesised), execute the eight-step correlation protocol end-to-end and produce the post-mortem contribution. **2 hours.**

Solutions for the exercises live in the paired [`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) repository and are authored separately.

## Labs and quizzes

- [`labs/`](labs/) — long-form hands-on labs (scaffolded; authored on a subsequent autonomous cycle).
- [`quizzes/`](quizzes/) — knowledge checks (scaffolded; authored under the autonomous fill-in loop).

## Resources

- [`resources.md`](resources.md) — curated primary references: IBTA PortCounters, IEEE 802.1Q / 802.3 management counters, OpenConfig YANG, gNMI spec, Prometheus / DCGM / NetQ / UFM / DOCA docs, P4 INT spec, sFlow + IPFIX RFCs, Google SRE Workbook, and the operational papers.

## How to work through it

Suggested path (12 hours):

1. **Hour 1.** Read Chapter 1. The SLI / SLO / error-budget distinction is the frame everything else needs.
2. **Hours 1–3.** Read Chapter 2 (the catalogue). Do `exercise-01` (catalogue authoring). This produces the single most durable artefact in the module.
3. **Hours 3–6.** Read Chapter 3 (platform-native pipelines) and Chapter 4 (vendor-neutral streams). Do `exercise-02` (UFM + NetQ pipeline build).
4. **Hours 6–8.** Do `exercise-03` (gNMI streaming). Short lab; produces a reusable `gnmic.yaml` the fleet can adopt.
5. **Hours 8–10.** Read Chapter 5 (flow telemetry). Do `exercise-04` (INT primer / design memo).
6. **Hours 10–12.** Read Chapter 6 (correlation). Do `exercise-05` (correlation drill). Read Chapter 7 (SRE boundary) and the related sections of `resources.md`.

If you finish early, start reading [`mod-110-fabric-security-and-multi-tenant-isolation`](../mod-110-fabric-security-and-multi-tenant-isolation/) — multi-tenant isolation of the telemetry pipeline itself is the follow-on.

## What comes next

- [`mod-110-fabric-security-and-multi-tenant-isolation`](../mod-110-fabric-security-and-multi-tenant-isolation/) — tenant isolation layered on this module's pipeline; MACsec / IPsec on telemetry; tenant-visible slices of the catalogue.
- [`mod-111-scheduler-and-platform-integration`](../mod-111-scheduler-and-platform-integration/) — scheduler-side placement signals; rail / TC / tenant mapping that this module's labels depend on.
- [`mod-112-qualification-benchmarks-and-incident-response`](../mod-112-qualification-benchmarks-and-incident-response/) — burn-in protocols that *use* the SLI catalogue as the pass/fail criterion; incident playbooks that invoke the correlation protocol.
- [`mod-113-cross-functional-program-and-vendor-engagement`](../mod-113-cross-functional-program-and-vendor-engagement/) — vendor engagement on the catalogue (what you want the next ASIC to expose; counter deficiencies you want vendor roadmaps to close).

## The peer boundary at a glance

```
┌──────────────────────────────────────────────────────┐
│  ai-infra-sre (peer, level 35)                        │
│  ─ Picks which SLIs promote to SLOs                   │
│  ─ Sets targets, windows, burn-rate alerting          │
│  ─ Runs error budget, launch gating, on-call          │
│                                                       │
│      ┌────────────────────────────────────────┐       │
│      │  ai-network-engineer (this module)      │      │
│      │  ─ SLI catalogue + thresholds           │      │
│      │  ─ UFM / NetQ / DOCA / gNMI /           │      │
│      │    Prometheus / DCGM / INT pipeline     │      │
│      │  ─ Cross-layer correlation protocol     │      │
│      └────────────────────────────────────────┘       │
└──────────────────────────────────────────────────────┘
```

The handoff document in Chapter 7 is the operational seam.
