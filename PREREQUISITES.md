# Prerequisites for the AI Network Engineer track

The AI Network Engineer track (level 35, AI Infrastructure family) is a hands-on specialist curriculum. It assumes the fluency built by lower-level tracks and does not re-teach that material.

## Assumed lower-level tracks

Complete or be comfortable with:

- [`ai-infra-junior-engineer-learning`](../ai-infra-junior-engineer-learning/) (level 10) — Linux, Git, Python, HTTP, packaging, shell fluency, basic Linux networking.
- [`ai-infra-engineer-learning`](../ai-infra-engineer-learning/) (level 20) — Kubernetes, Terraform, cloud (AWS / GCP / Azure) networking primitives, Docker, classical DC networking:
  - **BGP** (iBGP / eBGP, BGP-unnumbered, route reflectors, ECMP), **OSPF** areas and LSA types, **BFD**;
  - **VXLAN** overlay, **EVPN** control plane ([RFC 7432](https://www.rfc-editor.org/rfc/rfc7432) / [RFC 8365](https://www.rfc-editor.org/rfc/rfc8365)), **VRFs**;
  - **LACP / LAG / MLAG** link aggregation;
  - **ACLs**, basic firewall reasoning;
  - **PTP** time sync basics.
- [`ai-infra-senior-engineer-learning`](../ai-infra-senior-engineer-learning/) (level 30) — senior-generalist AI infrastructure IC; fluency with GPU-node operation (CUDA driver / toolkit, nvidia-smi, DCGM, container GPU bring-up).
- [`ml-engineer-learning`](../ml-engineer-learning/) (level 20) — PyTorch / sklearn / training-loop vocabulary at the level needed to reason about what a distributed-training job is doing on the fabric. **Not** PyTorch-authoring depth — that belongs to [`training-pipeline-engineer`](../training-pipeline-engineer-learning/).

If you are stronger on the networking side than the AI / ML side, the ML-fluency prerequisite is the most common gap — plan to pick up enough PyTorch to read a DDP / FSDP job's communication pattern.

## Working knowledge of (used throughout; not re-taught)

- **Python** — fabric automation, telemetry pipelines, test harness authoring.
- **Linux kernel networking** — `ip`, `tc`, `ethtool`, netlink, qdisc, nftables, sysctl, mlnx_tuning.
- **Kubernetes** — CRDs, operators, CNI chaining with [Multus](https://github.com/k8snetworkplumbingwg/multus-cni), node labels / taints / topology labels, pod affinity.
- **Shell + YAML + Jinja** — Ansible network playbooks, config templating.
- **Prometheus + PromQL + Grafana** — metrics plumbing for fabric observability.

## Not taught here

These skills belong to peer or higher-level tracks. Link out rather than cover:

- Deep **CUDA kernel-authoring** and **Nsight-Compute to SASS profiling** — [`ai-infra-performance`](../ai-infra-performance-learning/) (peer, level 35).
- **Inference-engine internals** (vLLM, SGLang, TensorRT-LLM, Dynamo scheduling and continuous batching) — [`ai-infra-inference-engineer`](../ai-infra-inference-engineer-learning/) (peer, level 35).
- **SLO methodology, incident command, chaos engineering** — [`ai-infra-sre`](../ai-infra-sre-learning/) (peer, level 35). This track provides the fabric-SLI catalogue and runbooks; the peer owns the SLO contract.
- **Deep adversarial-ML and MLSecOps at the inference edge** — [`ai-infra-security`](../ai-infra-security-learning/) (peer, level 35). This track owns the fabric-security slice only.
- **Distributed-training-stack engineering** (DDP / FSDP / tensor / pipeline / expert parallelism, [`torch.distributed`](https://pytorch.org/docs/stable/distributed.html), checkpoint / restart, data-loader internals) — [`training-pipeline-engineer`](../training-pipeline-engineer-learning/) (peer, level 30).
- **Platform / model-registry / artifact-promotion** — [`ai-infra-ml-platform`](../ai-infra-ml-platform-learning/) (peer, level 30).
- **CI/CD automation and GitOps for ML pipelines** — [`ai-infra-mlops`](../ai-infra-mlops-learning/) (peer, level 30).
- **Benchmark / statistical / calibration methodology depth** — [`model-evaluation-engineer`](../model-evaluation-engineer-learning/) (peer, level 30).
- **Cross-stack architecture at team-of-teams / organisation / multi-year scope** — [`ai-infra-architect`](../ai-infra-architect-learning/) (level 40), [`ai-infra-senior-architect`](../ai-infra-senior-architect-learning/) (level 45), [`ai-infra-principal-architect`](../ai-infra-principal-architect-learning/) (level 60).
- **People management** — [`ai-infra-team-lead`](../ai-infra-team-lead-learning/) (level 40).
- **Classical campus / wireless / SD-WAN networking** — out of scope entirely.
- **Legal / compliance / privacy** — legal counsel. This track does not deliver legal opinion on data residency, export controls, or licensing.

## Recommended reading before starting

Not required, but accelerates module uptake:

- Al-Fares et al., [*A Scalable, Commodity Data Center Network Architecture*](https://dl.acm.org/doi/10.1145/1402946.1402967) (SIGCOMM 2008) — fat-tree foundations.
- Zhu et al., [*Congestion Control for Large-Scale RDMA Deployments*](https://dl.acm.org/doi/10.1145/2785956.2787484) (DCQCN, SIGCOMM 2015).
- Mittal et al., [*TIMELY*](https://dl.acm.org/doi/10.1145/2785956.2787510) (SIGCOMM 2015) and [*Revisiting Network Support for RDMA*](https://dl.acm.org/doi/10.1145/3230543.3230557) (IRN, SIGCOMM 2018).
- Meta Engineering, [*RDMA over Ethernet for Distributed AI Training at Meta Scale*](https://engineering.fb.com/2024/08/05/data-center-engineering/roce-network-distributed-ai-training-at-scale/) (2024).
- NVIDIA, [*DGX SuperPOD reference architecture*](https://docs.nvidia.com/dgx-superpod/) and [*Spectrum-X Cloud reference*](https://docs.nvidia.com/networking/display/spectrumxaicloud).
- [IBTA InfiniBand Architecture Specification](https://www.infinibandta.org/ibta-specification/) — the IB volumes, skim first then re-read in mod-103.
- [Ultra Ethernet Consortium Specification v1.0](https://ultraethernet.org/specifications/) (June 2025).
- [NVIDIA NCCL user guide](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/index.html).
