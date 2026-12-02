# exercise-05: Ansible + NVUE / SONiC Fabric Automation

**Estimated effort:** 2 hours

## Objective

Build a minimal GitOps-driven fabric-config pipeline for a leaf-spine topology using Ansible + NVUE (or Ansible + SONiC), with NetBox as the IPAM source-of-truth, Jinja2 rendering, CI simulation via Containerlab, and a change-review + rollback contract per Chapter 7. The deliverable is a working repo you could point at a lab-scale topology and apply an idempotent BGP underlay from.

## Prerequisites

- Chapter [`06-fabric-automation-stack-ansible-nvue-sonic-frr-netbox-gitops.md`](../06-fabric-automation-stack-ansible-nvue-sonic-frr-netbox-gitops.md) — the full five-layer stack.
- Chapter [`07-change-review-and-rollback-contract-with-sre.md`](../07-change-review-and-rollback-contract-with-sre.md) — the change contract this pipeline exposes.
- `mod-107` (congestion-control-and-routing) and `mod-106` (topology-and-rail-engineering) — the BGP underlay patterns the pipeline renders.
- Working knowledge of Ansible, Jinja2, Git, and either Containerlab or an equivalent simulator (e.g., GNS3 with SONiC VMs, or a vendor-provided emulator).

## Problem statement

### The reference topology

A minimal 2-spine × 4-leaf fabric. BGP-unnumbered EBGP underlay, one AS per device. 400G links between leaf and spine. No overlay for this exercise (keep the scope minimal); hooks for adding overlay in a stretch goal.

```
          spine-01 (AS 65001)       spine-02 (AS 65002)
         /     |     |     \       /     |     |     \
        /      |     |      \     /      |     |      \
     leaf-01  leaf-02  leaf-03  leaf-04
     (65101)  (65102)  (65103)  (65104)
```

Each leaf: 2 uplinks (one to each spine). Each spine: 4 downlinks (one to each leaf). Compute-facing ports on the leafs are stubs for this exercise; you may render descriptions without live clients.

### Platform choice

Choose **one**:

- **Option NVUE.** NVIDIA Cumulus Linux / NVUE-managed Spectrum NOS. Ansible collection: `nvidia.nvue`. Simulation: Containerlab with Cumulus VX nodes (or the Cumulus NVUE-capable image).
- **Option SONiC.** Community SONiC or a distribution. Ansible collection: `sonic.sonic` or direct gNMI. Simulation: Containerlab with SONiC-VS nodes.

Both are fine. Pick based on your team's committed direction from Exercise 3.

### Deliverables

Commit to `mod-113/exercise-05/` in your paired solutions repo:

- `automation/` repository root.
  - `README.md` — pipeline overview, platform choice, run instructions.
  - `inventory/` — dynamic-inventory script + sample static inventory for simulation.
  - `netbox/` — fixtures or scripts that populate NetBox for this topology.
  - `templates/` — Jinja2 templates per role (spine, leaf).
  - `playbooks/` — Ansible playbooks (render, apply, rollback).
  - `group_vars/` — shared group variables.
  - `host_vars/` — per-host overrides (preferably derived from NetBox at render time).
  - `ci/` — CI configuration (GitHub Actions / GitLab CI / whatever your repo uses).
  - `simulation/` — Containerlab topology files.
  - `change-review/` — change-review templates per Chapter 7.
  - `rollback/` — rollback playbook + pre-apply-state capture script.

## Requirements

### 1. NetBox IPAM source-of-truth

Populate (or provide the fixtures to populate) NetBox with:

- Six devices: 2 spines + 4 leafs, each with role + custom fields (`pod`, `rail`, `asn`).
- Interface definitions for leaf-to-spine links.
- Cables connecting the interfaces.
- Loopback IPs (one per device).
- Point-to-point /31 prefixes (where used) or confirmation that BGP-unnumbered is the chosen pattern.

Acceptable patterns:

- NetBox YAML fixtures that can be loaded via `netbox-docker` import or similar.
- A `pynetbox`-driven script that populates a live NetBox dev instance.

The inventory script reads from NetBox (via API); it does not read static YAML files for topology data.

### 2. Rendering (`templates/` + `playbooks/render.yaml`)

Jinja2 templates that produce device-specific NVUE YAML (or SONiC `config_db.json`) covering:

- Hostname, system settings.
- Interface definitions for every leaf-to-spine link (admin state up, MTU 9216 or your chosen value, descriptions linked to the remote end).
- BGP underlay: per-device AS, router ID, unnumbered neighbours on the appropriate interfaces, IPv4 unicast address-family, loopback advertisement.

The rendered artefacts are placed under `rendered/<hostname>.yaml` (or `.json` for SONiC). A render-only playbook writes them locally; no device is touched by `render.yaml`.

### 3. Orchestration (`playbooks/`)

- `playbooks/render.yaml` — renders only, writes to `rendered/`.
- `playbooks/apply.yaml` — applies to the target device(s). Idempotent. Supports `--check --diff`.
- `playbooks/rollback.yaml` — rolls back to the previous saved revision.
- `playbooks/verify.yaml` — post-apply verification: BGP sessions up, interface state up, basic counters clean.

### 4. CI (`ci/`)

A CI pipeline that runs on every PR:

- Lint Jinja2 (`j2lint` or equivalent).
- Lint YAML (`yamllint`).
- Render templates for the full topology against a snapshot of NetBox state (fixture-based; CI does not hit live NetBox).
- Simulate: spin up the Containerlab topology, apply the rendered config, verify BGP sessions converge.
- Produce a rendered-diff artefact that shows the per-device config diff from the previous Git ref.

### 5. Simulation (`simulation/`)

A Containerlab (or equivalent) topology file for the 2-spine × 4-leaf fabric with your chosen NOS. The same Ansible inventory + playbooks must run against the simulation unmodified.

### 6. Change-review (`change-review/`)

A per-change template per Chapter 7 (`change-review-template.md`) and an example filled-in change ticket for one representative change (e.g., "add a BGP neighbour attribute to all leafs").

### 7. Rollback (`rollback/`)

- `rollback/capture-pre-apply-state.sh` — captures the pre-apply state of each target device (NVUE revision snapshot, SONiC `config save`, or equivalent).
- `rollback/rollback-playbook.yaml` — the rollback path.
- A documented test: run `apply.yaml`, verify BGP up, then run `rollback.yaml`, verify the device returns to the captured state.

## Starter guidance

- **Start with one device.** Get render → apply → verify → rollback working against a single leaf in the simulator. Then expand to the full topology.
- **BGP-unnumbered is simpler than numbered.** Unless you have a reason to use /31 point-to-point IPs, prefer unnumbered. NVUE and SONiC both support it well.
- **Idempotency is the contract.** Running `apply.yaml` twice against a converged state should be a no-op. Verify this explicitly in your README.
- **Document the simulator limitations.** Containerlab's Cumulus VX / SONiC-VS images may not implement every feature your rendered config uses. Note which features are "simulated only" and which are "will apply on real silicon but not here."
- **Keep secrets out of the repo.** Even in a lab, don't commit device passwords. Use Ansible vault or environment variables; document the pattern in README even if the lab uses placeholder secrets.
- **The change-review template is the point.** The automation is the mechanism; the change-review contract is what makes it operationally safe. Fill in the example change ticket thoroughly, with baselines + rollout plan + rollback trigger + post-change evidence placeholders.
- **CI simulation is the pre-flight.** The whole point is "the change passed simulation before it ever touched a device." If your CI runs render + lint but not simulation, add simulation; it is the highest-value gate.

## Acceptance criteria

You pass if `mod-113/exercise-05/automation/` contains:

- [ ] `README.md`: platform choice, repo tour, run instructions, lab-vs-production caveats.
- [ ] `inventory/`: dynamic-inventory script reading from NetBox (or equivalent); static inventory as a fallback for pure-simulator runs.
- [ ] `netbox/`: fixtures or scripts that populate the required topology.
- [ ] `templates/`: Jinja2 templates per role covering hostname, interfaces, BGP underlay.
- [ ] `playbooks/`: `render.yaml`, `apply.yaml`, `rollback.yaml`, `verify.yaml`.
- [ ] `ci/`: lint + render + simulation + rendered-diff job(s) on every PR.
- [ ] `simulation/`: Containerlab topology file, runnable against the chosen NOS image.
- [ ] `change-review/change-review-template.md` + one filled example.
- [ ] `rollback/`: pre-apply state capture + rollback playbook + a documented test showing it round-trips.
- [ ] Idempotency verified: `apply.yaml` twice in a row on a converged state is a no-op.

## Stretch goals

- **Overlay.** Add EVPN-VXLAN overlay to the rendering + verify a type-5 (prefix) route reaches all leafs in the simulator.
- **Multi-vendor rendering.** Add a second rendering target (e.g., Arista EOS or Juniper Junos) so the same NetBox data produces both NVUE and EOS output. Useful for Chapter 6's multi-vendor-fluency practice.
- **OpenConfig / gNMI deployment path.** Replace (or add) a gNMI-based application path that pushes OpenConfig-modelled config.
- **Policy gate.** Add a policy-check gate in CI that fails if a PR would touch more than N devices without an "escalation-approved" label.
- **Telemetry verification.** After `apply.yaml`, verify a Prometheus endpoint on the devices exposes the expected counters (`mod-109`). If your simulator supports it, scrape and show the result.

## Submission format

Commit to your paired solutions repo as `mod-113/exercise-05/`:

- `automation/README.md`
- `automation/inventory/`
- `automation/netbox/`
- `automation/templates/`
- `automation/playbooks/`
- `automation/group_vars/`
- `automation/host_vars/`
- `automation/ci/`
- `automation/simulation/`
- `automation/change-review/`
- `automation/rollback/`
- Optional: `automation/overlay/`, `automation/multi-vendor/`, `automation/gnmi-path/`, `automation/policy-gates/`, `automation/telemetry-verify/` for the stretches.
