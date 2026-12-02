# exercise-02: UFM and NetQ Pipeline Build

**Estimated effort:** 3 hours

## Objective

Stand up a **working, labelled telemetry pipeline** that fans in from UFM Telemetry (IB side) and NetQ remote-write (Spectrum-X / Cumulus side) into a single Prometheus with the common-label schema from Chapter 4. Then walk two SLIs — one per side — end-to-end from the counter on the device to a Grafana panel.

End state: a peer could reproduce your deployment from the committed configs and see the two SLIs in a Grafana dashboard, filterable by pod / rail / port / priority, with the catalogue's thresholds marked.

## Prerequisites

- Chapter `03-platform-native-telemetry-ufm-netq-doca.md` (UFM + NetQ + DTS).
- Chapter `04-vendor-neutral-streams-gnmi-openconfig-prometheus.md` (Prometheus label schema).
- Chapter `02-the-ai-fabric-sli-catalogue.md` for the two SLIs you choose.
- Access to one of:
  - A real pod with UFM Enterprise + NetQ server you can read from (preferred).
  - A **lab substitute**: UFM Simulator image + NetQ demo (both are available for learning environments via the NVIDIA developer portal — see the reference links).
  - A **minimal substitute**: an `ib-utils` container emitting counter stubs plus a NetQ-mock that emits Protobuf on a known gRPC endpoint. The pipeline itself does not change; the data is synthetic.

If you do not have real hardware, a local container-compose that runs UFM Simulator (or a mock) + a single-switch NetQ (or a mock) + Prometheus + Grafana is a valid substitute. Record which path you used.

## Problem statement

You are plugging a new pod's two telemetry systems — the IB storage controller's UFM and the compute-fabric Spectrum-X's NetQ — into the central Prometheus the fleet already runs. The SRE peer has already approved the catalogue entries for:

- **SLI A** (IB side) — `fabric.link.crc_error_rate_per_1e9` on a representative storage-leaf port.
- **SLI B** (Ethernet side) — `fabric.lossless.pfc_pause_duration_ns_per_minute` at priority 3 on a representative compute leaf.

Your job: deliver both as live Prometheus series with the full common-label set, plus a Grafana panel that shows both with the catalogue's threshold bands annotated.

## Requirements

### Section 1 — Pipeline configurations

Commit:

1. `exercise-02/ufm-telemetry.yaml` — the UFM Telemetry collector config. Sample interval 1 s, prometheus exporter enabled, scraping the counter paths that cover the SLI A source. If your setup requires a UFM container-compose file, include it.

2. `exercise-02/netq-remote-write.yaml` — the NetQ server remote-write configuration (or the Protobuf-to-Prometheus bridge you built) that emits the SLI B source counter. Include the vendor-augment path or counter name used.

3. `exercise-02/prometheus.yaml` — the Prometheus scrape job and `metric_relabel_configs` that:
   - Scrapes UFM Telemetry at 10 s and relabels series to `fabric_*`.
   - Receives NetQ remote-write (or scrapes the bridge) and relabels to `fabric_*`.
   - Enforces the common labels on both (`pod`, `rail`, `switch`, `switch_role`, `port`, `priority`).

4. `exercise-02/grafana-dashboard.json` — a minimal dashboard with one panel per SLI showing the live series. Threshold bands from the catalogue overlaid.

### Section 2 — Counter-to-panel walk

Produce `exercise-02/walk.md` — a prose walkthrough of each SLI from its device counter to the Grafana panel. For each SLI, document:

1. The **device counter name** (e.g., `PortCounters.port_rcv_errors` on UFM; `prio3_pause_duration_ns` on Cumulus `ethtool`).
2. The **transport** — how the counter leaves the device (UFM Telemetry HTTP, NetQ agent → gRPC → server → remote-write; or your mock equivalent).
3. The **Prometheus series name** as it appears after relabelling.
4. The **labels carried** and the relabel rules that set them.
5. The **PromQL** for the catalogue-defined SLI (rate per second, or per-minute window as appropriate).
6. The **Grafana panel** identifier and the threshold-band overlay.

Each walk should be 300–500 words. Include the actual PromQL query (not a description of it).

### Section 3 — Pipeline-liveness check

Write a short section in `walk.md` listing what you added to monitor the *pipeline itself*:

- `up{job="ufm-telemetry"}`, `up{job="netq-remote-write-receiver"}` — the scrape target liveness.
- A `prometheus_tsdb_head_series` tracker.
- The "last counter seen" freshness for each SLI (`time() - fabric_crc_error_rate_total{...}` age).

Chapter 7's "SLI on the SLI" concept in practice.

### Section 4 — Issues and fixes

Document in `walk.md` the issues you hit during the build. Common ones:

- Label-rewriting bugs where `rail` was dropped on relabel.
- UFM polling rates too fast and causing SM load.
- NetQ counter name differing from documentation (`netq_pfc_prio_pause_duration_ns` vs `netq_pfc_prio_pause_duration_nsec` across versions).
- Prometheus cardinality warnings.

If you hit no issues, note the setup was clean and move on.

## Starter guidance

- **Start with the counter path, not the pipeline.** Confirm the counter exists on the device (UFM GUI's counter browser, `ethtool -S` on the switch, NetQ CLI `netq show counters`). Everything downstream fails until this is proven.
- **The relabel is the hardest part.** Prometheus `metric_relabel_configs` runs per-sample; label values must be derivable from the raw series labels. Factor the rail map and switch-to-role map into Prometheus `relabel_configs` (which run at scrape-target discovery time) rather than per-sample where possible.
- **Validate the common-label schema with one query.** After setup, run `count(fabric_pfc_pause_duration_ns_total{pod="",rail=""}) > 0` — empty-label results mean the relabel did not fire; non-zero result means you have missing labels. Fix before moving on.
- **For SLI A (CRC), rate over 1-minute windows.** `rate(fabric_port_rcv_errors_total[1m]) / rate(fabric_port_rcv_packets_total[1m]) * 1e9` gives you "CRC errors per 10⁹ packets," which is the catalogue unit.
- **For SLI B (PFC pause), units matter.** NetQ and ethtool emit nanoseconds; the catalogue threshold is in milliseconds per minute. Convert in PromQL: `rate(fabric_pfc_pause_duration_ns_total{prio="3"}[1m]) * 60 / 1e6` gives ms per minute.
- **Pipeline-liveness is not optional.** The exercise asks for it specifically because this is the Chapter 7 failure mode (silent SLO on a dead pipeline).

## Acceptance criteria

You pass if `exercise-02/` has **all** of:

- [ ] `ufm-telemetry.yaml` configuring 1-second sampling and Prometheus export.
- [ ] `netq-remote-write.yaml` (or bridge equivalent) emitting the SLI B source counter.
- [ ] `prometheus.yaml` with both scrape jobs and `metric_relabel_configs` that produce the common labels.
- [ ] Both SLIs visible as Prometheus series with `pod`, `rail`, `switch`, `switch_role`, `port`, `priority` labels where applicable.
- [ ] `grafana-dashboard.json` exports the two-panel dashboard with threshold bands.
- [ ] `walk.md` with the counter-to-panel walk for both SLIs (each 300–500 words), the pipeline-liveness section, and the issues-and-fixes section.
- [ ] Annotation naming which substrate you used (real hardware / simulator / mock), with versions.
- [ ] `<!-- needs-research: -->` markers for anything you could not verify against primary docs.

## Stretch goals

- **Add a third SLI from the DOCA Telemetry Service side** — `fabric.lossless.cnp_sent_rate` on a single host NIC. Shows the three-pipeline fan-in from Chapter 3.
- **HA UFM.** Deploy UFM in HA pair and verify that killing the primary does not drop telemetry (counter streams continue from the secondary). Document the failover time.
- **Sloth-generated SLO rule.** Produce an OpenSLO stub for one of your two SLIs and use Sloth to emit the Prometheus recording + alerting rules. Verify the rules eval correctly against your data.
- **Prometheus cardinality audit.** Use `prometheus_tsdb_head_series` plus a tempdir time-series dump to estimate your pod's series count. Note which labels contribute most cardinality and whether any should be dropped.

## Submission format

Commit to your paired solutions repo as `mod-109/exercise-02/`:

- `ufm-telemetry.yaml`
- `netq-remote-write.yaml`
- `prometheus.yaml`
- `grafana-dashboard.json`
- `walk.md`
- `README.md` — short landing with the "how to reproduce" instructions.
