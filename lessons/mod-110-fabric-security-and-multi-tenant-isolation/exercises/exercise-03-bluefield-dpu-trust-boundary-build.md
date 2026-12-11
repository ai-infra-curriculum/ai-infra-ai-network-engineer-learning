# exercise-03: BlueField DPU Trust-Boundary Build

**Estimated effort:** 3 hours

## Objective

Convert one tenant host from *host-trusted* to *DPU-trusted* using a BlueField-3 (or BlueField-2) DPU. Produce the config, the attestation evidence, the tenant-scoped flow pipeline, and the documented runbook for operating the host under the new trust boundary.

This exercise targets the five prerequisites Chapter 3 lists for calling a DPU a PEP — DPU mode on, signed firmware, attested boot, isolated management plane, DPU-held keys. The acceptance criteria below check each prerequisite.

## Prerequisites

- Chapter `03-smartnic-dpu-trust-boundary.md` — the DPU trust-boundary architecture, BlueField mode switch, DOCA stack, attestation anchor.
- Chapter `02-multi-tenant-isolation-pkeys-vrfs-qos.md` — the tenant policy the DPU will enforce.
- Working knowledge of Linux networking (`ip`, `nft`, `iproute2`), container tooling, and SSH-key management.
- Access to one of:
  - Physical BlueField-3 or BlueField-2 DPU in a host, DOCA installed.
  - NVIDIA DOCA containerised lab / sandbox.
  - A QEMU-aarch64 deployment of the NVIDIA `doca:devel` development container on an x86 server (per the [DOCA Developer Guide](https://docs.nvidia.com/doca/sdk/DOCA-Developer-Guide/index.html)). This emulates the Arm userspace only, not BlueField hardware devices, so hardware-specific flow and DTS validation still requires a physical DPU.

## Problem statement

A tenant host — `tenantA-h1` — is being onboarded to the shared AI fabric. Currently the NIC is managed by the host kernel; firewall is `nftables` on the host; tenant isolation is "the host admin follows the rules." Your job is to move the trust boundary onto the DPU.

The target posture:

- DPU is in DPU-mode, not separated-host mode.
- DPU holds the tenant's long-term keys (SSH host-key equivalent for fabric-control-plane auth, IPsec SA keys, any MACsec CAK).
- DPU enforces a tenant-A-scoped flow pipeline: tenant-A can reach the tenant-A compute enclave + the shared storage enclave; everything else is deny.
- DPU management plane is reachable only via a dedicated OOB VLAN, not through the host.
- DPU firmware passed an attestation challenge at boot.
- Host `root` can confirm the above but cannot modify any of it.

## Requirements

Deliver `exercise-03/` containing:

- `plan.md` — the plan for the mode-switch change window.
- `dpu-config/` — the DPU-side configuration: DOCA Flow pipeline, DTS config, firewall rules, management-plane bring-up.
- `host-config/` — the host-side configuration that complements the DPU: driver load, VF discovery, host-side limits.
- `verification.md` — the verification report: each of the five prerequisites with the evidence.
- `runbook.md` — the day-2 runbook: how to update the DPU, rotate the DPU-held keys, quarantine the DPU, decommission.

### Mode switch (plan.md)

1. Pre-switch baseline: host + NIC config inventory, current firewall rule set, active flows.
2. Change-window steps to switch from separated-host mode to DPU mode. Expected downtime; abort criteria per step.
3. Post-switch validation: host sees the correct VF; host loses access to NIC admin; DPU control is reachable via OOB only.
4. Rollback to separated-host mode if the switch must be undone.

### DPU-side configuration (dpu-config/)

- `flow-pipeline/` — DOCA Flow (or equivalent) program that implements the tenant-A policy:
  - Default-deny for egress and ingress at the fabric port.
  - Allow tenant-A compute enclave (by VNI / pKey / IP prefix — pick from Exercise 2's topology).
  - Allow shared storage enclave.
  - Allow DPU management-plane traffic on OOB.
- `telemetry/` — DOCA Telemetry Service config emitting per-flow counters, drop reasons, conntrack-table utilisation into the `mod-109` pipeline with the tenant label applied.
- `keys/` — illustration (not actual key material) of how tenant keys live on the DPU: directory layout, permissions, attestation-gated release mechanism. Actual keys stay sealed; the exercise is about the structure.
- `management/` — OOB VLAN, DPU management IP, SSH host-key, operator identity (RADIUS or local).

### Host-side configuration (host-config/)

- NIC driver load (should be the restricted VF driver).
- Host firewall: not required to enforce tenant isolation (that is the DPU's job) but should enforce host-local hygiene — drop non-tenant-prefix sources on the loopback-facing interfaces, etc.
- A host-side read-only observability hook for the tenant application to see its own flow counters without reaching DPU admin.

### Verification report (verification.md)

For each of the five prerequisites:

- **DPU mode.** Evidence: output of the DOCA mode query, screenshot or logged command showing "DPU mode" (vendor-specific CLI).
- **Signed firmware.** Evidence: firmware manifest, signature verification output.
- **Attested boot.** Evidence: attestation-service log entry for this DPU's boot, with the measurement values that matched expected.
- **Isolated management plane.** Evidence: host cannot ping DPU management IP; DPU management IP is reachable only via OOB VLAN; host has no kernel admin on the DPU's internal port.
- **DPU-held keys.** Evidence: host cannot read the tenant's long-term keys; DPU can use them for signing / encrypting but does not expose them on the host-visible VF.

### Day-2 runbook (runbook.md)

Minimum scenarios:

- **Firmware update.** How to update DPU firmware in a tenant-isolated way without the host operator having to approve.
- **Key rotation.** Rotate the tenant's long-term key on the DPU, with no cleartext exposure.
- **Attestation failure.** The DPU fails its periodic attestation. How is it quarantined by the fabric? What does the on-call do?
- **Mode drift.** A DPU in the fleet is found in separated-host mode. Fleet-wide detection + remediation steps.
- **Decommission.** Procedure to remove a DPU from service and wipe tenant keys before chassis return.

## Starter guidance

- **Read the DOCA documentation before touching hardware.** The BlueField programming model is not identical to a classical NIC; running `modprobe mlx5_core` is not a mode switch. The mode switch is a specific NVIDIA-documented procedure.
- **Use a non-production host.** The mode switch is destructive to the host's view of the NIC. Do not perform this against a running training workload.
- **Separate OOB first.** Before switching the DPU into DPU mode, physically / logically ensure the DPU OOB is wired to your management VLAN and you can SSH to it. If you lose DPU access during the mode switch you will need console / SCM access.
- **Flow pipeline before mode switch, if possible.** Author the DOCA Flow pipeline as a tested program *before* the production change. A pipeline authored in situ during the change window is a classical outage recipe.
- **Attestation is a contract with the platform team.** If your org does not have an attestation service, the exercise's attestation step reduces to "produce the measurement values that *would* be checked" plus an open question for the security peer. Mark it as such.
- **DPU-held keys: structure first, mechanism second.** The exercise is about *where* keys live and *who* controls them. A key stored in a host-visible filesystem directory called `/dpu-keys/` does not meet the bar.

## Acceptance criteria

You pass if `exercise-03/` has **all** of:

- [ ] Plan.md covers the baseline, change-window script, verification, and rollback.
- [ ] DPU is in DPU-mode (not separated-host mode) at the end of the exercise, with evidence.
- [ ] A working DOCA Flow (or equivalent) pipeline enforcing tenant-A policy, with default-deny semantics.
- [ ] DTS is emitting per-tenant counters into the `mod-109` pipeline with the tenant label applied.
- [ ] Host cannot reach the DPU management plane; DPU is reachable only via OOB VLAN.
- [ ] Host cannot read or modify tenant long-term keys; evidence of key placement and access control is in the verification report.
- [ ] Attestation evidence present (either real attestation log or an explicit "would-check-these-measurements" document with the open question).
- [ ] Day-2 runbook covers firmware update, key rotation, attestation failure, mode drift, decommission.
- [ ] Any factual claim that cannot be verified from vendor docs is marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Pensando / Giglio compare.** If a Pensando or Giglio DPU is available, repeat the exercise and produce a one-page mechanism-comparison table — which parts transferred, which required re-work, which concepts translate directly.
- **DOCA App Shield / Argus.** Add host introspection from the DPU side — a DPU-based agent reading host memory for canary signals. Document what is reasonable and what is not.
- **Chaos test.** Deliberately break one of the five prerequisites (e.g., route DPU management through the host OOB temporarily) and verify the fabric security controller detects the violation.
- **Multi-tenant DPU.** Extend the pipeline to enforce two tenants' policies on one DPU (one per VF). Document the per-VF label propagation into DTS and the per-tenant bandwidth cap.

## Submission format

Commit to your paired solutions repo as `mod-110/exercise-03/`:

- `plan.md` — the mode-switch plan.
- `dpu-config/` — flow pipeline, DTS config, keys-layout doc, management-plane config.
- `host-config/` — host-side complement.
- `verification.md` — the five-prerequisite evidence report.
- `runbook.md` — day-2 operations.
- Optional: `pensando-compare.md`, `app-shield-notes.md`, `chaos-notes.md`, `multi-tenant-extension.md` for stretch goals.
