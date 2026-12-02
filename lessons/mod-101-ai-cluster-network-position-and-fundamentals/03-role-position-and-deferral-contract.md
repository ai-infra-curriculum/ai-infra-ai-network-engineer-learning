# Your Position on the Ladder — What This Role Owns and What It Defers

Being effective at level 35 in the AI Infrastructure family means knowing what is on your desk and what is not. An AI Network Engineer who tries to also own the SLO contract, the inference engine, the CUDA kernels, and the adversarial-defence posture will be mediocre at all five jobs. An AI Network Engineer who understands the **deferral contract** — the written-down list of what they do, what their peers do, and what their platform assumes they do — is the one who gets hired and promoted.

This chapter writes that contract down.

## The level ladder, in one picture

```
L60+ ─ ai-infra-principal-architect  (multi-region, custom-silicon, standards leadership)
L50+ ─ ai-infra-principal-engineer   (same scope, IC track)
L45  ─ ai-infra-senior-architect     (organisation-wide AI DC architecture)
L40  ─ ai-infra-architect            (team-of-teams, multi-year AI infra strategy)
L40  ─ ai-infra-team-lead            (people management)

L35 ─ ai-infra-ai-network-engineer  ← YOU — the fabric slice
L35 ─ ai-infra-inference-engineer    (the serving stack)
L35 ─ ai-infra-performance           (the kernel / compiler stack)
L35 ─ ai-infra-sre                   (reliability / SLO / incident command)
L35 ─ ai-infra-security              (adversarial defence, MLSecOps)

L30 ─ ai-infra-senior-engineer       (senior-generalist IC)
L30 ─ training-pipeline-engineer     (primary consumer of the fabric)
L30 ─ ai-infra-ml-platform           (self-service platform)
L30 ─ ai-infra-mlops                 (CI/CD for ML)

L20 ─ ai-infra-engineer              (K8s, Terraform, cloud, classical DC networking)
L10 ─ ai-infra-junior-engineer       (Linux, Git, Python, HTTP, packaging)
```

Think of it as a dependency graph pointing downward: everything above you consumes what you own; everything below you is a prerequisite you do not re-teach.

## What this role owns (primary coverage)

Your slice is the **GPU-cluster interconnect**, end to end:

- **Intra-node GPU fabric** — NVLink, NVSwitch, NVLink Switch System / GB200 NVL72 rack fabric, PCIe Gen5/6, CXL perspective, GPUDirect RDMA / GPUDirect P2P (`mod-102`).
- **Inter-node compute fabric** — InfiniBand (`mod-103`), lossless-Ethernet RoCEv2 (`mod-104`), Ultra Ethernet Transport (`mod-104`, `mod-107`).
- **Collective communication engineering** — NCCL / RCCL / oneCCL / MSCCL / SHARP / UCX / libfabric, MPI integration, NCCL-hang diagnosis (`mod-105`).
- **Topology engineering** — fat-tree / Clos parameter derivation, rail-optimised authoring, DragonFly+ / Slingshot compare-points, optics BOM (`mod-106`).
- **Congestion control, routing, QoS** — DCQCN / HPCC / Timely / Swift / EQDS / IRN theory and production tune, adaptive routing, packet spraying (`mod-107`).
- **Storage fabric integration** — GPUDirect Storage, Lustre / WEKA / VAST / DAOS / CephFS fabric contracts, NFS-over-RDMA (`mod-108`).
- **Fabric observability and telemetry** — UFM, NetQ, DOCA Telemetry, gNMI/OpenConfig, DCGM, Prometheus; the **fabric-SLI catalogue** (`mod-109`).
- **Fabric security and multi-tenant isolation** — MACsec, pKey, VRF, EVPN-VXLAN, BlueField DPU trust boundaries, pod isolation (`mod-110`).
- **Scheduler and platform integration** — topology-aware Slurm (`topology.conf`, `--switches`, pyxis/enroot), topology-aware Kubernetes (NVIDIA Network Operator, SR-IOV CNI, Multus, Kueue/Volcano, MPI Operator) (`mod-111`).
- **Qualification, benchmarking, and AI-specific incident response** — burn-in protocols, perftest / nccl-tests / OSU / MLPerf / HPL sweeps, NCCL-hang / RoCE-microburst / silent-data-corruption triage (`mod-112`).
- **Cross-functional AI-fabric program** — vendor engagement, build-vs-buy, reference-architecture translation, UEC / OCP / IETF engagement at IC scope (`mod-113`).

**Deliverable archetypes you own:** topology diagrams with cable-count BOM; NCCL tuning cookbooks; DCQCN tune for a given switch+NIC generation; subnet-manager configs; fabric-SLI dashboards and alert rules; burn-in reports with accept/reject gates; vendor-ask lists for the next generation.

## What you do *not* own — the deferral contract

### Down to `ai-infra-engineer` (level 20) — classical DC networking base

This role **extends** the classical DC networking base; it does not re-teach it. Assumed fluent coming in:

- **BGP** (iBGP / eBGP, unnumbered BGP, route reflectors, ECMP), **OSPF** areas and LSA types, **BFD** for sub-second failure detection.
- **VXLAN** overlay, **EVPN** control plane ([RFC 7432](https://www.rfc-editor.org/rfc/rfc7432), [RFC 8365](https://www.rfc-editor.org/rfc/rfc8365)), **VRFs**.
- **LACP / LAG / MLAG** link aggregation, **ACLs**, basic firewall reasoning, **PTP** fundamentals.
- **Kubernetes**, **Terraform**, **Docker**, cloud networking primitives (VPC, routing, subnets, NAT, transit gateways, ExpressRoute / Direct Connect / Interconnect).
- **Linux networking** — `ip`, `tc`, `ethtool`, `netlink`, qdiscs, nftables, sysctl.

If a design review goes into deep L2/L3 campus plumbing, management-pod routing, or classical overlay EVPN, link out — do not re-teach. The AI-fabric *application* of those skills (pKey mapping, EVPN-VXLAN as a tenant-isolation primitive, VRF-per-tenant) stays here.

### Down to `ai-infra-junior-engineer` (level 10) — engineering craft

Linux, Git, Python, shell, HTTP, packaging are prerequisites, not content. If your Python is shaky, backfill before `mod-105`.

### Sideways at level 35 — the four peer boundaries

Each level-35 peer in the AI Infrastructure family owns one axis of a large shared problem. Memorise these boundaries; they appear in design-review conversations every week.

**↔ `ai-infra-inference-engineer` (peer, level 35).**
- *Peer owns.* Engine internals — vLLM, SGLang, TensorRT-LLM, NVIDIA Dynamo; continuous batching, PagedAttention, speculative decoding, KV-cache management, disaggregated prefill/decode scheduling.
- *You own.* The fabric those engines ride on — NIC placement, rail assignment, NCCL/RCCL tuning for inference collectives, cross-node KV transfer paths over RDMA, GPUDirect RDMA from engine to engine.
- *Joint ownership.* Multi-node inference collective tuning. The NCCL env-var cookbook is yours; the decision of which collectives the engine emits is theirs.

**↔ `ai-infra-performance` (peer, level 35).**
- *Peer owns.* CUDA kernel authoring, Nsight-Compute → SASS profiling depth, fused-kernel engineering, compression (FP8, MXFP6, INT4) craft, compiler stacks (Triton, cuDNN, cuBLAS, cutlass).
- *You own.* Reading profiler output at triage level — enough to say "the collective is the bottleneck, not the kernel". Fabric tuning (NCCL algo, chunk size, rail assignment) when the profile shows a communication tail.
- *Joint ownership.* Overlap / pipelining strategy (CUDA streams, NCCL async, `coalesce` groups). The compute-communication overlap percentage is a shared SLI.

**↔ `ai-infra-sre` (peer, level 35).**
- *Peer owns.* SLO methodology, error-budget contract, incident command, post-mortem culture, chaos engineering practice, availability engineering.
- *You own.* The **fabric-SLI catalogue** — link flaps, symbol / CRC errors, PFC pauses, ECN marks, CNPs, `PortRcvDiscards`, adaptive-routing event counts, NCCL tail-latency, hang signatures. On-call runbooks for AI-specific incidents (NCCL hangs, RoCE microbursts, silent data corruption).
- *Joint ownership.* Joint post-mortems after any training-job stall. The SRE peer owns the contract that consumes your SLIs.

**↔ `ai-infra-security` (peer, level 35) and cross-family `security-learning`.**
- *Peer owns.* Deep adversarial-ML, prompt injection, data-poisoning defence, model-weight supply chain, MLSecOps CI/CD controls, red-team exercises.
- *You own.* The **fabric-security slice only** — MACsec on inter-DC links, pKey / VRF / EVPN-VXLAN multi-tenancy, BlueField DPU trust-boundary enforcement, zero-trust posture on the control planes ([NIST SP 800-207](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf)), the [CISA *Deploying AI Systems Securely*](https://www.cisa.gov/resources-tools/resources/deploying-ai-systems-securely) crosswalk to fabric controls, [MITRE ATLAS](https://atlas.mitre.org/) technique → fabric-control mapping.
- *Joint ownership.* Incident containment on a tenant-isolation breach.

### Sideways at level 30 — your primary consumer and adjacent platforms

**↔ `training-pipeline-engineer` (peer, level 30).** The primary consumer of the fabric. They own `torch.distributed`, DDP / FSDP / tensor / pipeline / expert parallelism, checkpoint/restart, dataloader internals. You tune the fabric their job runs on; you do not author the training loop.

**↔ `ai-infra-ml-platform` (peer, level 30).** Self-service platform / model registry / artifact promotion. You expose fabric primitives (pKey, VF, rail label) to the platform; they turn those into user-facing self-service.

**↔ `ai-infra-mlops` (peer, level 30).** CI/CD for ML pipelines. You contribute the fabric-qualification gate into their CI; they own the release-train.

**↔ `model-evaluation-engineer` and `ai-eval-engineer` (peer, level 30).** Benchmark / statistical methodology depth. You run perftest / nccl-tests / MLPerf; they own the broader benchmark and eval methodology for models, not fabrics.

### Up to `ai-infra-architect` (level 40) and above

- `ai-infra-architect` (level 40) — cross-stack architecture at team-of-teams scope, multi-year capacity planning, multi-fabric strategy across a family of clusters.
- `ai-infra-team-lead` (level 40) — people management.
- `ai-infra-senior-architect` (level 45) — organisation-wide AI DC architecture, multi-region fabric strategy, vendor-roadmap-at-org-scope.
- `ai-infra-principal-engineer` / `ai-infra-principal-architect` (levels 50 / 60) — principal scope, custom-silicon partnerships, UEC / OCP / IETF standards leadership at the chair / editor level, multi-region multi-year AI-datacenter strategy.

You **feed** architecture reviews at level 40+. You can be the IC owner for the fabric slice of a single cluster generation; you are not the deliverable owner for a multi-region, multi-year AI DC roadmap (that is level 45+).

### Out of scope — hard No's

- Classical campus / wireless / SD-WAN networking — unrelated discipline.
- AI Engineering family (prompt engineering, agent design, product analytics).
- Legal / compliance / privacy (licensing, export controls, data residency, regulatory sign-off).

## Ownership rule, applied

The repository rule is: *assign primary coverage to the lowest-level role that genuinely requires the skill; higher-level tracks link to that owner unless additional depth, architectural context, or leadership scope is required.* Short form:

- If a skill is used by a level-20 or level-10 role, **link to their track, do not re-teach**.
- If a skill is an AI-fabric specialisation that level-20 does *not* teach, it is yours.
- If a skill is shared with a peer at level 35, write the joint-ownership boundary down explicitly in a design doc — "I own X; peer owns Y; we both touch Z" — so there is no silent duplication.
- If a skill requires multi-year, multi-region, or multi-cluster scope, it is level 40+ and you link out.

## A worked example — a NCCL hang on a 512-GPU training job

To see the contract in action, walk through the on-call for a NCCL hang during a Llama-class training run:

1. **Detection.** The job reports a NCCL timeout. The training job's owner is the `training-pipeline-engineer` (level 30); they page their on-call. The incident command is `ai-infra-sre`.
2. **First triage.** Is it a fabric issue or an application issue? The fabric-SLI dashboard (**your** catalogue, `mod-109`) shows a sudden PFC-pause spike on two switches 90 seconds before the hang. You own this signal.
3. **Deep dive.** You pull `ibdiagnet` / `mlxlink` / UFM telemetry, correlate with the GPU-side NCCL debug trace (NCCL ring layout, which rank stalled). You own both of those, `mod-105` and `mod-109`.
4. **Possible causes.** (a) DCQCN mistune → yours (`mod-107`); (b) Bad optic / link flap → yours (`mod-109`); (c) Wrong NCCL algo selection → yours (`mod-105`); (d) Checkpoint flush collided with training step on a shared storage/compute fabric → yours (`mod-108`); (e) Deadlock in the training-loop collective ordering → **NOT yours**, this is the `training-pipeline-engineer`'s territory.
5. **Mitigation.** If (a)–(d), you fix. If (e), you hand back with a clear repro and the trace that proves the fabric is clean.
6. **Post-mortem.** Jointly with `ai-infra-sre` (who owns the format) and `training-pipeline-engineer` (who owns the training-stack changes if (e)). You contribute the fabric sections.

That *is* the deferral contract. Every day on the job is a variation of it.

## Summary

- Level 35, AI Infrastructure family, fourth sibling. You own the fabric slice.
- Down to level-20 `ai-infra-engineer` for the DC networking base; do not re-teach.
- Four level-35 peers divide the rest of the AI infrastructure problem — inference engines, kernels, SLOs, security. Hold the boundaries explicitly in every design doc.
- Level-30 `training-pipeline-engineer` is your primary consumer. Multi-region, multi-year architecture is level 40+.
- Everything up the ladder consumes what you own; everything down the ladder is a prerequisite.
- Exercise 03 of this module asks you to write your own one-page deferral contract against a specific incident scenario. Do it; you will be asked to produce one in your first week on any new job.
