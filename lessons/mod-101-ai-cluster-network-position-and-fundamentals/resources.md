# Resources — mod-101-ai-cluster-network-position-and-fundamentals

Curated primary references for the chapters in this module. Where possible the link points to a vendor reference document, standards body, or research paper rather than secondary coverage. Follow-up module references (`mod-102` … `mod-113`) are intentional — this module is the orientation; depth lives downstream.

## Reference architectures (Chapters 1, 2)

- NVIDIA DGX SuperPOD reference architecture — [docs.nvidia.com/dgx-superpod](https://docs.nvidia.com/dgx-superpod/).
- NVIDIA Spectrum-X AI Cloud reference — [docs.nvidia.com/networking/display/spectrumxaicloud](https://docs.nvidia.com/networking/display/spectrumxaicloud) and product page [nvidia.com/en-us/networking/spectrum-x](https://www.nvidia.com/en-us/networking/spectrum-x/).
- NVIDIA NVLink / NVSwitch / NVLink Switch System — [nvidia.com/en-us/data-center/nvlink](https://www.nvidia.com/en-us/data-center/nvlink/).
- NVIDIA GB200 NVL72 — [nvidia.com/en-us/data-center/gb200-nvl72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/).
- NVIDIA Quantum InfiniBand and ConnectX HCAs — [nvidia.com/en-us/networking](https://www.nvidia.com/en-us/networking/).
- NVIDIA BlueField DPU — [nvidia.com/en-us/networking/products/data-processing-unit](https://www.nvidia.com/en-us/networking/products/data-processing-unit/).
- NVIDIA UFM — [docs.nvidia.com/networking/display/ufmenterpriseumdocv1180](https://docs.nvidia.com/networking/display/ufmenterpriseumdocv1180).
- NVIDIA SHARP — [docs.nvidia.com/networking/display/sharpv340](https://docs.nvidia.com/networking/display/sharpv340).
- NVIDIA GPUDirect RDMA — [docs.nvidia.com/cuda/gpudirect-rdma](https://docs.nvidia.com/cuda/gpudirect-rdma/).
- NVIDIA GPUDirect Storage — [docs.nvidia.com/gpudirect-storage](https://docs.nvidia.com/gpudirect-storage/).
- NVIDIA Magnum IO — [developer.nvidia.com/magnum-io](https://developer.nvidia.com/magnum-io).
- AWS Elastic Fabric Adapter user guide — [docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html).
- AWS SRD — Shalev et al., *A cloud-optimized transport protocol for elastic and scalable HPC* (ICPP 2020) — [ieeexplore.ieee.org/document/9150418](https://ieeexplore.ieee.org/document/9150418).
- Oracle Cloud AI Infrastructure overview — [oracle.com/cloud/ai-infrastructure](https://www.oracle.com/cloud/ai-infrastructure/).
- Meta Engineering — *RDMA over Ethernet for Distributed AI Training at Meta Scale* (2024) — [engineering.fb.com/2024/08/05/data-center-engineering/roce-network-distributed-ai-training-at-scale](https://engineering.fb.com/2024/08/05/data-center-engineering/roce-network-distributed-ai-training-at-scale/).
- Meta Research SuperCluster announcement — [ai.meta.com/blog/ai-rsc](https://ai.meta.com/blog/ai-rsc/).
- Microsoft Research — *Empowering Azure Storage with RDMA* (NSDI 2023) — [microsoft.com/en-us/research/publication/empowering-azure-storage-with-rdma](https://www.microsoft.com/en-us/research/publication/empowering-azure-storage-with-rdma/).

## Standards and consortia (Chapters 1, 4, 5)

- InfiniBand Trade Association (IBTA) specification — [infinibandta.org/ibta-specification](https://www.infinibandta.org/ibta-specification/).
- OpenFabrics Alliance / linux-rdma rdma-core — [github.com/linux-rdma/rdma-core](https://github.com/linux-rdma/rdma-core).
- Ultra Ethernet Consortium — [ultraethernet.org](https://ultraethernet.org/).
- UEC Specification v1.0 (June 2025) — [ultraethernet.org/specifications](https://ultraethernet.org/specifications/).
- IEEE 802.1Q / 802.1Qbb PFC / 802.1AE MACsec — [standards.ieee.org/standard/802_1Q-2022.html](https://standards.ieee.org/standard/802_1Q-2022.html).
- RFC 3168 — ECN — [rfc-editor.org/rfc/rfc3168](https://www.rfc-editor.org/rfc/rfc3168).
- RFC 7432 — EVPN — [rfc-editor.org/rfc/rfc7432](https://www.rfc-editor.org/rfc/rfc7432).
- RFC 8365 — EVPN-VXLAN — [rfc-editor.org/rfc/rfc8365](https://www.rfc-editor.org/rfc/rfc8365).
- RFC 8166 — NFS over RDMA — [rfc-editor.org/rfc/rfc8166](https://www.rfc-editor.org/rfc/rfc8166).
- OpenConfig / gNMI specification — [openconfig.net/docs/gnmi/gnmi-specification](https://www.openconfig.net/docs/gnmi/gnmi-specification/).
- Open Compute Project — Networking — [opencompute.org/projects/networking](https://www.opencompute.org/projects/networking).
- SONiC — [sonicfoundation.dev](https://sonicfoundation.dev/).

## Hyperscaler and vendor AI-fabric references (Chapter 5)

- Arista AI Networking — [arista.com/en/solutions/ai-networking](https://www.arista.com/en/solutions/ai-networking).
- Cisco AI Networking / Silicon One — [cisco.com/c/en/us/solutions/data-center/ai-networking.html](https://www.cisco.com/c/en/us/solutions/data-center/ai-networking.html).
- Juniper AI Networking — [juniper.net/us/en/solutions/ai-networking.html](https://www.juniper.net/us/en/solutions/ai-networking.html).
- HPE Cray Slingshot — [hpe.com/psnow/doc/a50002677enw](https://www.hpe.com/psnow/doc/a50002677enw).
- Google Jupiter — *Jupiter Rising* (SIGCOMM 2015) — [research.google/pubs/jupiter-rising-a-decade-of-clos-topologies-and-centralized-control-in-googles-datacenter-network](https://research.google/pubs/jupiter-rising-a-decade-of-clos-topologies-and-centralized-control-in-googles-datacenter-network/).
- Google Aquila — *Aquila: A unified, low-latency fabric for datacenter networks* (NSDI 2022) — [research.google/pubs/aquila-a-unified-low-latency-fabric-for-datacenter-networks](https://research.google/pubs/aquila-a-unified-low-latency-fabric-for-datacenter-networks/).

## Research papers that anchor Chapters 4 and 5 (preview; `mod-107` depth)

- Zhu et al., *Congestion Control for Large-Scale RDMA Deployments* (DCQCN, SIGCOMM 2015) — [dl.acm.org/doi/10.1145/2785956.2787484](https://dl.acm.org/doi/10.1145/2785956.2787484).
- Mittal et al., *TIMELY* (SIGCOMM 2015) — [dl.acm.org/doi/10.1145/2785956.2787510](https://dl.acm.org/doi/10.1145/2785956.2787510).
- Mittal et al., *Revisiting Network Support for RDMA* (IRN, SIGCOMM 2018) — [dl.acm.org/doi/10.1145/3230543.3230557](https://dl.acm.org/doi/10.1145/3230543.3230557).
- Li et al., *HPCC: High Precision Congestion Control* (SIGCOMM 2019) — [dl.acm.org/doi/10.1145/3341302.3342085](https://dl.acm.org/doi/10.1145/3341302.3342085).
- Kumar et al., *Swift* (SIGCOMM 2020) — [dl.acm.org/doi/10.1145/3387514.3406591](https://dl.acm.org/doi/10.1145/3387514.3406591).
- Olteanu et al., *EQDS* (NSDI 2022) — [usenix.org/conference/nsdi22/presentation/olteanu](https://www.usenix.org/conference/nsdi22/presentation/olteanu).
- Al-Fares et al., *A Scalable, Commodity Data Center Network Architecture* (SIGCOMM 2008) — [dl.acm.org/doi/10.1145/1402946.1402967](https://dl.acm.org/doi/10.1145/1402946.1402967).

## Security and governance anchors (Chapters 3, 5)

- IEEE 802.1AE — MACsec — [standards.ieee.org/standard/802_1AE-2018.html](https://standards.ieee.org/standard/802_1AE-2018.html).
- NIST SP 800-207 — Zero Trust Architecture — [nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf).
- CISA — *Deploying AI Systems Securely* — [cisa.gov/resources-tools/resources/deploying-ai-systems-securely](https://www.cisa.gov/resources-tools/resources/deploying-ai-systems-securely).
- MITRE ATLAS — [atlas.mitre.org](https://atlas.mitre.org/).

## Benchmarks and acceptance-test references (preview; `mod-112` depth)

- MLCommons MLPerf Training — [mlcommons.org/benchmarks/training](https://mlcommons.org/benchmarks/training/).
- MLPerf HPC — [mlcommons.org/benchmarks/training-hpc](https://mlcommons.org/benchmarks/training-hpc/).
- HPL / HPL-MxP — [icl.utk.edu/hpl](https://icl.utk.edu/hpl/).
- HPCG — [hpcg-benchmark.org](https://hpcg-benchmark.org/).
- NVIDIA perftest — [github.com/linux-rdma/perftest](https://github.com/linux-rdma/perftest).
- NVIDIA nccl-tests — [github.com/NVIDIA/nccl-tests](https://github.com/NVIDIA/nccl-tests).
- NVIDIA nvbandwidth — [github.com/NVIDIA/nvbandwidth](https://github.com/NVIDIA/nvbandwidth).

## Reading order recommendation

If you only have two hours:

1. Skim this module's `01-the-ai-cluster-fabric-stack.md` and `02-reference-architectures.md`.
2. Open the Meta 2024 RoCE engineering blog and the DGX SuperPOD reference architecture page.
3. Scan the UEC v1.0 specification abstract.
4. Attempt `exercises/exercise-01-ai-cluster-fabric-stack-diagram.md`.

If you have a full day: add Chapter 3 (deferral contract), then `exercise-03` and `exercise-04`. If you have the full 10 hours the module budgets, complete all four exercises and all five chapters.
