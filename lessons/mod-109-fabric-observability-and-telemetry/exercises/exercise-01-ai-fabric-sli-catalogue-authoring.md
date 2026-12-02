# exercise-01: AI Fabric SLI Catalogue Authoring

**Estimated effort:** 2 hours

## Objective

Produce the **SLI catalogue handoff document** for a specified AI pod, in the schema introduced in Chapter 7. End state: a document that the `ai-infra-sre` peer could take as input to write a working SLO spec without further clarification.

Not a dashboarding exercise. Not a tuning exercise. The deliverable is the *catalogue* — the per-SLI definition, source, pipeline binding, threshold bands, false-positive filters, and correlation peers.

## Prerequisites

- Chapter `01-sli-engineering-vs-slo-methodology.md` — the SLI / SLO distinction.
- Chapter `02-the-ai-fabric-sli-catalogue.md` — the six families and reference thresholds.
- Chapter `07-boundary-with-ai-infra-sre.md` — the handoff-document template.
- Familiarity with at least one of UFM, NetQ, DOCA DTS, or gNMI as the per-counter source.

## Problem statement

You are the AI network engineer for a new pod coming online. The hardware is:

- **Scale.** 512 DGX H100 hosts, 4096 GPUs, 8 rails.
- **Compute fabric.** NVIDIA Spectrum-X RoCE: 128 leaves (SN5600), 32 spines (SN5600 or SN5400 — your choice), ConnectX-7 NICs at 400 Gb/s per rail.
- **Storage fabric.** Shared compute overlay, TC1 class per the `mod-107` four-class policy; WEKA cluster across 8 storage NICs per host.
- **Management fabric.** Separate 1 Gb/s copper, out of scope here.
- **NCCL** 2.21+ with the profiler plugin interface available.
- **Telemetry stack.** UFM Telemetry on the storage-side IB controller (SHARP aggregator), NetQ on the compute leaves and spines, DOCA Telemetry Service on every host, gNMI from switches as backup, Prometheus (cluster-wide), Grafana.

Your SRE peer has asked for the SLI catalogue as the input to their SLO spec v1.0. You have two hours. They need enough to pick 10–20 SLIs and set targets.

## Requirements

Deliver `exercise-01/sli-catalogue.yaml` plus `exercise-01/sli-catalogue.md`. The YAML is the machine-readable catalogue; the Markdown is the prose explanation + rationale + change-log template.

### Catalogue content

Cover at minimum one SLI per family from Chapter 2:

- **Family 1 (link integrity).** At minimum: link flap (1.1), CRC error rate (1.3), FEC corrected / uncorrectable (1.4). Include symbol-error rate (1.2) if you choose.
- **Family 2 (lossless fabric).** PFC pause duration per class (2.1), ECN mark rate (2.2), CNP generation rate (2.3), PFC watchdog storm (2.4). All four.
- **Family 3 (discards).** PortRcvDiscards / PortXmitDiscards per priority (3.1). NIC-level drops (3.2) if time permits.
- **Family 4 (routing).** AR reroute events (4.1) or congested-queue events (4.2) — at least one.
- **Family 5 (collective).** NCCL collective-tail latency (5.1) and NCCL hang signature (5.2). Both.
- **Family 6 (host-side).** DCGM NVLink / PCIe fabric-relevant fields (6.1).

### Per-SLI schema

Use the structure in Chapter 7's worked example:

```yaml
sli:
  id: fabric.<family>.<name>
  version: 1.0.0
  definition: "..."
  measurement_source:
    - counter: <name>
      kind: <ufm | netq | doca_dts | gnmi | ethtool | dcgm | nccl_profiler>
      path: <OID / API path / Prometheus series>
  prometheus_series: <series_name>
  labels: [pod, rail, switch, switch_role, port, priority, host, nic]
  rate_s: <seconds>
  aggregation: <per_port | per_port_per_priority | per_host | per_rail | per_pod>
  bands:
    normal: ...
    warning: ...
    critical: ...
  false_positives:
    - ...
  correlation_peers:
    - fabric.<other_sli_id>
```

### Markdown file

The prose file complements the YAML. Required sections:

1. **Pod baseline.** The platform description above, plus the versions of UFM / NetQ / DOCA / NCCL you are declaring supported.
2. **Family-by-family rationale.** For each family, a 100–200-word explanation of what pathology the SLIs in that family detect, pointer to the Chapter 2 family discussion, and your per-pod customisations (e.g., widening a threshold because of a known cable-plant characteristic).
3. **Known deficiencies.** Any SLI from Chapter 2 you could not populate. Reason: hardware not capable, counter not exposed by current NOS, pipeline not wired yet. Use `<!-- needs-research: ... -->` liberally for anything you cannot confidently assert.
4. **Pipeline-liveness SLIs.** The "SLI on the SLI" section — what tells you the pipeline itself is up.
5. **Change log.** `v1.0.0` entry with date and author.

### Catalogue scope rule

If a Chapter 2 SLI depends on hardware features not available in this pod (e.g., INT on a non-INT ASIC), **drop it from the catalogue** and note it in known deficiencies rather than fabricating a source.

## Starter guidance

- **Use Chapter 2's catalogue table as the skeleton.** Copy it. Fill in the fields for this pod.
- **The YAML is the source of truth.** If the Markdown and the YAML disagree, the YAML wins. Write the YAML first; then the prose.
- **Every SLI must name an exact counter path.** `openconfig:/interfaces/interface/state/counters/in-crc-errors` with the vendor-augment path if applicable, not just "CRC counter."
- **Thresholds must have a rationale.** Do not copy Chapter 2 numbers blindly; reason about the link speed, cable plant, or NCCL job shape that justifies the band. On 400 Gb/s Spectrum-X, Chapter 2's numbers are the correct starting point — then adjust for storage-overlay TC1 differences.
- **False-positive filters are the hardest part.** Walk your mental model of how each SLI could look bad for benign reasons: maintenance windows, firmware upgrades, scheduled benchmark runs. List them.
- **Correlation peers are the dashboard contract.** If SLI A fires, which SLIs do you click first? Those are the peers.
- **Follow the handoff-document structure in Chapter 7.** Pod baseline → SLI catalogue → correlation protocols → pipeline-meta SLIs → known deficiencies → change log.

## Acceptance criteria

You pass if `exercise-01/sli-catalogue.yaml` + `exercise-01/sli-catalogue.md` have **all** of:

- [ ] At least one SLI entry per family in Chapter 2 (all six families).
- [ ] Every SLI has `id`, `version`, `definition`, `measurement_source[]`, `prometheus_series`, `labels`, `rate_s`, `aggregation`, `bands`, `false_positives[]`, `correlation_peers[]`.
- [ ] Every `measurement_source.path` is a concrete, resolvable counter path for this pod's telemetry stack.
- [ ] Every threshold band has a one-sentence rationale in the Markdown.
- [ ] Known deficiencies section exists and names at least one SLI the pod cannot currently expose (if true for your chosen pipeline — fabricating a gap is worse than finding none).
- [ ] Pipeline-liveness ("SLI on the SLI") section exists.
- [ ] Change log with `v1.0.0` date-stamped entry.
- [ ] Any claim you cannot verify from primary sources is marked `<!-- needs-research: ... -->` rather than guessed.
- [ ] Total Markdown length 1,500–3,000 words; YAML covers 10–15 SLIs.

## Stretch goals

- **Multi-fabric catalogue.** Author a second document for an IB-only variant of the same pod (Quantum-2 compute, UFM-centric pipeline). Note the deltas: `openconfig:` paths become UFM counter names, `netq_` series become `ufm_` series, SLI 2.4 (PFC watchdog) has an IB-side equivalent via VL arbitration.
- **Threshold-rationale appendix.** Produce a 1-page appendix that walks the derivation of every threshold from a primary source (IEEE 802.3 BER, IBTA, Microsoft SIGCOMM 2016). Cite every number.
- **OpenSLO stub.** Hand your SRE peer a draft OpenSLO YAML consuming three of your SLIs. Not a full SLO spec — a stub showing how the catalogue maps onto OpenSLO primitives.
- **Catalogue diff.** Produce a `v1.1.0` draft with one SLI tightened and one deprecated; demonstrate the change-coupling discipline — which SRE-side SLO specs the change would require revising.

## Submission format

Commit to your paired solutions repo as `mod-109/exercise-01/`:

- `sli-catalogue.yaml` — machine-readable catalogue (10–15 SLIs).
- `sli-catalogue.md` — prose version with rationale, deficiencies, and change log.
- Optional: `openslo-stub.yaml` if you did the stretch goal.
- Optional: `catalogue-v1.1.0-draft.md` if you did the diff stretch goal.
