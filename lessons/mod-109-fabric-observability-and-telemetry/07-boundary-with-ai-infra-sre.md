# Boundary with `ai-infra-sre` — SLI Catalogue to SLO Handoff

Chapter 1 opened with the SLI / SLO / error-budget distinction and placed ownership. This chapter closes the module by turning that boundary into a *document* — the SLI catalogue handoff the `ai-infra-sre` peer takes as input. Every production AI pod with a healthy observability practice has a version of this document, and it is the primary artefact this module ships into the broader SRE practice.

Primary references:

- Google SRE Workbook, Chapter 2 "Implementing SLOs" — [sre.google/workbook/implementing-slos](https://sre.google/workbook/implementing-slos/).
- Google SRE Book, Chapter 4 "Service Level Objectives" — [sre.google/sre-book/service-level-objectives](https://sre.google/sre-book/service-level-objectives/).
- OpenSLO specification — [github.com/OpenSLO/OpenSLO](https://github.com/OpenSLO/OpenSLO).
- Sloth (Prometheus-based SLO generator) — [github.com/slok/sloth](https://github.com/slok/sloth).

## The two-role contract

| Role | Owns | Does not own |
|---|---|---|
| `ai-network-engineer` (this track, level 35) | SLI catalogue (names, definitions, sources, thresholds, false-positive filters, peer SLIs). The telemetry pipeline (Chapters 3–5). Cross-layer correlation (Chapter 6). | SLO target setting. Error-budget policy. Launch-gating policy. On-call rotation design. |
| `ai-infra-sre` (peer, level 35) | SLO targets. Error-budget policy. On-call rotation and playbook structure. Alert-routing policy. The SRE-culture practices (post-mortem, launch review, review of error-budget burn). | The SLI catalogue. The counter sources. The correlation protocol. The fabric-side pipeline. |

The practical seam: the SLI catalogue produced by this module **feeds** the SLO framework the SRE peer operates. Neither role is subordinate to the other; the handoff is a document.

## The handoff document — structure

Working template. Every production pod ships a version of this to its SRE peer, versioned with the fabric config, reviewed at each major change.

```
# AI Fabric SLI Catalogue — <pod-name>
version: <semver>
owner: ai-network-engineer-team
consumer: ai-infra-sre-team
reviewed: <date>, <next_review>

## 1. Pod baseline
- Topology, scale, rail count, substrate (IB / RoCE / mixed).
- NCCL version, NIC firmware version, switch NOS version.
- Pointer to mod-106 topology document and mod-107 QoS policy document.

## 2. SLI catalogue
For each SLI (one per entry):

### SLI <n>: <short name>
- Definition: <precise one-sentence>
- Measurement source: <counter / log path / API>
- Pipeline(s) carrying it: <UFM / NetQ / DTS / gNMI / dcgm-exporter / NCCL profiler>
- Prometheus series name + canonical labels
- Measurement rate: <seconds>
- Aggregation: <per-port, per-leaf, per-rail, per-pod>
- Normal band: <value>
- Warning band: <value>
- Critical band: <value>
- Known false positives: <list>
- Peer SLIs for correlation: <refs>
- Known-good baseline: <link to baseline.json or Grafana snapshot>

(Repeat for all ~15 SLIs — see mod-109 Chapter 2 catalogue table.)

## 3. Correlation protocols
- Reference to mod-109 Chapter 6 protocol.
- Per-pod customisations (rail layout variant, etc.).
- Link to the "golden signals" Grafana dashboard.

## 4. Telemetry pipeline SLIs ("meta")
SLIs on the pipeline itself:
- Scrape target up/down.
- Prometheus TSDB write latency.
- Alertmanager delivery latency.
- NCCL profiler emit rate (expected vs observed).

## 5. Known deficiencies
- Any SLI the catalogue would include but cannot yet collect — with the reason (hardware-not-capable, pipeline-not-wired, vendor-not-exposed).
- `<!-- needs-research: ... -->` blocks for unverified claims.

## 6. Change log
- Semver-tagged change history of the catalogue.
```

The document is a living artefact. It changes every time the fabric changes (new vendor silicon, new NCCL version with a new profiler plugin, new switch generation with new counter extensions).

## What the SRE peer does with it

The SRE peer's workflow, abbreviated:

1. **Select SLIs to promote.** Not every catalogue SLI becomes an SLO — the typical production number is 10–20 SLOs per pod. The SRE peer picks the ones that (a) are user-visible, (b) have a reliable measurement, (c) have a sensible target. Example promotions:
   - NCCL AllReduce p99 latency (SLI 5.1) → SLO: `p99 < 1.2 × baseline, 99% of 5-min windows, 7-day window`.
   - PFC watchdog storm (SLI 2.4) → SLO: `0 events / 30-day window`. Any breach is an incident.
   - Link flap count (SLI 1.1) → SLO: `<= 2 ports with flap > 0 across the fabric per 5-min, 99.9% of windows`.

2. **Encode as OpenSLO / Sloth.** The SRE peer writes the SLO spec in OpenSLO YAML or a Sloth-generated Prometheus rule. The rule consumes the Prometheus series the catalogue names.

3. **Compute error budgets.** `(1 − target) × window` is the allowance. The SRE peer runs the burn-rate alerting (page on a 2% / hour burn; ticket on a 1% / 24 hour burn), per Google SRE Workbook chapter 5.

4. **Launch-gate.** New releases of the fabric config, new NCCL versions, new NIC firmware roll outs — the SRE peer uses the error budget to decide whether to launch. If the budget is exhausted, launches pause.

5. **Post-mortem.** On SLO breach, the post-mortem traces the incident back to catalogue SLIs. The SLI catalogue's job here is to make that trace short — the correlation protocol from Chapter 6 is the prescribed technique.

## The three shared disciplines

### 1. Change-coupling between catalogue and SLO

The SLI catalogue cannot change without the SRE peer knowing. If this module adds a new SLI, removes one, or tightens a threshold, every SLO spec that *consumes* the affected SLI must be reviewed. Mechanics:

- **Catalogue versioning** — semver tags on the document.
- **Major / minor change rules.**
  - *Patch* — editorial fix, false-positive filter clarification. No SRE coordination needed.
  - *Minor* — new SLI added, new label added, new threshold band tightened on an un-promoted SLI. SRE notified.
  - *Major* — threshold changed on an SLO-promoted SLI, SLI deprecated, name / schema change. SRE must approve; SLO spec revised simultaneously.

The versioning plus change-coupling discipline is the structural reason the handoff document exists at all. Without it the SLO spec silently drifts from what the fabric actually reports.

### 2. Shared dashboard, shared on-call

The dashboard built in Chapter 6 is used by *both* sides. The fabric engineer uses it to engineer and debug; the SRE engineer uses it to run on-call and compute SLO adherence. Both sides must accept Grafana (or whatever the pod uses) as the shared surface — not separate dashboards, not separate Prometheus instances, not separate alerting stacks.

Where this often breaks: the SRE peer wants "alerting" as a first-class product, the fabric team wants "exploration" as a first-class product. Grafana supports both; the engineering discipline is to make the SLO alerts live in the *same* Grafana as the exploration panels, so a 3 a.m. page can be followed by a one-click drill-down into the catalogue correlation walk.

### 3. Post-mortem contributions

Every SLO-breach post-mortem has, as a required section, a short block from the fabric team: *"Which catalogue SLIs crossed threshold first, and did the correlation protocol work?"* If the protocol worked, document it; if it did not, that is a catalogue deficiency and the catalogue gets a change in the next revision. The post-mortem is the primary feedback loop that updates the catalogue.

## The four role seams this chapter cites

The `ai-infra-sre` peer is this module's primary consumer, but four adjacent role seams also touch the catalogue:

| Peer | Level | Where they touch the catalogue |
|---|---|---|
| `ai-infra-sre` | 35 | Primary consumer; writes SLOs on catalogue SLIs. |
| `training-pipeline-engineer` | 30 | Supplies NCCL profiler integration; consumes training-side SLIs (Family 5). |
| `datacenter-facility-engineer` | varies | Consumes thermal / power / cabling SLIs (Family 1 — optics health is often a DCFE escalation). |
| `ai-infra-security` | 35 | Consumes anomaly-attribution flow telemetry from Chapter 5; tenant-isolation SLIs on the pipeline itself. |

The SLO boundary matters most for `ai-infra-sre`. The others consume slices.

## The handoff cadence

Production pattern:

| Event | Catalogue action | SRE action |
|---|---|---|
| New pod stand-up | Author catalogue v1.0 | Select initial SLOs, author SLO spec v1.0 |
| New NCCL version | Verify profiler output stable; patch catalogue if needed | Re-baseline NCCL-related SLOs if medians shifted |
| New NIC firmware push | Verify hw_counter names unchanged; patch catalogue | No action unless counter names changed |
| New switch NOS push | Verify OpenConfig augment paths unchanged; patch | No action unless paths changed |
| Quarterly review | Review catalogue coverage; file deficiency items | Review SLO adherence vs targets; adjust targets |
| SLO breach | Contribute correlation trace to post-mortem | Own post-mortem, propose catalogue changes |
| Topology change (new rail, new SU) | Revise catalogue label schema if needed | Revise SLO rules that filter by `rail` or `pod` |

The quarterly review is the pacing anchor. Even in a steady pod, the catalogue needs a quarter's worth of operational data re-reviewed against thresholds; false-positive rates drift, baselines drift, new pathologies appear.

## A worked example — one SLI, end to end

Take **SLI 2.1 — PFC pause duration per class**, carried through the handoff.

**Catalogue entry (owned by this module):**

```yaml
sli:
  id: fabric.pfc_pause_duration_per_class
  version: 1.3.0
  definition: "Total time a given priority spent in PFC XOFF per port per 1-minute window"
  measurement_source:
    - counter: prio3_pause_duration_ns
      kind: ethtool
      path: /sys/class/net/<iface>/statistics/
    - counter: openconfig:/qos/interfaces/interface/output/queues/queue/state/pfc-pause-duration-ns
      kind: gnmi
  prometheus_series: fabric_pfc_pause_duration_ns_total
  labels: [pod, rail, switch, switch_role, port, priority]
  rate_s: 1
  aggregation: per_port_per_priority
  bands:
    normal: <= 1_000_000       # 1 ms / minute
    warning: <= 10_000_000     # 10 ms / minute
    critical: > 10_000_000
  false_positives:
    - maintenance_window: "deliberate buffer-stress tests tagged with maintenance_mode='stress'"
  correlation_peers:
    - fabric.ecn_marked_ratio
    - fabric.in_discards
    - fabric.pfc_watchdog_storm
```

**SLO (owned by SRE peer, consuming this SLI):**

```yaml
slo:
  id: fabric.pfc_pause_per_class.compute
  sli_ref: fabric.pfc_pause_duration_per_class
  filter: 'switch_role="leaf", priority="3", role="compute"'
  target: 99.5%
  window: 7d
  comparison: "fraction of 1-min windows with value <= 10 ms"
  burn_rate_alerts:
    - rate: 14.4            # 2% budget in 1h
      severity: page
    - rate: 6.0             # 10% budget in 6h
      severity: ticket
```

**Correlation protocol**, when this SLO breaches: Chapter 6 Step 5 is already the correlation entry point. The SRE's page links directly to the Grafana dashboard panel for fabric-wide `pfc_pause_duration_per_class`, filtered to the compute leaves.

The two documents stay in sync via the change-coupling discipline above: if this module tightens the critical band from 10 ms → 5 ms, the SLO's comparison constant changes with it, and the SRE peer co-signs the catalogue revision.

## The two most common failure modes of the boundary

### Failure mode 1: silent SLO drift

The catalogue adds a new false-positive filter (e.g., "maintenance_mode tag"). The SRE peer's SLO rule does not pick up the filter — it still counts those windows as bad. SLO breaches during planned maintenance; error budget burns; launches get blocked by a fiction.

Fix: filters live in the catalogue and are *inherited* by the SLO spec via a reference, not duplicated. OpenSLO + Sloth both support this pattern; the convention is to keep the derivation close to the catalogue definition.

### Failure mode 2: SLO on an unmaintainable SLI

The SRE peer picks an attractive-looking catalogue SLI — "NCCL AllReduce p99 latency." The catalogue carries it from the NCCL profiler plugin. Six months later, a NCCL upgrade changes the plugin API; the pipeline breaks for a week; the SLO goes `No data`, the error-budget reporting silently flatlines, the launch gate is effectively off.

Fix: catalogue SLIs that an SLO promotes must have an **SLI-on-the-SLI** — a liveness check on the collection pipeline itself (Section 4 of the handoff template). If the NCCL profiler stops emitting, that is a pipeline SLO breach *before* the primary SLO goes silent. Alert on it independently.

## The role catalog boundary — one-line summary

The one-liner each side writes down in their role docs:

- **`ai-network-engineer` says:** *"I produce the SLI catalogue and the correlation protocol. The SRE peer writes SLOs on my catalogue. If I add, change, or deprecate an SLI, the SRE peer is coupled into the change."*
- **`ai-infra-sre` says:** *"I consume the fabric team's SLI catalogue, select SLIs to promote to SLOs, set targets, run error-budget policy, and own launch-gating and on-call. I do not instrument the fabric; I do not write collectors."*

Both one-liners live in `roles.md` of their respective tracks. The handoff document is the operational artefact that keeps them aligned.

## What this chapter is *not*

- **Not a treatise on SLO engineering.** The Google SRE Book and Workbook are that treatise; the SRE peer's track owns that depth. This chapter is only the handoff interface.
- **Not an alerting-rules recipe.** The SRE peer owns alert routing, burn-rate math, paging policy.
- **Not a post-mortem template.** The SRE peer or the broader org owns that.

## Summary

- **The boundary is a document.** The SLI catalogue handoff is this module's primary output; it is consumed by the `ai-infra-sre` peer who writes SLOs on top.
- **The document structure** — pod baseline, per-SLI catalogue entries, correlation protocols, pipeline meta-SLIs, known deficiencies, change log — is the template. Ship a version, keep it in a reviewed repo, version it with semver.
- **Three shared disciplines** — change-coupling (catalogue changes trigger SLO review), shared dashboard + on-call, post-mortem feedback into the catalogue.
- **Four adjacent seams** — SRE (primary), training-pipeline-engineer (NCCL integration), DCFE (optics / power), security (tenant / anomaly flow telemetry).
- **Two failure modes to actively guard against** — silent SLO drift (filters duplicated, not inherited) and SLOs on unmaintainable SLIs (collector dies silently, flat-lined SLO lies by omission).

This chapter closes the module. The remaining assets are the exercises and the resources list.
