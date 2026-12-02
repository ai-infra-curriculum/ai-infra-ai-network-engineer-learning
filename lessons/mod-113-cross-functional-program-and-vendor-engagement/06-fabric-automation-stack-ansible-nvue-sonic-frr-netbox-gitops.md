# The Fabric Automation Stack: Ansible, NVUE, SONiC + SAI, FRR, NetBox, and GitOps

Your pod has 128 leaf switches, 32 spines, and 8 super-spines. Each switch has ~60 ports to configure (BGP peers, interface descriptions, QoS classes, PFC on compute-facing ports, ECN on uplinks, MTU, buffer profiles, authentication, telemetry streams). The hostnames, link endpoints, VLAN IDs, loopbacks, and IP addresses all cross-reference each other. The SRE change calendar permits one maintenance window every two weeks. Your Chapter 1 RACI puts you on the hook for changes within one business day of a ticket; your Chapter 7 change contract requires every change to be reviewable and rollback-safe.

None of that is possible if your changes are typed into a terminal. Fabric automation is the discipline that lets you ship configuration at the speed the SRE peer expects without dropping into "hero mode" during every rollout. This chapter is the operator-side automation stack: NetBox as source-of-truth, Ansible (or an equivalent orchestrator) as the execution engine, vendor-specific modules — NVIDIA NVUE, SONiC + SAI, FRR — as the rendering layer, and GitOps as the delivery model that glues the pipeline together.

Primary references:

- Red Hat *Ansible Network Automation* — `ansible.netcommon`, `arista.eos`, `cisco.nxos`, `juniper.junos`, `nvidia.nvue`. [docs.ansible.com/ansible/latest/collections](https://docs.ansible.com/ansible/latest/collections/).
- NVIDIA *NVUE* documentation (for Cumulus Linux and SONiC on Spectrum). [docs.nvidia.com/networking/display/cumulus](https://docs.nvidia.com/networking/display/cumulus).
- SONiC project documentation + SAI specification. [sonicfoundation.dev](https://sonicfoundation.dev/) and [github.com/opencomputeproject/SAI](https://github.com/opencomputeproject/SAI).
- FRRouting (FRR) user guide. [docs.frrouting.org](https://docs.frrouting.org/).
- NetBox source and documentation. [netbox.dev](https://netbox.dev/) and [github.com/netbox-community/netbox](https://github.com/netbox-community/netbox).
- OpenConfig and gNMI specifications. [openconfig.net](https://www.openconfig.net/) and [github.com/openconfig/gnmi](https://github.com/openconfig/gnmi).

## The reference stack

Five layers, bottom up:

```
┌────────────────────────────────────────────────────────┐
│ (5) GitOps pipeline                                     │
│     Git repo + CI + reviewer gates + rollout tooling    │
├────────────────────────────────────────────────────────┤
│ (4) Orchestrator                                        │
│     Ansible (or Nornir, Salt, custom)                   │
├────────────────────────────────────────────────────────┤
│ (3) Rendering layer                                     │
│     Jinja2 templates → NVUE YAML / SONiC config_db.json │
│         / FRR vtysh / vendor-specific CLI               │
├────────────────────────────────────────────────────────┤
│ (2) Source-of-truth                                     │
│     NetBox (DCIM + IPAM)                                │
├────────────────────────────────────────────────────────┤
│ (1) Target device model                                 │
│     NVUE / SONiC / EOS / NX-OS / Junos via API or CLI   │
└────────────────────────────────────────────────────────┘
```

Three design properties cross every layer:

1. **Source-of-truth is one layer, one system.** NetBox or equivalent. Two sources of truth is one source of truth plus one source of drift.
2. **Rendering is deterministic.** The same inputs always produce the same output. Jinja template + NetBox query = YAML config. No humans edit the rendered output; humans edit the source-of-truth and the templates.
3. **Delivery is reviewable and reversible.** Every rollout is a reviewed Git commit; every rollout has a rollback path that is tested in the same pipeline.

## Layer 2 — NetBox as source-of-truth

NetBox is the DCIM / IPAM system that stores the authoritative inventory: devices, racks, cables, interface connections, IP addresses, VLANs, VRFs, AS numbers, device roles, service tags, and custom fields for operator-specific labels (rail ID, pod ID, Scalable Unit ID). Anything your automation generates from should live in NetBox; anything that lives in a Confluence page is a drift source.

### What to store

- **Devices.** Switch models, chassis, line cards, HCAs, NICs, transceivers. Serial numbers. Lifecycle state (planned, staged, active, decommissioned).
- **Interfaces.** Every physical port with its parent chassis / module. Speed, duplex, admin state. For compute-facing ports, the rail ID and the host endpoint.
- **Cables.** Connecting interfaces to interfaces. Length, type, vendor.
- **IP addresses and prefixes.** Loopbacks, point-to-point links, management VRFs. Associated with the owning interface.
- **VLANs and VRFs.** For tenant separation (`mod-110`).
- **BGP AS numbers.** Per-device for underlay EBGP (`mod-107`).
- **Custom fields.** Rail (0 | 1 | ... | N), pod ID, Scalable Unit ID, change-advisory group, SLO tier.

### What NOT to store

- **State that the device owns.** Interface counters, BGP neighbour state, buffer occupancy. These come from telemetry (`mod-109`), not from NetBox. NetBox is desired-state; telemetry is actual-state.
- **Rendered configuration.** The rendering layer produces this on the fly from NetBox + templates. Storing rendered config in NetBox is a source-of-truth duplication.
- **Secrets.** NetBox has a secrets module but it is not a full secret management system. Use Vault / sealed-secrets / cloud KMS; reference them from NetBox by ID.

### API-first discipline

Everything in NetBox is reachable via a REST + GraphQL API. Your rendering layer, your monitoring reconciler, your topology-manifest generator (`mod-111`) all pull from the API — not from the NetBox UI. If a workflow requires clicking in the NetBox UI, that workflow is not automatable.

## Layer 3 — Rendering

### The common pattern

Jinja2 templates that:

1. Query NetBox for the device, its role, its interfaces, its cables, its BGP peers.
2. Expand the device's role into a collection of feature blocks (underlay BGP, PFC on compute-facing ports, telemetry subscriptions, authentication).
3. Render each feature block into the target NOS's config format.

Two realistic rendering targets for an AI fabric in 2026: **NVUE** (NVIDIA Cumulus or SONiC on Spectrum) and **SONiC** (community or distribution). Vendor-NOS paths (EOS, NX-OS, Junos) each have Ansible network collections that provide equivalent patterns.

### NVUE

NVUE (NVIDIA User Experience) is a declarative configuration layer on top of Cumulus Linux and Spectrum-NOS. Configuration is YAML; application is an atomic apply.

A minimal NVUE snippet for a BGP-unnumbered compute-leaf uplink:

```yaml
# Rendered from NetBox for leaf-07-pod-east-07
set:
  system:
    hostname: leaf-07-pod-east-07
  interface:
    swp1:
      type: swp
      description: "to spine-01 port swp12"
      link:
        mtu: 9216
        state: up
    swp2:
      type: swp
      description: "to spine-02 port swp12"
      link:
        mtu: 9216
        state: up
  router:
    bgp:
      enable: on
      autonomous-system: 65107
      router-id: 10.0.0.107
      neighbor:
        swp1:
          type: unnumbered
          remote-as: external
        swp2:
          type: unnumbered
          remote-as: external
      address-family:
        ipv4-unicast:
          enable: on
          network:
            10.0.0.107/32: {}
```

The template produces this YAML from NetBox data. The application model is `nv set ...` or `nv apply` through the NVUE API; the Ansible `nvidia.nvue` collection wraps both.

### SONiC

SONiC's configuration is `config_db.json`. The format is more low-level than NVUE: tables and keys match the SAI object model. For the same BGP-unnumbered pattern:

```json
{
  "DEVICE_METADATA": {
    "localhost": {
      "hostname": "leaf-07-pod-east-07",
      "bgp_asn": "65107",
      "type": "LeafRouter"
    }
  },
  "INTERFACE": {
    "Ethernet0": {
      "admin_status": "up",
      "mtu": "9216"
    },
    "Ethernet0|10.1.7.0/31": {}
  },
  "BGP_NEIGHBOR": {
    "10.1.7.1": {
      "name": "spine-01",
      "admin_status": "up",
      "asn": "65001",
      "holdtime": "180",
      "keepalive": "60"
    }
  }
}
```

SONiC provides CLI (`config` command), API (gNMI, REST on some distributions), and direct `config_db.json` injection as application methods. The Ansible SONiC collection supports gNMI and config-reload patterns.

### FRR

FRR (FRRouting) is the routing daemon that most Linux-based NOSes (Cumulus, SONiC) use under the hood. Direct FRR configuration (`frr.conf` via vtysh) is the lowest-level touch point; prefer NVUE / SONiC abstractions when available. Where you need FRR directly (e.g., a specific BGP parameter the higher-level abstraction does not yet expose), the templating pattern is the same — render from NetBox + Jinja into `frr.conf`, apply via vtysh.

### OpenConfig / gNMI as a first-class rendering target

OpenConfig is a vendor-neutral device data model; gNMI is the transport. Vendors (Arista, Cisco, Juniper, Nokia) ship OpenConfig support on their platforms with varying completeness. Where OpenConfig is mature on your chosen platforms, the rendering layer can produce OpenConfig JSON directly and push via gNMI, avoiding per-vendor templating. This is a strong operator-side choice for multi-vendor fabrics; it has roadmap risk where OpenConfig coverage is incomplete for AI-specific features (PFC per-queue tuning, buffer profiles). Chapter 2's QBR register tracks that gap.

## Layer 4 — Orchestration with Ansible

### Why Ansible

Ansible's network collections cover NVUE, SONiC, EOS, NX-OS, Junos, FRR, and others; it's push-based (no agent on the switch), it integrates with Git (playbooks are code), and it has a large ecosystem of modules. Alternatives (Nornir, Salt, custom Python) are viable; the patterns below apply to all of them.

### Inventory from NetBox

The authoritative pattern:

```python
# netbox-inventory.py — Ansible dynamic inventory source
import requests, json, os

NETBOX = os.environ["NETBOX_URL"]
TOKEN  = os.environ["NETBOX_TOKEN"]

headers = {"Authorization": f"Token {TOKEN}"}
resp = requests.get(
    f"{NETBOX}/api/dcim/devices/",
    params={"status": "active", "role": "leaf"},
    headers=headers
).json()

inventory = {
    "_meta": {"hostvars": {}},
    "all": {"children": ["leaf", "spine", "super_spine"]},
    "leaf":        {"hosts": []},
    "spine":       {"hosts": []},
    "super_spine": {"hosts": []},
}

for device in resp["results"]:
    role = device["role"]["slug"].replace("-", "_")
    hostname = device["name"]
    inventory[role]["hosts"].append(hostname)
    inventory["_meta"]["hostvars"][hostname] = {
        "ansible_host": device["primary_ip4"]["address"].split("/")[0],
        "netbox_id": device["id"],
        "rail": device.get("custom_fields", {}).get("rail"),
        "pod":  device.get("custom_fields", {}).get("pod"),
    }

print(json.dumps(inventory))
```

Ansible calls this script, reads the inventory, and runs playbooks against devices by role.

### Idempotent playbook pattern

Playbooks are idempotent: running them twice should be a no-op. The rendering layer produces a complete desired-state YAML; the Ansible module applies only the diff.

```yaml
# playbooks/leaf-config.yaml
- hosts: leaf
  gather_facts: no
  tasks:
    - name: Load NetBox-sourced data
      set_fact:
        device_data: "{{ lookup('netbox_lookup', ...) }}"
    
    - name: Render NVUE YAML
      template:
        src: templates/leaf.nvue.j2
        dest: /tmp/leaf-{{ inventory_hostname }}.yaml
      delegate_to: localhost
    
    - name: Apply NVUE YAML
      nvidia.nvue.config:
        config_file: /tmp/leaf-{{ inventory_hostname }}.yaml
        state: merged   # or 'replaced' depending on policy
        revision: pending
    
    - name: Commit NVUE revision with description
      nvidia.nvue.commit:
        description: "{{ ansible_run_tags | join(',') }} — {{ ci_commit_sha }}"
```

Three properties:

- **State: merged.** Ansible / NVUE compute the diff; nothing in the target is touched if it already matches the desired state.
- **Revision discipline.** NVUE's revision model (and SONiC equivalents via `config save`) means every apply is an atomic transition between known configurations. Roll forward and roll back are both supported.
- **Description with CI metadata.** The commit description includes the CI commit SHA and the playbook run tags. Post-change, you can correlate "who caused this?" to a commit.

### Dry-run and diff

Ansible's `--check --diff` runs the playbook without making changes and prints what would change. The dry-run is a Chapter 7 change-review attachment.

## Layer 5 — GitOps

### The pipeline

```
┌───────────────┐    ┌──────────────┐    ┌─────────────┐
│  NetBox       │───▶│  Render +    │───▶│  Diff       │
│  (DCIM/IPAM)  │    │  Validate    │    │  reviewable │
└───────────────┘    └──────────────┘    └──────┬──────┘
                                                │
                                      (PR approvals, etc.)
                                                │
                                                ▼
                                       ┌───────────────┐
                                       │  Canary roll  │
                                       │  (one leaf)   │
                                       └──────┬────────┘
                                              │
                            (burn-in evidence, SLO bounded canary pass)
                                              │
                                              ▼
                                       ┌───────────────┐
                                       │  Staged roll  │
                                       │  (rail-wide,  │
                                       │  then pod)    │
                                       └──────┬────────┘
                                              │
                                              ▼
                                       ┌───────────────┐
                                       │  Acceptance  │
                                       │  evidence +  │
                                       │  ticket close│
                                       └──────────────┘
```

Three Git repositories (or three directories in one monorepo, depending on size):

1. **Fabric config repo.** Templates, playbooks, group_vars. Changes trigger CI.
2. **NetBox-IaC repo.** Declarative NetBox data (device definitions, cable definitions, IP address blocks) — managed via Terraform or `pynetbox`-driven scripts.
3. **Policy / gates repo.** YAML policies for acceptance gates (`mod-112`), pre-change validation, change-review templates (Chapter 7).

### CI gates

Every PR runs:

- **Lint.** Jinja2 render test, YAML lint, JSON schema validation.
- **Simulation.** Where feasible: Containerlab / Batfish / vendor-provided simulators run the rendered config in a virtual topology and verify intent (BGP sessions come up, PFC applies to the right queues, VRFs isolate).
- **Diff rendering.** Compare rendered config against the deployed-state snapshot; produce a human-readable diff for reviewer attention.
- **Policy.** Gate against policy violations (e.g., "no change touches more than N devices in a single commit without an escalation approval").

### The rollout tooling

Chapter 7 covers this in detail. The highlights:

- **Canary.** One leaf at a time, often the leaf least critical to in-flight jobs. Apply, wait for burn-in evidence (`mod-112` Tier 2 burn-in micro-suite), compare counters pre / post.
- **Staged.** Rail-wide, then pod-wide. The staged path respects the rail isolation from `mod-106`.
- **Rollback.** Automated. If the canary fails the acceptance micro-suite, the pipeline reverts and pages. If the staged rollout fails, the pipeline reverts the affected rail and pages.

## A worked end-to-end example

Add a new leaf-07 to pod-east-07.

1. **NetBox update.** New device `leaf-07-pod-east-07`, role `leaf`, rail 1, pod `east-07`, interfaces, cables, loopback, BGP AS, routing adjacencies to spine-01 and spine-02. PR to NetBox-IaC repo.
2. **Fabric config repo PR.** No template changes; the new device appears in the Ansible dynamic inventory on the next run.
3. **CI.** Renders config for `leaf-07-pod-east-07`, lints, simulates (BGP session comes up with spine-01 and spine-02 in Containerlab), produces diff (new file, confirms nothing else changes).
4. **Review and approval.** Reviewer (another AI-NE) approves; SRE peer notes change.
5. **Canary.** Rollout script applies to `leaf-07-pod-east-07` only. NVUE apply, revision commit with CI SHA. Post-apply micro-suite: verify BGP neighbours up, interface state up, PortCounters clean for 300 s.
6. **Staged.** Not applicable here (only one new device); if a config change touched all leafs, this is where rail-by-rail staging runs.
7. **Acceptance.** Ticket closed; `mod-112` Tier 3 burn-in is scheduled on the pod for the next maintenance window.

Total engineer-time: 30 minutes active, a few hours wall clock. The automation stack's whole purpose is that this flow is routine, not heroic.

## The SONiC-centric variant

For operators who have committed to SONiC on white-box silicon, the stack shifts slightly:

- **Source-of-truth.** NetBox (unchanged).
- **Rendering.** Jinja → `config_db.json`. More tables, more keys; the pattern is similar.
- **Orchestration.** Ansible SONiC collection, or gNMI-based deployment.
- **Simulation.** SONiC's VM image is widely available; Containerlab with SONiC nodes is a good simulation target.
- **SAI awareness.** Features are exposed only to the extent SAI exposes them. A feature in the silicon but not in SAI is not accessible from SONiC. QBR escalation path: SAI PRs are the standards-grade escalation (Chapter 8).

## Common failure modes

- **"The NetBox data is kind of stale."** Then the rendered config is kind of stale, and the deployed config is kind of stale, and your diff is noise. Fix the stale: a quarterly audit of NetBox against reality is part of the Chapter 1 cadence. Automated reconcilers (comparing LLDP neighbours against NetBox cables, ARP tables against NetBox IP allocations) catch most of the drift.
- **"We can't simulate; the simulator doesn't support our feature."** True for AI-specific features, less true for core routing. Simulate what you can (BGP, interface config, VRF plumbing); dry-run + canary cover the simulator gap. Escalate the simulator gap to the vendor (Chapter 2).
- **"Idempotency broke because we changed state: merged to state: replaced halfway through a rollout."** Stop. Pick one policy, document it in the playbook. `state: merged` preserves human-only tweaks and complicates drift detection; `state: replaced` kills drift but requires NetBox to have every bit of config.
- **"Our templates have deeply nested conditionals and nobody understands them."** Then they are no longer maintainable. Flatten templates with role-specific overrides; share only the real shared blocks.
- **"We bypass the pipeline for emergencies."** Then the emergency becomes a drift source and the next maintenance window will re-override the emergency fix. Add an emergency-path lane to the pipeline (fast review, named approver, mandatory post-change reconciliation) instead of bypassing it.
- **"We have no rollback path."** Every rollout tool must have a tested rollback path. "Revert the commit and re-render" is the baseline; more sophisticated tools (NVUE revision revert, SONiC config save+restore, EOS rollback) are better.

## Multi-vendor automation

A fabric with multiple NOS vendors has either:

- **A shared abstraction layer.** Apstra (Juniper) or an operator-built equivalent that renders intent into per-vendor configs. Reduces per-vendor template toil at the cost of abstraction coverage (features not in the abstraction are not in the automation).
- **Per-vendor playbook paths.** Each vendor has its own role-specific templates. More duplicated work; more fidelity per vendor.

The trade-off is Chapter 4's build-vs-buy question in a different form. For most team-scope operators, per-vendor paths with shared *inventory* (NetBox) and shared *validation* (common CI gates) is the pragmatic middle.

## What this chapter does not cover

- **The specific syntax of every vendor's gNMI model.** The vendor documentation is authoritative; the point here is the pattern, not the per-SKU detail.
- **Full NetBox customisation.** NetBox has plugins, custom models, webhooks, and dozens of tuning knobs. This chapter assumes a conventional deployment.
- **Secret management.** Covered by `mod-110` and your platform's security program; here, treat secrets as opaque references.

## Summary

- Five-layer automation stack: GitOps pipeline → orchestrator (Ansible) → rendering (NVUE / SONiC / FRR / OpenConfig) → source-of-truth (NetBox) → target device model.
- NetBox stores desired-state DCIM + IPAM; telemetry (`mod-109`) stores actual-state. Desired-state and actual-state are two distinct systems joined by a reconciler.
- Rendering is deterministic (same input → same output); templates are role-oriented; apply is atomic with revision discipline.
- CI gates: lint, simulate (where feasible), diff rendering, policy. Every PR passes the gates before human review.
- Rollout is canary → staged → acceptance, with automated rollback on gate failure. Chapter 7 is the full seam with the SRE peer.
- Multi-vendor fabric: either shared abstraction (Apstra-like) or per-vendor playbook paths with shared NetBox + shared CI.
- Failure modes are predictable: stale NetBox, broken idempotency, emergency bypass, no rollback path. The failures are the inverse of the three cross-layer design properties (one source of truth, deterministic rendering, reviewable + reversible delivery).

Chapter 7 is the change-review-and-rollback contract with the SRE peer, built on top of this automation stack.
