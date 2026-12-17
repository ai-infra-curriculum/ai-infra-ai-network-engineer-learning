# Resources — mod-111-scheduler-and-platform-integration

Primary references for the chapters and exercises in this module. Scheduler and launcher documentation first; cluster-native operator docs for the Kubernetes side; vendor documentation for the operational detail. Ordering follows the chapter flow.

## Slurm and PMIx (Chapters 1, 2, 6)

- SchedMD, *Slurm Documentation Portal* — [slurm.schedmd.com/documentation.html](https://slurm.schedmd.com/documentation.html).
- SchedMD, *Slurm Topology Guide* — [slurm.schedmd.com/topology.html](https://slurm.schedmd.com/topology.html). Canonical reference for `topology/tree` and `topology/block`.
- SchedMD, `topology.conf(5)` — [slurm.schedmd.com/topology.conf.html](https://slurm.schedmd.com/topology.conf.html). File format reference.
- SchedMD, `slurm.conf(5)` — [slurm.schedmd.com/slurm.conf.html](https://slurm.schedmd.com/slurm.conf.html). `TopologyPlugin`, `SelectType`, `MpiDefault`.
- SchedMD, *MPI and UPC Users Guide* — [slurm.schedmd.com/mpi_guide.html](https://slurm.schedmd.com/mpi_guide.html). `--mpi=pmix`, `--mpi=pmi2`.
- SchedMD, *SPANK — Slurm Plug-in Architecture for Node and job Kontrol* — [slurm.schedmd.com/spank.html](https://slurm.schedmd.com/spank.html).
- SchedMD, `scontrol(1)`, `sinfo(1)`, `squeue(1)`, `srun(1)`, `sbatch(1)` — full command reference under [slurm.schedmd.com/man_index.html](https://slurm.schedmd.com/man_index.html).
- OpenPMIx, *PMIx Standard v4.x* — [pmix.github.io/standard](https://pmix.github.io/standard/). The canonical PMIx specification.
- OpenPMIx reference implementation — [github.com/openpmix/openpmix](https://github.com/openpmix/openpmix).
- OpenPMIx wiki — [github.com/openpmix/openpmix/wiki](https://github.com/openpmix/openpmix/wiki). PMIx-under-Slurm deployment notes.

## InfiniBand fabric discovery (Chapter 1, Exercise 1)

- `linux-rdma/infiniband-diags` — `ibnetdiscover(8)`, `ibtracert(8)`, `ibroute(8)` — [github.com/linux-rdma/infiniband-diags](https://github.com/linux-rdma/infiniband-diags).
- NVIDIA UFM Enterprise User Manual — [docs.nvidia.com/networking/display/ufmenterpriseumlatest](https://docs.nvidia.com/networking/display/ufmenterpriseumlatest/). REST API, fabric export.
- NVIDIA UFM Telemetry documentation — [docs.nvidia.com/networking/display/ufmtelemetryum](https://docs.nvidia.com/networking/display/ufmtelemetryum) (redirects to [networking-docs.nvidia.com/ufmtelemetry](https://networking-docs.nvidia.com/ufmtelemetry)).
- OpenSM, `partitions.conf(5)` — [github.com/linux-rdma/opensm](https://github.com/linux-rdma/opensm). pKey membership definitions.

## Container runtime — pyxis and enroot (Chapter 2, Exercise 2)

- NVIDIA pyxis — [github.com/NVIDIA/pyxis](https://github.com/NVIDIA/pyxis). Slurm SPANK plugin for enroot.
- NVIDIA enroot — [github.com/NVIDIA/enroot](https://github.com/NVIDIA/enroot). Rootless container runtime.
- NVIDIA enroot documentation (in-repo `doc/` tree).
- NVIDIA Container Toolkit — [github.com/NVIDIA/nvidia-container-toolkit](https://github.com/NVIDIA/nvidia-container-toolkit). `nvidia-container-cli`, device injection hook.
- OCI Runtime Specification — [github.com/opencontainers/runtime-spec](https://github.com/opencontainers/runtime-spec).
- OCI Image Specification — [github.com/opencontainers/image-spec](https://github.com/opencontainers/image-spec).

## Kubernetes — core concepts the module leans on (Chapters 3, 4, 5)

- Kubernetes documentation — [kubernetes.io/docs](https://kubernetes.io/docs/).
- Kubernetes Scheduling Framework — [kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework](https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/).
- Kubernetes well-known labels / annotations / taints — [kubernetes.io/docs/reference/labels-annotations-taints](https://kubernetes.io/docs/reference/labels-annotations-taints/).
- Kubernetes Device Plugins — [kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/).
- Kubernetes Dynamic Resource Allocation (DRA) — [kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/). GA since Kubernetes v1.34 under the `resource.k8s.io/v1` API group ([kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates](https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/)).
- Kubernetes Pod Topology Spread Constraints — [kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).
- Kubernetes PriorityClass — [kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/).

## NVIDIA Network Operator stack (Chapters 3, 4, Exercise 3)

- NVIDIA Network Operator — [github.com/Mellanox/network-operator](https://github.com/Mellanox/network-operator) and versioned docs at [docs.nvidia.com/networking/display/kubernetes26100/index.html](https://docs.nvidia.com/networking/display/kubernetes26100/index.html) (v26.10.0 at time of writing; version index at [networking-docs.nvidia.com/software/cloud-orchestration/nvidiatab-network-operator](https://networking-docs.nvidia.com/software/cloud-orchestration/nvidiatab-network-operator)).
- NVIDIA GPU Operator — [docs.nvidia.com/datacenter/cloud-native/gpu-operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/). Companion operator; typically co-installed.
- SR-IOV Network Operator — [github.com/k8snetworkplumbingwg/sriov-network-operator](https://github.com/k8snetworkplumbingwg/sriov-network-operator). VF lifecycle controller.
- SR-IOV CNI plugin — [github.com/k8snetworkplumbingwg/sriov-cni](https://github.com/k8snetworkplumbingwg/sriov-cni).
- SR-IOV Network Device Plugin — [github.com/k8snetworkplumbingwg/sriov-network-device-plugin](https://github.com/k8snetworkplumbingwg/sriov-network-device-plugin).
- Multus CNI — [github.com/k8snetworkplumbingwg/multus-cni](https://github.com/k8snetworkplumbingwg/multus-cni).
- Whereabouts IPAM — [github.com/k8snetworkplumbingwg/whereabouts](https://github.com/k8snetworkplumbingwg/whereabouts).
- RDMA Shared Device Plugin — [github.com/Mellanox/k8s-rdma-shared-dev-plugin](https://github.com/Mellanox/k8s-rdma-shared-dev-plugin).
- Node Feature Discovery — [github.com/kubernetes-sigs/node-feature-discovery](https://github.com/kubernetes-sigs/node-feature-discovery).
- Kubernetes Network Plumbing Working Group — [github.com/k8snetworkplumbingwg/community](https://github.com/k8snetworkplumbingwg/community). Specs and proposals for multi-network, CNI standards.
- NVIDIA DOCA / MLNX_OFED documentation — [docs.nvidia.com/doca](https://docs.nvidia.com/doca/) and [docs.nvidia.com/networking/display/mlnxofedv](https://docs.nvidia.com/networking/display/mlnxofedv/). SR-IOV VF configuration, `rdma(8)`, `show_gids`.

## Gang-scheduling / admission layer (Chapter 5, Exercise 4)

- Kueue — [kueue.sigs.k8s.io](https://kueue.sigs.k8s.io/) and [github.com/kubernetes-sigs/kueue](https://github.com/kubernetes-sigs/kueue). Docs cover `ClusterQueue`, `ResourceFlavor`, `Workload`, integrations with Kubeflow operators.
- Volcano — [volcano.sh](https://volcano.sh/) and [github.com/volcano-sh/volcano](https://github.com/volcano-sh/volcano). PodGroup, DRF, topology-aware plugins.
- Kubeflow MPI Operator — [github.com/kubeflow/mpi-operator](https://github.com/kubeflow/mpi-operator). `MPIJob` CRD, v2beta1 API.
- Kubeflow Training Operator — [github.com/kubeflow/training-operator](https://github.com/kubeflow/training-operator). `PyTorchJob`, `TFJob`.
- `scheduler-plugins` project — [github.com/kubernetes-sigs/scheduler-plugins](https://github.com/kubernetes-sigs/scheduler-plugins). Coscheduling plugin for PodGroup under the default scheduler.
- JobSet API — [github.com/kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset). Multi-job gang grouping; increasingly the parent of MPIJob in composed workflows.

## MPI launchers and transport libraries (Chapter 6, Exercise 5)

- Open MPI — [docs.open-mpi.org](https://docs.open-mpi.org/). User guide, FAQ, `ompi_info` reference.
- Open MPI Modular Component Architecture (MCA) reference — [docs.open-mpi.org/en/main/mca.html](https://docs.open-mpi.org/en/main/mca.html) (per-release copies also live under `/en/v5.0.x/mca.html`).
- PRRTE — [github.com/openpmix/prrte](https://github.com/openpmix/prrte). The PMIx-native launcher in Open MPI 5.x.
- MPICH — [mpich.org](https://www.mpich.org/) and [github.com/pmodels/mpich](https://github.com/pmodels/mpich). Hydra launcher under `src/pm/hydra`.
- UCX documentation — [openucx.readthedocs.io](https://openucx.readthedocs.io/). Environment variables, transport selection.
- UCX GitHub — [github.com/openucx/ucx](https://github.com/openucx/ucx).
- NVIDIA NCCL documentation — [docs.nvidia.com/deeplearning/nccl](https://docs.nvidia.com/deeplearning/nccl/). Env variables, topology file, tuner API.
- NVIDIA NCCL GitHub — [github.com/NVIDIA/nccl](https://github.com/NVIDIA/nccl).
- NVIDIA HPC-X documentation — [docs.nvidia.com/networking/hpcx](https://docs.nvidia.com/networking/hpcx/). Bundled MPI + UCX + HCOLL stack.
- GPUDirect RDMA — [docs.nvidia.com/cuda/gpudirect-rdma](https://docs.nvidia.com/cuda/gpudirect-rdma/).
- IBM Platform LSF, PBS Pro, Altair Grid Engine — less-common schedulers; refer to vendor docs if you encounter them.

## Kubeflow / platform-side context (Chapter 7)

- Kubeflow Pipelines — [kubeflow.org/docs/components/pipelines](https://www.kubeflow.org/docs/components/pipelines/). The platform peer's typical parent workflow layer.
- Ray on Kubernetes — [docs.ray.io/en/latest/cluster/kubernetes](https://docs.ray.io/en/latest/cluster/kubernetes/). Alternative distributed-training stack; Kueue + MPI Operator pattern generalises to RayJob.
- KServe — [kserve.github.io/website](https://kserve.github.io/website/). Inference-side counterpart to training-side MPI Operator.
- Google SRE Workbook — [sre.google/workbook](https://sre.google/workbook/). Role-boundary framing.
- Team Topologies, Skelton & Pais — book reference; informs the platform-vs-fabric-engineer separation.

## Topology discovery on Ethernet fabrics (Chapters 1, 3)

- NVIDIA Cumulus NetQ CLI / API — [docs.nvidia.com/networking-ethernet-software/cumulus-netq](https://docs.nvidia.com/networking-ethernet-software/cumulus-netq/). LLDP-based topology discovery.
- `lldpd` — [github.com/lldpd/lldpd](https://github.com/lldpd/lldpd). Host-side LLDP agent for topology-label hooks.
- IEEE 802.1AB — Link Layer Discovery Protocol (LLDP). [standards.ieee.org/standard/802_1AB-2016](https://standards.ieee.org/standard/802_1AB-2016.html).

## Switch / NIC vendor references

- NVIDIA Spectrum-X — [nvidia.com/en-us/networking/spectrum-x](https://www.nvidia.com/en-us/networking/spectrum-x/).
- NVIDIA BlueField-3 — [nvidia.com/en-us/networking/products/data-processing-unit](https://www.nvidia.com/en-us/networking/products/data-processing-unit/).
- ConnectX-7 / ConnectX-6 Dx product briefs — [nvidia.com/en-us/networking/ethernet-adapters](https://www.nvidia.com/en-us/networking/ethernet-adapters/).
- Arista EOS — [arista.com/en/support/product-documentation](https://www.arista.com/en/support/product-documentation).
- Cisco IOS XR / NX-OS — [cisco.com](https://www.cisco.com/) product docs.
- Juniper Junos — [juniper.net/documentation](https://www.juniper.net/documentation/).

## Related modules (where this module's inputs and outputs live)

- `mod-101-ai-cluster-network-position-and-fundamentals` — the five-fabric model the scheduler reasons over.
- `mod-103-infiniband-fabric-engineering` — IB SM / SMPs / pKey mechanics the SR-IOV VF depends on.
- `mod-104-rocev2-and-lossless-ethernet-fabric` — RoCE / DCB mechanics the SR-IOV VF depends on.
- `mod-105-collective-communication-engineering` — NCCL / UCX whose env variables this module sets.
- `mod-106-topology-and-rail-engineering` — the rail / leaf / spine naming the topology plugin encodes.
- `mod-107-congestion-control-and-routing` — the per-TC policy per-tenant SR-IOV inherits.
- `mod-109-fabric-observability-and-telemetry` — the SLI catalogue Chapter 7's contract re-exports.
- `mod-110-fabric-security-and-multi-tenant-isolation` — the pKey / VRF per-tenant partition design Chapter 4 maps into SR-IOV pools.
- `mod-112-qualification-benchmarks-and-incident-response` — burn-in that runs under the scheduler stack this module built.
- `mod-113-cross-functional-program-and-vendor-engagement` — vendor engagement on Network Operator, DRA, Kueue roadmaps.

## Conferences and venues

- **SC (Supercomputing)** — HPC + scheduler community; Slurm, PMIx, MPI roadmap talks.
- **ISC High Performance** — European HPC venue; similar scope.
- **KubeCon + CloudNativeCon** — Kueue, Volcano, Multus, SR-IOV CNI, DRA sessions.
- **NVIDIA GTC** — Network Operator, GPU Operator, NCCL, DOCA sessions.
- **MLSys** — ML systems; distributed training launcher and scheduler trade-offs.
- **OCP Global Summit** — hyperscaler platform-architecture disclosures; DRA adoption notes.
- **PaSS — PMIx Annual Summit** — PMIx standard evolution.

## Reading-order recommendation

If you only have three hours:

1. Chapter 1 (Slurm topology) — 30 min.
2. Chapter 3 (Kubernetes Network Operator) — 40 min.
3. Chapter 5 (gang scheduling) — 30 min.
4. Chapter 6 (env plumbing) — 30 min.
5. Skim Chapter 7 (contract) — 20 min.

If you have the full 12 hours, the sequence in `README.md` applies.

## When to depart from the reading order

- **If a new tenant pool is onboarding:** Chapter 4 + Exercise 3 first. SR-IOV + pKey plumbing is the critical path.
- **If a researcher is complaining the collective is slow:** Chapter 6 + Exercise 5. The env checklist is what you grep against.
- **If the cluster is being upgraded (OFED / Kueue / NCCL):** Chapter 7's contract first. Change coupling is what breaks when upgrades go out of band.
- **If a Kubernetes-only team is adopting MPI workloads:** Chapters 3 → 5 → 6 → 4, skipping Slurm-specific parts of Chapter 1.
- **If a Slurm-only team is adopting Kubernetes for research:** Chapters 1 → 2 → 3 → 6, deferring gang scheduling (Chapter 5) until after the first MPI jobs run cleanly.
- **If this is onboarding a new engineer:** Chapters 1 → 3 → 6 in order, then Exercise 5 under supervision. The env drill is the fastest way to internalise the stack.
