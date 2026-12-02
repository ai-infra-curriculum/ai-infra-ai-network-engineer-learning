# exercise-03: OpenSM vs UFM — Subnet Manager Operation Dossier

**Estimated effort:** 3 hours

## Objective

Produce an **operational dossier** comparing OpenSM and UFM as subnet manager deployments on a representative AI cluster, with a recommendation for which to deploy in two specific scenarios. End state: a 3-4 page document that an ops-leaning teammate can use to make the deploy decision and operate either stack.

The exercise is a reference-reading plus hands-on configuration task; running OpenSM against a simulated topology is possible without a real fabric via [ibsim](https://github.com/linux-rdma/ibsim) and is encouraged.

## Prerequisites

- Chapter `03-subnet-manager-opensm-ufm.md`.
- [OpenSM source and docs](https://github.com/linux-rdma/opensm).
- [UFM Enterprise documentation](https://docs.nvidia.com/networking/display/ufmenterpriseumdocumentationv63).
- Optional: `ibsim` + a simulated IB topology for hands-on OpenSM boot.
- Optional: an SE / vendor contact who can share UFM evaluation access.

## Problem statement

Your organisation is spinning up two new AI pods:

- **Pod R (Research)** — 256 GPUs, one tenant, academic-research workload. No SHARP use expected. Topology: a 2-tier fat-tree Clos.
- **Pod P (Production neocloud)** — 4,096 GPUs, 20+ tenants, hot customer workloads, SHARP required, multiple SLAs, scheduler integration mandatory. Topology: 3-tier rail-optimised fat-tree.

Your leadership has asked you to produce one dossier covering:

1. What OpenSM vs. UFM each provide operationally.
2. Which to deploy on each pod and why.
3. The specific configuration for Pod R (full OpenSM configuration you would roll).
4. The high-level configuration shape for Pod P (UFM policy areas you would set up).
5. The failover, change-management, and observability model for each.

## Requirements

Structure the dossier as follows:

### 1. Feature matrix

A table comparing OpenSM and UFM across at least:

- Routing engines supported
- Max fabric size validated
- HA / failover model
- SHARP integration depth
- Telemetry / observability
- Multi-tenant policy enforcement
- API surface (REST, gRPC, config files)
- Licensing / cost
- Support model
- Upgrade cadence

Cite vendor docs for UFM-specific claims; cite OpenSM source / release notes for its.

### 2. Decision — Pod R

A 3-paragraph decision. Must address:

- Why OpenSM is the right call (or if it isn't, say so).
- What specifically about Pod R makes the decision different from Pod P.
- What you are explicitly giving up by choosing OpenSM, and how you mitigate.

### 3. OpenSM configuration for Pod R

Produce a complete `opensm.conf` and `partitions.conf` (and `root_guids.conf` / `qos-policy.conf` if applicable) with:

- The correct routing engine for a 2-tier fat-tree (`ftree`).
- At least two SM instances (primary + standby) with correct priorities — show the file for each host.
- `sweep_interval`, `max_op_vls`, `part_enforce` set appropriately.
- A single pKey for the one tenant.
- SL-to-VL table with compute / storage / management separation even though it's single-tenant — plan for future multi-tenancy.
- Annotations on every knob explaining why that value.

### 4. Decision — Pod P

A 3-paragraph decision explaining why UFM is the right call for Pod P. Must address:

- Which UFM features map to which Pod P requirements.
- The licensing posture — number of ports, cost model (cite UFM licensing structure as per NVIDIA docs; no need for actual price).
- The HA topology for the UFM management nodes.

### 5. UFM policy outline for Pod P

You will not produce a complete UFM config (the surface is broad and GUI-centric). Instead, enumerate the *policy areas* you would configure:

- SM clustering / HA topology.
- Per-tenant partition policy.
- QoS policy with SL-to-VL template per tenant tier.
- SHARP aggregation-manager resource allocation.
- Telemetry sinks (Prometheus, syslog, SIEM).
- Scheduler integration (Kubernetes CRDs, Slurm topology hooks).
- Change-management / audit-log retention.

For each, 2-3 sentences on what you would set and why.

### 6. Failover, change management, observability

A short section for each of:

- **Failover runbook.** Steps for both pods to verify the standby SM takes over cleanly.
- **Change-management.** Who approves a routing engine change, a partition change, an SM upgrade. Different answer for Pod R vs. Pod P.
- **Observability.** What metric you watch to confirm the SM is healthy — `sm_master`, sweep time, PerfMgr scrape rate.

## Starter guidance

- Begin with the feature matrix; many of the later sections drop out of it.
- For the OpenSM configuration, copy the example from Chapter 3 and modify. Do *not* invent knob names — if you are not sure whether a knob exists, grep `opensm.conf.in` in the OpenSM source.
- For Pod R, resist the urge to make it "production-grade" by over-engineering. A research pod wants simplicity.
- If using `ibsim`, you can actually boot your `opensm.conf` against a simulated 32-switch topology and confirm first-sweep success; include the sim session in your submission.
- For UFM, treat policy surfaces as *outlines* — the documentation is dense and the exercise is not "learn every UFM knob". It is "know what policy you'd set".
- Cite vendor docs for every claim; avoid uncited memory.

## Acceptance criteria

You pass if your dossier has **all** of:

- [ ] Feature matrix with at least 10 rows, every UFM-specific feature cited to the UFM docs.
- [ ] Pod R OpenSM decision is defensible and names at least one tradeoff.
- [ ] Pod R OpenSM configuration is a complete, syntactically valid set of files that `opensm` would consume (or `ibsim`-boot cleanly).
- [ ] Pod P UFM decision is defensible and cites the features Pod R did not need.
- [ ] Pod P UFM policy outline enumerates at least six policy areas with per-area reasoning.
- [ ] Failover runbook has concrete commands (e.g., `kill -HUP`, `sminfo`, `ufm_cluster status`).
- [ ] Change-management differentiates Pod R (lighter) from Pod P (more formal).

## Stretch goals

- **Fabric-size sensitivity analysis.** For OpenSM, model how sweep time scales with fabric size. What is the practical limit before `sweep_interval` must be >60 s? Cite any published OpenSM scalability benchmarks.
- **Hybrid deployment.** Research whether it is operationally sound to run UFM as SM and keep OpenSM as a backup (yes/no with reasoning). If yes, write the failover semantics; if no, write why.
- **Scheduler integration deep dive.** For Pod P, write a specific design on how UFM's partition API integrates with Slurm topology detection and with Kubernetes via the NVIDIA Network Operator. Cite the relevant NVIDIA Kubernetes docs.
- **SM failover injection test plan.** Write a game-day script that kills the master SM in staging and measures: time to standby promotion, impact on in-flight connection setups, impact on established QPs.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-103/exercise-03/`:

- `dossier.md` — the writeup.
- `pod-r/opensm.conf`, `pod-r/partitions.conf`, `pod-r/root_guids.conf`, `pod-r/qos-policy.conf` — the Pod R config.
- `pod-p/policy-outline.md` — the UFM policy outline.
- `failover-runbook.md`, `change-management.md`, `observability.md` — the short sections.
- `sim/` — if used, the `ibsim` session log.
- `sources.md` — cited vendor documentation.
