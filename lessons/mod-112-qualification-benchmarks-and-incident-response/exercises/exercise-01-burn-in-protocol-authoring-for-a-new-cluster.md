# exercise-01: Burn-In Protocol Authoring for a New Cluster

**Estimated effort:** 2 hours

## Objective

Author the full four-tier burn-in protocol for a specified reference cluster: Tiers 1 through 4, with pass/fail thresholds cited to a primary source, a straggler-identification pass, link-level qualification, the hand-back-to-vendor packet template, and the sign-off packet template. The deliverable is the documented protocol itself — not a run against real hardware. The protocol is the artefact every subsequent chapter and exercise depends on.

This is the module's most durable deliverable. Every other exercise feeds inputs into or derives outputs from this protocol.

## Prerequisites

- Chapter `01-burn-in-philosophy-and-protocol-shape.md` — the four-tier structure and the sweep-dimensions framing.
- Chapter `02-intra-node-burn-in-nvbandwidth-and-p2pbandwidthlatency.md` — Tier 1 specifics.
- Chapter `03-inter-node-burn-in-perftest-sweep.md` — Tier 2 specifics.
- Chapter `04-collective-burn-in-nccl-tests.md` — Tier 3 specifics.
- Chapter `05-end-to-end-burn-in-mlperf-hpl-hpcg-osu.md` — Tier 4 specifics.
- Chapter `06-acceptance-gate-thresholds-and-handback.md` — thresholds, hand-back criteria.
- Access to the following documents (or stand-ins where exact match is unavailable): a vendor acceptance / HCW-style document for the chosen reference platform; the published spec sheet for the GPU and the HCA; MLPerf Training rules for the current round; HPL / HPL-MxP / HPCG rules.

## Problem statement

### The reference cluster

Pick **one** reference cluster. Both variants are fictitious but shaped to represent production AI pods; pick the one closest to the hardware you have realistic documentation access for.

**Variant A — InfiniBand, H100-class, 512 hosts (4,096 GPUs).** Compute fabric: 400G InfiniBand NDR, two rails per host, leaf-spine three-level tree (super-spine). Each host: 8× H100 SXM with NVSwitch, 4× ConnectX-7 NDR HCAs (two per rail per host). Storage fabric: separate 200G IB; not qualified in this exercise.

**Variant B — RoCE Spectrum-X, H100-class, 256 hosts (2,048 GPUs).** Compute fabric: 400G RoCE Spectrum-X, two rails per host, leaf-spine two-level, ECMP + adaptive routing. Each host: 8× H100 SXM with NVSwitch, 4× ConnectX-7 at 400G. Storage fabric: separate 200G RoCE; not qualified in this exercise.

### Deliverables

Commit to `mod-112/exercise-01/` in your paired solutions repo:

- `protocol/burn-in-protocol.yaml` — the full protocol definition.
- `protocol/thresholds-<platform>.yaml` — the thresholds file, per platform.
- `protocol/sign-off-packet.md.tmpl` — the sign-off packet template.
- `protocol/hand-back-packet.md.tmpl` — the hand-back packet template.
- `protocol/README.md` — the regeneration workflow, how to run the protocol, how to roll a version.
- `protocol/CHANGELOG.md` — initial entry for version 2027.01.0 (or your chosen version).

## Requirements

### 1. Protocol definition (`burn-in-protocol.yaml`)

The protocol is a structured document. At minimum:

```yaml
protocol_version: 2027.01.0
platform: <ND-H100-NDR | ND-H100-SPECTRUMX>
defined_tiers:
  tier1:
    name: intra_node
    tools:
      - nvbandwidth
      - cuda_samples_p2pBandwidthLatencyTest
      - nvidia_smi_topo
    sweeps:
      - ...
    duration_profile:
      short_min: ...
      soak_min: ...
  tier2:
    ...
  tier3:
    ...
  tier4:
    ...
link_level:
  counter_watch:
    - symbol_error_counter
    - ...
  thresholds_file: thresholds-nd-h100-ndr.yaml
straggler_id:
  method: ...
  threshold_factor_vs_fleet_median: ...
gate:
  script: ../gate/cluster-gate.py
  thresholds_file: thresholds-nd-h100-ndr.yaml
sign_off:
  template: sign-off-packet.md.tmpl
  signatures_required: [fabric, sre, platform]
hand_back:
  template: hand-back-packet.md.tmpl
```

The schema details are up to you; the substance matters. Each tier must:

- Name the tools used (with version pins).
- Define the sweep axes (message size, QP count, node count, collective — as appropriate per tier).
- Define the duration profile (short, soak, extended).
- Reference the thresholds file for pass/fail decisions.

### 2. Thresholds file (`thresholds-<platform>.yaml`)

Follow the schema in Chapter 6. Three threshold types (hard, soft, drift). Every threshold has a cited source. Example minimum content:

```yaml
platform: ND-H100-NDR
version: 1.0
source_vendor_report: docs/vendor-acceptance-r1.3.pdf  # (fictitious or real)
source_prior_baselines: baselines/initial-v1.0.yaml  # empty for first version
source_published_reference: docs/nvidia-h100-datasheet.pdf

tier1_intra_node:
  nvbandwidth:
    device_to_device_memcpy_write_sm:
      min_gbps_per_pair: <value>
      regression_pct_vs_baseline: <value>
      source: <cite>
    ...
  ...

tier2_inter_node:
  perftest:
    ib_write_bw:
      msg_size_bytes: 65536
      qp_count: 4
      min_gbps: <value>
      source: <cite>
    ...

tier3_collective:
  ...

tier4_end_to_end:
  ...

link_level:
  ...

soak:
  ...
```

Every numeric threshold must cite its source. "Vendor floor" and "published spec" and "operator baseline" all count; "intuition" does not. If you cannot find a source for a specific threshold, mark it `<!-- needs-research: ... -->` in a comment and leave the number as `TBD`; this is acceptable for exercise purposes but flagged as a protocol gap.

### 3. Sign-off packet template

A fill-in template for the pod sign-off (not an incident post-mortem). Include at minimum:

- Pod identifier, hardware inventory.
- Burn-in protocol version used.
- Threshold file version used.
- Summary verdict (pass / pass_conditional / fail).
- Per-tier results summary with links to raw results.
- Soak drift summary.
- Straggler-ID output.
- Known deviations (any test skipped or substituted, with rationale).
- Three signatures: fabric engineer, SRE peer, platform peer.

### 4. Hand-back packet template

Follow the pattern in Chapter 6: failing host, tier, signal, counter deltas from both ends, specific remediation recommendation, named fabric contact, ticket URL, timestamp.

### 5. Straggler-ID pass definition

Define concretely how the protocol identifies stragglers:

- Which per-rank timing source (NCCL profiler plugin? `NCCL_DEBUG=INFO` log mining? Both?).
- Fleet-median computation (which collective, which message size, which node count).
- Flagging threshold (e.g., > 1.3× fleet median median across ≥ 100 steps).
- Isolation re-run procedure (how to restart the collective excluding the flagged hosts; expected restoration criteria).
- Which hosts go to hand-back vs which go to re-run.

### 6. Protocol regeneration workflow

The `protocol/README.md` documents:

- How to regenerate / re-run for a new pod.
- How to roll the protocol version when a gate is added (Chapter 10).
- How thresholds are updated from prior-pod baselines.
- The sign-off approval flow — who signs, in what order, on what artefact.

## Starter guidance

- **Draft the YAML first; iterate on the thresholds second.** The structure is easier to get right than the numbers; let the structure guide which numbers you need.
- **Pin tool versions.** `nvbandwidth @ v0.5`, `perftest @ 24.07.0`, `nccl-tests @ 2.14.1`, `NCCL @ 2.22.3`, `MLNX_OFED @ 24.10`. A protocol that does not pin versions is a protocol whose numbers drift silently.
- **If you cannot find a specific vendor number, use the published public spec.** For an H100 at 400G NDR, the NVIDIA data sheet gives per-link bandwidth; derive a protocol floor of ~87.5% of nominal for a reasonable starting threshold. Mark the derivation.
- **Err on the side of too many `<!-- needs-research: -->` markers.** This module's culture is to never invent a number; if you don't know, mark it. The protocol with flagged gaps is better than the protocol with invented numbers.
- **Keep the protocol minimal at first.** You will add gates over time (Chapter 10's feedback loop). The first version is intentionally spare.
- **Three signatures are not optional.** Fabric alone cannot sign off a pod for production. The template reflects that.
- **The hand-back packet is a vendor-facing document.** Write it in the voice you want to be read by a vendor support engineer under time pressure — specific, cited, actionable.

## Acceptance criteria

You pass if `mod-112/exercise-01/protocol/` contains:

- [ ] `burn-in-protocol.yaml`: all four tiers with tool version pins, sweep axes, duration profiles.
- [ ] `thresholds-<platform>.yaml`: every threshold has a cited source (or is marked `<!-- needs-research: -->`).
- [ ] `sign-off-packet.md.tmpl`: all required sections per Chapter 6.
- [ ] `hand-back-packet.md.tmpl`: all required sections per Chapter 6; vendor-facing voice.
- [ ] Straggler-ID pass defined with: per-rank timing source, flagging threshold, isolation re-run procedure.
- [ ] `README.md`: regeneration workflow, version-roll procedure, threshold-update procedure.
- [ ] `CHANGELOG.md`: initial version entry.
- [ ] Any factual claim that cannot be verified against a primary source is marked `<!-- needs-research: ... -->`.

## Stretch goals

- **A second platform variant.** Author `thresholds-nd-b200.yaml` (fictitious or real) and show that the `burn-in-protocol.yaml` is platform-agnostic — the same protocol works with a different thresholds file.
- **Protocol diff / regression tool.** A script that reads two versions of the protocol and reports the diff in reviewer-friendly format. Useful when the protocol version-bumps are reviewed.
- **Gate skeleton.** Sketch the `cluster-gate.py` reader (does not need to be functional for exercise-01; functional behaviour is for exercise-03). The skeleton establishes the schema contract.
- **MLPerf round pinning.** Pin the specific MLPerf Training round in the protocol, including the chosen reference model (`gpt3-175b`, `llama2-70b`, etc.; whichever is relevant to your cluster's workload).
- **Rail-specific thresholds.** On a multi-rail cluster, different rails may have different pass thresholds (e.g., storage rail vs compute rail). Represent that in the thresholds file.

## Submission format

Commit to your paired solutions repo as `mod-112/exercise-01/`:

- `protocol/burn-in-protocol.yaml`
- `protocol/thresholds-<platform>.yaml`
- `protocol/sign-off-packet.md.tmpl`
- `protocol/hand-back-packet.md.tmpl`
- `protocol/README.md`
- `protocol/CHANGELOG.md`
- Optional: `protocol/thresholds-<platform-2>.yaml` for the stretch
- Optional: `gate/cluster-gate.py` (skeleton only)
- Optional: `diff-tool/` for the protocol-diff stretch
