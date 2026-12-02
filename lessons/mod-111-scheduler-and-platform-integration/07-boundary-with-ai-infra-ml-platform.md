# Boundary with `ai-infra-ml-platform` — the Fabric-Aware-Scheduling Contract

Every chapter so far named a knob: `topology.conf`, pyxis, `NicClusterPolicy`, pKey, ResourceFlavor, PMIx, UCX. Each is a scheduler-side or fabric-side control. None of them is a *user-facing API*. Researchers do not write `SriovIBNetwork`; they submit a `TrainingJob` and expect 512 GPUs with good AllReduce performance to appear.

The missing layer — the one that turns "please train this model" into "a Kubernetes MPIJob against the right ClusterQueue with the right topology affinity, backed by the right SR-IOV pool, with the right NCCL env" — is the **ML platform**. That is a different role: `ai-infra-ml-platform` (peer, level 30). This module does not own it. This chapter is the *handoff* — what this module gives the peer, what the peer gives back, and the one-page contract document that keeps the two roles out of each other's incident reviews.

Primary references:

- Google SRE Workbook, Chapter 1 "How SRE Relates to DevOps" — on role boundaries. [sre.google/workbook](https://sre.google/workbook/).
- Team Topologies, Skelton & Pais — on platform-stream-aligned boundaries.
- Kubernetes custom-resource layering (Operator → Platform → Tenant) — [kubernetes.io/docs/concepts/architecture/controller](https://kubernetes.io/docs/concepts/architecture/controller/).

## The two-role contract

| Role | Owns | Does not own |
|---|---|---|
| `ai-network-engineer` (this track, level 35) | The fabric. Topology discovery and `topology.conf`. SR-IOV pool design + pKey / VLAN / VRF mapping. OFED driver versioning. NCCL / UCX environment baseline. Operator CRs (`NicClusterPolicy`, `SriovNetwork`). Capacity plan per tenant pool. SLI for fabric-attributed collective tail (`mod-109`). | The research-user-facing API. Hyperparameter tuning. Framework version pinning. Checkpoint-storage design. Cost / chargeback. Notebook / IDE experience. |
| `ai-infra-ml-platform` (peer, level 30) | The research-user-facing API — `TrainingJob` / `Experiment` CRs or their proprietary equivalents. Hyperparameter search, checkpoint IO, dataset mounts. Image management for the research team. Job accounting + chargeback. The user docs and tutorial trajectory. | The fabric. SR-IOV pool allocation. Partition design. OFED / NCCL internals. Fabric telemetry. |

The practical seam: **the platform peer's `TrainingJob` controller emits a `MPIJob` (or similar) against a Kueue ClusterQueue this module has provisioned, with topology affinity labels this module has populated, consuming an SR-IOV resource this module has configured.** The contract is a document — not a code dependency in either direction.

## The handoff document — fabric-aware-scheduling contract

Every production cluster ships one of these. It is the API surface between the two roles, and it changes only through a reviewed PR.

```
# Fabric-Aware Scheduling Contract — <cluster-name>
version: <semver>
provider: ai-network-engineer-team
consumer: ai-infra-ml-platform-team
reviewed: <date>, <next_review>

## 1. Cluster shape
- Node inventory: 512 × DGX-H100 (8× H100, 4× ConnectX-7).
- Rail layout: 4 rails per host; one HCA per rail.
- Leaf-spine topology: N leaves, M spines, non-blocking; pointer to `mod-106` topology doc.
- Fabric substrate: InfiniBand NDR / RoCEv2 / mixed.

## 2. Scheduler bindings
- Slurm partition names: `h100-prod`, `h100-dev`, `h100-interactive`.
- Kubernetes namespaces per tenant: `tenant-a-training`, `tenant-b-training`.
- Kueue ClusterQueues per tenant: `tenant-a-training`, `tenant-b-training`.
- ResourceFlavors: `h100-rail0` ... `h100-rail3`, `h100-any-rail`.
- Volcano queues (if used): `tenant-a-batch`, `tenant-b-batch`.

## 3. Tenant pool capacity
Per tenant, per pool:
- SR-IOV pool name: `nvidia.com/rail0_tenantA`.
- Max concurrent VFs: 256 (across 32 nodes × 8 VFs/HCA).
- pKey (IB) / VLAN (Ethernet): 0x0a01 / 100.
- Service Level / Traffic Class: SL3 / TC3.
- ETS / headroom reservation (see `mod-110` Chapter 2): tenant A gets 40% ETS on TC3.

## 4. Topology labels — the labels on each node that the platform peer may rely on
- `topology.kubernetes.io/zone` — rack-aggregated zone.
- `kubernetes.io/hostname` — node hostname.
- `topology.network.ai/rack=<rack-id>`.
- `topology.network.ai/leaf-rail0=<leaf-id>` ... (per rail).
- `topology.network.ai/spine-rail0=<spine-id>` ... (per rail).
- `topology.network.ai/rail-count=4`.

Discovery source: `ibnetdiscover` (IB) or LLDP (Ethernet), re-reconciled nightly and on every fabric change.

## 5. Environment baseline
Env variables the fabric team guarantees are set on every pod admitted into tenant-X pools:
- `NCCL_SOCKET_IFNAME` — comma-separated list of the 4 rails' interfaces.
- `NCCL_IB_HCA` — comma-separated list of the 4 HCAs.
- `NCCL_IB_GID_INDEX` — 3 (RoCEv2) or unset (IB).
- `NCCL_IB_TC` — 106 (DSCP for TC3).
- `NCCL_IB_SL` — 3 (SL3, IB only).
- `NCCL_TOPO_FILE` — `/etc/nccl/topo.xml`.
- `UCX_NET_DEVICES` — comma-separated list of the 4 HCAs.
- `UCX_IB_PKEY` — tenant pKey (IB only).
Injection mechanism: the GPU Operator's `clusterPolicy.toolkit.env` section, or a mutating admission webhook in the platform-peer namespace.

## 6. Container image baseline
Images the platform peer may use:
- `nvcr.io/nvidia/pytorch:<ver>-py3` — baseline training image; PMIx X.Y.Z, OFED driver W.X.
- Custom images must declare PMIx version in a label `platform.ai/pmix-version`; the cluster's expected version is published here.

## 7. Capacity plan
Per tenant pool:
- Current VF allocation / utilisation.
- Projected growth for the next quarter.
- Rolling-upgrade policy (e.g., 1 node at a time; OFED upgrade window).

## 8. SLIs the platform peer may consume
From `mod-109` SLI catalogue (names only; definitions in `mod-109`):
- `fabric_collective_tail_p99` per namespace + per leaf.
- `fabric_pfc_pause_duration_tc3_per_tenant` (Ethernet).
- `fabric_pkey_violation_rate_per_tenant` (IB).
- `scheduler_gang_admit_latency_per_queue` (Kueue metric, re-scoped to tenant).

The platform peer surfaces these in the research-user dashboard; this module's SLI catalogue is the source of truth.

## 9. Change coupling
Changes in this module that break the contract:
- Adding / removing a rail (changes label schema).
- Changing pKey allocation (changes partition.conf and operator CRs).
- Changing OFED / PMIx version (may break the user's image).
- Reducing a pool's VF count below the platform peer's committed quota.

All require coordinated change windows with the platform peer. The peer's reciprocal list is their job to publish.

## 10. Known deficiencies
- Any topology-label coverage gap (e.g., some nodes without rail labels).
- Any env variable the baseline cannot guarantee (e.g., `NCCL_TOPO_FILE` missing on nodes still in a legacy pool).
- `<!-- needs-research: ... -->` blocks for unverified claims.

## 11. Change log
Semver-tagged change history.
```

Like every handoff in this track, the artefact is *versioned with the configuration it describes*. A new SR-IOV pool is not deployed until the contract updates and the platform peer acknowledges the change.

## What the platform peer does with it

The platform peer's workflow, abbreviated:

1. **Translates user intent into Kubernetes resources.** A `TrainingJob` CR becomes an `MPIJob` plus the right labels / annotations, pulled from this contract's "scheduler bindings" and "env baseline" sections.
2. **Enforces the user-visible API.** Fields on the `TrainingJob` — "I want 512 GPUs, I want rail-affine placement, I want checkpointing to the shared filesystem" — are mapped to the fabric-side mechanics documented here.
3. **Publishes the dashboard.** User-visible metrics (queue wait time, gang admit latency, collective tail) are re-exports from this module's SLIs via the contract's SLI section.
4. **Owns the on-call for user-visible issues.** "My training is slow" lands on the platform peer first; they correlate against the SLIs in section 8; if the root cause is on the fabric side (PFC storm, bad optic, misconfigured VF), they escalate to this module with the SLI evidence.
5. **Negotiates capacity.** If a tenant needs more VFs than the current pool allows, the platform peer files the capacity-change request against this module.

The platform peer **does not**:

- Directly patch `NicClusterPolicy` or `SriovNetwork` CRs.
- Modify `topology.conf` or `partitions.conf`.
- Set per-tenant pKey values.
- Install OFED or Multus.

If the peer ever does any of the above, the contract is broken and the escalation path is to re-ratify it.

## Where the two roles trip over each other

Two boundary failures recur often enough to be worth naming explicitly.

### Failure 1 — "the image pinning fight"

The platform peer wants to pin the training image to a specific Framework version for reproducibility. This module wants to upgrade OFED or PMIx for a security patch. If the platform's pinned image has a PMIx version older than the cluster's PMIx server, launches fail.

Resolution: the **PMIx + OFED versions are owned by this module**, published in the contract (section 6), and the platform peer's image-build pipeline rebuilds against the published version on every bump. The platform peer never pins PMIx; they pin the framework version and rebuild the container against the current PMIx when needed.

### Failure 2 — "the quota-vs-pool mismatch"

The platform peer publishes a user-facing quota ("you get 256 GPUs"). This module publishes an SR-IOV pool capacity ("tenant A pool has 256 VFs"). The two can drift: the platform may have promised 256 GPUs but allocated them across two Kueue flavors, while this module's pool for one of the flavors has only 128 VFs.

Resolution: the ClusterQueue flavor-to-pool mapping is in the contract (section 2 + 3); a quota increase on the platform side is a PR against the contract, which this module merges only after the SR-IOV pool is actually expanded. "Promise then provision" is backwards.

## The one-page policy

For a two-role team shipping a cluster, the contract fits on one page. Here is a worked example (abridged and labelled; use as a template, not a spec):

```
Cluster: production-west-1, 512 × DGX-H100, InfiniBand NDR, 4-rail
Fabric team: ai-network-engineer-team <alias>
Platform team: ai-infra-ml-platform-team <alias>

Scheduler: Slurm 24.05 (primary HPC workloads) + Kubernetes 1.29 (research / interactive)

Tenants:
  A — internal research       | pKey 0x0a01 | 256 VFs across 32 nodes | TC3 ETS 40%
  B — internal production     | pKey 0x0b01 | 512 VFs across 64 nodes | TC3 ETS 40%
  C — interactive / shared    | pKey 0x0f01 shared + per-user         | TC0 ETS 5%

Image baseline:
  nvcr.io/nvidia/pytorch:24.07-py3 — PMIx 4.2.x, OFED 24.04-x, NCCL 2.20
  Custom images: label platform.ai/pmix-version=4.2 required.

Labels:
  topology.network.ai/rack       [all nodes]
  topology.network.ai/leaf-rail0 [all nodes]
  ...per rail...

Env baseline (set on every pod by GPU Operator):
  NCCL_SOCKET_IFNAME=ibs1f0,ibs1f1,ibs1f2,ibs1f3
  NCCL_IB_HCA=mlx5_0:1,mlx5_1:1,mlx5_2:1,mlx5_3:1
  NCCL_IB_SL=3    NCCL_IB_TC=106    NCCL_TOPO_FILE=/etc/nccl/topo.xml
  UCX_NET_DEVICES=mlx5_0:1,mlx5_1:1,mlx5_2:1,mlx5_3:1
  UCX_IB_PKEY=<tenant>

Change coupling:
  OFED / PMIx / NCCL major bump → 2-week notice; platform team rebuilds images in parallel.
  SR-IOV pool capacity change → 1-week notice; platform team updates ClusterQueue flavor quotas.

Contract version: 1.3.0
Last reviewed: 2026-10-15   Next review: 2026-12-15
```

## Where this chapter sits

Chapter 1 built the Slurm side of placement; Chapter 2 added the container runtime; Chapters 3–4 built the Kubernetes side, SR-IOV pool, and partition integration; Chapter 5 added gang scheduling; Chapter 6 covered the env-plumbing catalogue. This chapter closes the loop: **none of it is a user API.** The user API is owned by the `ai-infra-ml-platform` peer; this chapter is the document that keeps the two roles aligned.

## Summary

- The `ai-infra-ml-platform` peer owns the research-user-facing API — `TrainingJob` CRs, image builds, user dashboards, chargeback. This module owns the fabric-aware-scheduling contract that plugs in underneath.
- The handoff is a document — the fabric-aware-scheduling contract — covering cluster shape, scheduler bindings, tenant pool capacity, topology labels, env baseline, image baseline, SLIs, change coupling.
- The contract is versioned with the configuration it describes; a new SR-IOV pool is not deployed until the contract updates and the peer acknowledges.
- The two recurring failure modes are the "image pinning fight" (platform pins old framework image that linked against old PMIx; this module's OFED/PMIx bump breaks launches) and "quota-vs-pool mismatch" (platform promises more quota than the SR-IOV pools provision). Both are preventable by making the contract the single source of truth.
- The contract fits on one page. If it does not, the role boundary is leaking and the artefact needs re-scoping.
