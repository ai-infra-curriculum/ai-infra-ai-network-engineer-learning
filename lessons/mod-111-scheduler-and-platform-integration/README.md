# mod-111-scheduler-and-platform-integration: Scheduler and Platform Integration (Slurm, Kubernetes, MPI Launchers)

**Estimated effort:** 12 hours.
**Role:** AI Network Engineer (level 35, AI Infrastructure family).
**Prerequisite modules:**

- [`mod-101-ai-cluster-network-position-and-fundamentals`](../mod-101-ai-cluster-network-position-and-fundamentals/) — the five-fabric mental model this module plugs schedulers into.
- [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) — SM, SMPs, pKeys — the substrate Chapter 4's pKey-aware SR-IOV rests on.
- [`mod-104-rocev2-and-lossless-ethernet-fabric`](../mod-104-rocev2-and-lossless-ethernet-fabric/) — DCB, PFC, ECN — the substrate Chapter 4's VLAN / VRF SR-IOV mapping rests on.
- [`mod-105-collective-communication-engineering`](../mod-105-collective-communication-engineering/) — NCCL, UCX; the libraries the Chapter 6 env variables are tuning.
- [`mod-106-topology-and-rail-engineering`](../mod-106-topology-and-rail-engineering/) — the rail / leaf / spine map the scheduler encodes.
- [`mod-107-congestion-control-and-routing`](../mod-107-congestion-control-and-routing/) — the TC / SL policy per-tenant SR-IOV inherits.
- [`mod-109-fabric-observability-and-telemetry`](../mod-109-fabric-observability-and-telemetry/) — the SLI catalogue Chapter 7's handoff contract re-exports.
- [`mod-110-fabric-security-and-multi-tenant-isolation`](../mod-110-fabric-security-and-multi-tenant-isolation/) — the pKey / VRF / per-tenant QoS partition design Chapter 4 reflects into SR-IOV pools.

## What this module does

A training job needs 512 GPUs with low-tail AllReduce performance. Someone — researcher, platform team, their job controller — eventually hands your scheduler that request. If the scheduler does not know the fabric, you get GPUs that happen to be free but sit in different racks on different spines, and the collective p99 is miserable. This module teaches two schedulers — Slurm and Kubernetes — to understand the fabric, teaches MPI launchers to find the fabric NICs under them, and defines the handoff to the `ai-infra-ml-platform` peer who owns the user-facing API.

By the end you will:

- **Engineer topology-aware Slurm** — generate `topology.conf` from `ibnetdiscover` / NetQ discovery; drive `--switches` job-step constraints; launch containers via pyxis / enroot; bootstrap MPI via PMIx / PMI-2; validate placements with `ibtracert` and the post-allocation hook.
- **Engineer topology-aware Kubernetes** — deploy the NVIDIA Network Operator with its OFED driver, SR-IOV CNI, SR-IOV Network Device Plugin, Multus, and Whereabouts; author `NicClusterPolicy`, `SriovNetworkNodePolicy`, `NetworkAttachmentDefinition`; label nodes with the rail / leaf topology hierarchy; prepare for the DRA / DeviceClass direction of travel.
- **Expose InfiniBand partitions and RoCE VFs to workloads** — pKey-aware SR-IOV against OpenSM's `partitions.conf`; shared RDMA vs. dedicated VF; GID index selection; reason about live-migration and workload-placement implications.
- **Gang-schedule on Kubernetes** — Kueue admission + `ResourceFlavor` + `ClusterQueue`; Kubeflow MPI Operator for `MPIJob`; Volcano or scheduler-plugins coscheduling for all-or-nothing placement; topology affinity threaded through.
- **Integrate MPI launchers end-to-end** — `srun --mpi=pmix` under Slurm; `mpirun` under the Kubeflow MPI Operator; Open MPI PMIx / UCX; MPICH Hydra; the canonical `NCCL_SOCKET_IFNAME` / `NCCL_IB_HCA` / `UCX_NET_DEVICES` / `NCCL_TOPO_FILE` / `OMPI_MCA_*` catalogue.
- **Cite the boundary to `ai-infra-ml-platform`** (peer, level 30) — that peer owns the research-user-facing API; this module owns the fabric-aware-scheduling contract that plugs in. The handoff is a one-page document.

This module does not design the user-facing `TrainingJob` CR, does not run the research-user dashboard, does not own job chargeback, and does not pick the framework versions researchers pin. Those belong to the `ai-infra-ml-platform` peer. The handoff is the contract document in Chapter 7.

## Lecture chapters

1. [`01-topology-aware-slurm.md`](01-topology-aware-slurm.md) — `topology/tree` plugin, `topology.conf` authoring from `ibnetdiscover` / UFM / NetQ, `--switches` constraints, PMIx / PMI-2 bootstrap, placement validation with `ibtracert`.
2. [`02-pyxis-enroot-and-container-launch.md`](02-pyxis-enroot-and-container-launch.md) — Enroot runtime, pyxis SPANK plugin, `--container-image` / `--container-mounts`, PMIx across the container boundary, image-distribution strategies at 4k-GPU scale.
3. [`03-topology-aware-kubernetes-and-network-operator.md`](03-topology-aware-kubernetes-and-network-operator.md) — NVIDIA Network Operator (`NicClusterPolicy`), SR-IOV CNI + Network Operator sub-controller, Multus + SR-IOV Network Device Plugin, Whereabouts IPAM, `topology.kubernetes.io/*` and cluster-specific rail / leaf labels, DRA / DeviceClass direction.
4. [`04-pkey-aware-sriov-and-rdma-shared-device-plugin.md`](04-pkey-aware-sriov-and-rdma-shared-device-plugin.md) — VF GUID pinning + `partitions.conf` on IB; VLAN + leaf-side VRF mapping on RoCE; RDMA Shared Device Plugin vs. dedicated VF; RoCEv2 GID-index selection; live-migration and placement implications.
5. [`05-gang-scheduling-kueue-volcano-mpi-operator.md`](05-gang-scheduling-kueue-volcano-mpi-operator.md) — Kueue admission with `ResourceFlavor` / `ClusterQueue` / `LocalQueue`; Volcano `PodGroup` with topology-aware placement; Kubeflow `MPIJob`; priority classes and gang preemption; the production composition.
6. [`06-mpi-launchers-and-env-plumbing.md`](06-mpi-launchers-and-env-plumbing.md) — Launcher chain (`srun --mpi=pmix`, `mpirun`, MPICH Hydra); the PMIx / UCX / NCCL stack diagram; the ~15-variable catalogue (`NCCL_SOCKET_IFNAME`, `NCCL_IB_HCA`, `UCX_NET_DEVICES`, `UCX_TLS`, `NCCL_TOPO_FILE`, `OMPI_MCA_pml`, `OMPI_MCA_btl`, etc.); the two-rank hello-world and debug ladder.
7. [`07-boundary-with-ai-infra-ml-platform.md`](07-boundary-with-ai-infra-ml-platform.md) — The fabric-aware-scheduling contract: what this module hands to the platform peer, what the peer hands back, the one-page document that keeps the two roles out of each other's incident reviews.

## Exercises

1. [`exercise-01-slurm-topology-conf-authoring.md`](exercises/exercise-01-slurm-topology-conf-authoring.md) — Generate `topology.conf` from a discovery snapshot; validate with `ibtracert`; demo `--switches`. **2 hours.**
2. [`exercise-02-pyxis-enroot-container-launch-drill.md`](exercises/exercise-02-pyxis-enroot-container-launch-drill.md) — Containerised NCCL hello-world under Slurm via pyxis + enroot; image-distribution plan. **2 hours.**
3. [`exercise-03-nvidia-network-operator-and-sriov-cni-build.md`](exercises/exercise-03-nvidia-network-operator-and-sriov-cni-build.md) — Deploy the Network Operator; VF + pKey / VLAN + NAD; `ib_write_bw` + NCCL hello-world between two pods. **3 hours.**
4. [`exercise-04-kueue-volcano-mpi-operator-gang-scheduling.md`](exercises/exercise-04-kueue-volcano-mpi-operator-gang-scheduling.md) — Multi-tenant gang scheduling drill with admission, preemption, and topology-affinity verification. **3 hours.**
5. [`exercise-05-mpi-launcher-and-env-plumbing-drill.md`](exercises/exercise-05-mpi-launcher-and-env-plumbing-drill.md) — The canonical env checklist; one-command smoke test; deliberate-break fingerprint table. **2 hours.**

Solutions for the exercises live in the paired [`ai-infra-ai-network-engineer-solutions`](https://github.com/AI-Infra-Curriculum/ai-infra-ai-network-engineer-solutions) repository and are authored separately.

## Labs and quizzes

- [`labs/`](labs/) — long-form hands-on labs (scaffolded; authored on a subsequent autonomous cycle).
- [`quizzes/`](quizzes/) — knowledge checks (scaffolded; authored under the autonomous fill-in loop).

## Resources

- [`resources.md`](resources.md) — primary references: Slurm docs, OpenPMIx, Open MPI, MPICH / Hydra, UCX, NCCL, NVIDIA Network Operator, Kubeflow MPI Operator, Kueue, Volcano, Multus, SR-IOV CNI, Whereabouts, Kubernetes DRA.

## How to work through it

Suggested path (12 hours):

1. **Hour 1.** Read Chapter 1 (Slurm topology). Start Exercise 1 (topology.conf authoring).
2. **Hours 1–3.** Finish Exercise 1. The generator + validator is the durable artefact.
3. **Hours 3–5.** Read Chapter 2 (pyxis / enroot). Do Exercise 2 (container launch drill).
4. **Hours 5–8.** Read Chapters 3 and 4 (Kubernetes Network Operator, pKey-aware SR-IOV). Do Exercise 3 (Network Operator build). This is the heaviest hands-on in the module.
5. **Hours 8–11.** Read Chapter 5 (gang scheduling). Do Exercise 4 (Kueue / Volcano / MPI Operator drill).
6. **Hours 11–12.** Read Chapter 6 (env plumbing). Do Exercise 5 (env drill). Read Chapter 7 (platform-peer boundary).

If you finish early, start reading [`mod-112-qualification-benchmarks-and-incident-response`](../mod-112-qualification-benchmarks-and-incident-response/) — burn-in benchmarks are what validates the end-to-end chain this module built.

## What comes next

- [`mod-112-qualification-benchmarks-and-incident-response`](../mod-112-qualification-benchmarks-and-incident-response/) — burn-in benchmarks that run under the schedulers this module configured; incident playbooks that invoke Chapter 6's env debug ladder.
- [`mod-113-cross-functional-program-and-vendor-engagement`](../mod-113-cross-functional-program-and-vendor-engagement/) — vendor engagement on Network Operator features, DRA / DeviceClass maturity, Kueue upstream roadmap.

## The peer boundary at a glance

```
┌──────────────────────────────────────────────────────────┐
│  ai-infra-ml-platform (peer, level 30)                   │
│  ─ TrainingJob / Experiment CRs                           │
│  ─ User-facing image builds and tutorials                 │
│  ─ Job accounting + chargeback                            │
│  ─ Checkpoint / dataset IO                                │
│  ─ User dashboard (re-exports fabric SLIs)                │
│                                                          │
│      ┌────────────────────────────────────────────┐      │
│      │  ai-network-engineer (this module)         │      │
│      │  ─ Slurm topology.conf + --switches        │      │
│      │  ─ pyxis / enroot container launch         │      │
│      │  ─ NVIDIA Network Operator, SR-IOV pools   │      │
│      │  ─ Kueue / Volcano gang scheduling         │      │
│      │  ─ NCCL / UCX / PMIx / OMPI env baseline   │      │
│      └────────────────────────────────────────────┘      │
└──────────────────────────────────────────────────────────┘
```

The fabric-aware-scheduling contract in Chapter 7 is the operational seam.
