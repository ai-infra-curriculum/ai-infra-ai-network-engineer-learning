# exercise-04: Zero Trust (SP 800-207) + CISA CSI Fabric Mapping

**Estimated effort:** 2 hours

## Objective

Produce the **five audit artefacts** Chapter 4 names, for one specified AI pod, against NIST SP 800-207 and the April 2024 CISA / NSA / FBI / partner-agencies joint CSI *Deploying AI Systems Securely*. End state: the artefact set a security-architecture review would ask for, and would not need to ask twice.

Not a research exercise about Zero Trust; the research is in the chapter. The exercise is the production and review of the artefacts.

## Prerequisites

- Chapter `04-zero-trust-sp-800-207-and-cisa-guidance.md` — the tenet mapping, the CSI theme mapping, the five audit artefacts.
- Chapter `03-smartnic-dpu-trust-boundary.md` — the DPU-as-PEP claim and its five prerequisites.
- Access to NIST SP 800-207 (free download) and the April 2024 CSI (public PDF; URL in Chapter 4).
- Familiarity with your pod's configuration: MACsec state, partition / VRF map, DPU mode, attestation posture.

## Problem statement

### The pod

Same pod baseline as Exercise 2's drill, now at production scale:

- **Scale.** 2048 GPUs across 256 DGX H100 hosts, 8 rails.
- **Compute fabric.** NVIDIA Spectrum-X RoCE (or Quantum-2 IB — pick one, document the choice).
- **Storage fabric.** WEKA cluster, shared storage overlay with its own partition / VRF.
- **Tenants.** Three tenants in production: tenant A (internal research, 1024 GPUs), tenant B (external paying customer, 512 GPUs), tenant C (internal red-team, 512 GPUs). All three on the same physical fabric.
- **WAN.** One inter-DC link to a sibling pod (checkpoint replication). MACsec-encrypted.
- **Host trust boundary.** Every tenant host is behind a BlueField-3 in DPU mode.
- **Attestation.** A fleet attestation service exists and challenges DPUs at boot + every 4 hours.
- **Telemetry.** The `mod-109` pipeline is up (UFM, NetQ, DTS, gNMI, Prometheus, Grafana).

### The audit

Imagine a security-architecture review in two weeks. The review has access to SP 800-207 and the April 2024 CSI. Your deliverables should enable the review to:

- Confirm the fabric's controls map to each ZTA tenet with concrete evidence artefacts.
- Confirm the fabric's controls map to each CSI theme a fabric team is responsible for, with the same.
- Read a trust-zone diagram and understand where each control enforces.
- Know which posture signals to watch to see the controls are working *now*.
- Know what the top fabric-security failure modes are and how they are detected and recovered.

## Requirements

Deliver `exercise-04/` containing the five audit artefacts:

### Artefact 1 — Trust-zone diagram

- One image / PDF plus a short caption document (`trust-zones.md`).
- Shows: WAN (untrusted, MACsec-encrypted); each pod interior (trusted fabric); each tenant enclave (per-pKey or per-VRF); the DPU as the boundary between host and fabric.
- Labels every link with its encryption posture.
- Labels every zone with its reachability policy and ID.
- A legend; no unlabelled arrows.

### Artefact 2 — SP 800-207 tenet-to-control mapping (`sp-800-207-mapping.md`)

- Table per Chapter 4's structure: tenet | fabric control(s) | evidence artefact.
- One row per tenet (seven rows total).
- Evidence-artefact cells name a specific object (counter, log file, config file path) that an auditor can look at.
- Every "DPU-as-PEP" claim includes the five prerequisites with explicit yes/no on each for this pod.

### Artefact 3 — CSI theme-to-control mapping (`cisa-csi-mapping.md`)

- Table per Chapter 4's structure: CSI theme | fabric control(s) | evidence artefact.
- Themes drawn from the current CSI. Pin the CSI version date in the first line of the file.
- Where a theme has no fabric-side contribution, write "out of scope for fabric; see `ai-infra-security` peer" — do not pad with misattributed controls.

### Artefact 4 — Posture / continuous-monitoring list (`posture-signals.md`)

- Each signal: name, source, threshold, severity, link to `mod-109` catalogue entry.
- Minimum signals (from Chapters 1–5):
  - MACsec `MKA state` per inter-DC port (binary — `secured` or not).
  - MACsec `invalid-ICV rate`.
  - MACsec `rekey-event rate`.
  - `PKeyViolation` count per tenant (IB) or VRF-ingress-drop count per tenant (Ethernet).
  - DPU `conntrack-table utilisation` per DPU.
  - DPU `firewall deny rate` per (src-tenant, dst-tenant) pair.
  - Attestation service: `un-attested DPU count`.
  - Per-tenant `outbound bandwidth vs envelope` (the slow-exfil detector).

### Artefact 5 — Failure-mode playbook (`failure-modes.md`)

- Minimum four failure modes:
  - MACsec carrier middle-box interference (Chapter 1).
  - pKey enforcement disabled on a switch port (Chapter 2).
  - DPU in separated-host mode on a multi-tenant host (Chapter 3).
  - DPU conntrack-table overflow (Chapter 3).
- Per failure mode: symptom, detection source, immediate mitigation, long-term fix, which SP 800-207 tenet or CSI theme it threatens.

### Scope rule

The deliverable is **fabric-side** only. Themes and tenets that are met by non-fabric controls (identity-management PKI, SIEM operations, model-artefact integrity) go in a shortened "boundary" section at the end of the SP 800-207 and CSI mapping documents, naming the `ai-infra-security` peer as the owner. Do not fabricate a fabric control to answer an off-fabric theme.

## Starter guidance

- **Open SP 800-207 and the April 2024 CSI side-by-side.** The tenet list and the theme list are the two row spines; everything else is filling in the cells.
- **Use the pod configuration as the evidence source.** If MACsec is on, cite the MKA state query. If pKeys are enforced, cite `partitions.conf` and `PKeyViolation`. Hand-wave claims fail audits.
- **The DPU-as-PEP prerequisites get one row each.** Chapter 4 lists them: DPU mode, signed firmware, attested boot, isolated management plane, DPU-held keys. Each is a yes/no with evidence in this pod.
- **The trust-zone diagram is not optional.** A reviewer will ask for one. Draw it before writing prose; the prose takes its labels from the diagram.
- **Pin dates.** SP 800-207's version (August 2020), the CSI's publication date (April 2024), your pod configuration snapshot date.
- **Boundary rows are stronger than filler.** "Out of scope for fabric; `ai-infra-security` peer owns" is the correct answer for model-artefact integrity. Writing a fabric control for it undermines the whole document.
- **Posture signals should overlap with `mod-109` where they can.** If `mod-109`'s SLI catalogue already has a signal, reference it; do not re-author.

## Acceptance criteria

You pass if `exercise-04/` has **all** of:

- [ ] All five artefacts present (trust-zone diagram, SP 800-207 mapping, CSI mapping, posture-signals, failure-modes playbook).
- [ ] SP 800-207 mapping covers all seven tenets.
- [ ] CSI mapping covers at minimum the four themes Chapter 4 names: secure-the-deployment-environment, harden-and-protect, monitor-and-maintain, protect-from-compromise.
- [ ] Every evidence-artefact cell names a concrete object an auditor can inspect.
- [ ] DPU-as-PEP claim is backed by explicit yes/no on all five prerequisites.
- [ ] Posture-signals list has at minimum the eight signals listed in requirements, each with source + threshold + severity.
- [ ] Failure-modes playbook covers at minimum the four named failure modes.
- [ ] Boundary with `ai-infra-security` peer is explicitly cited in each mapping document.
- [ ] CSI version date, SP 800-207 version, and pod configuration date are pinned.
- [ ] Any factual claim not verifiable from primary sources is marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Cross-walk to NIST SP 800-53.** Produce a bonus table mapping each fabric control to the SP 800-53 Rev 5 control catalogue (AC, SC, SI families mostly). Useful for fed-adjacent customers.
- **Tenant-facing variant.** Produce a "what the tenant sees" variant of the mapping document — the subset of controls a tenant should be able to verify about their own environment (per-tenant counters, per-tenant attestation evidence, not fleet-level).
- **Audit-finding simulation.** Deliberately leave one tenet or theme un-answered, then write the reviewer's finding and the remediation plan.
- **OpenSLO integration.** Pick one posture signal and author an OpenSLO entry promoting it to an SLO. (The SRE peer owns final SLO design; this is the stub handoff to `mod-109` Chapter 7's handoff.)

## Submission format

Commit to your paired solutions repo as `mod-110/exercise-04/`:

- `trust-zones.png` or `trust-zones.pdf` + `trust-zones.md` (caption).
- `sp-800-207-mapping.md`.
- `cisa-csi-mapping.md`.
- `posture-signals.md`.
- `failure-modes.md`.
- Optional: `sp-800-53-crosswalk.md`, `tenant-facing-view.md`, `audit-finding-simulation.md`, `openslo-stub.yaml` for stretch goals.
