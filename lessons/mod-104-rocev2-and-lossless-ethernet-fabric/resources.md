# Resources — mod-104-rocev2-and-lossless-ethernet-fabric

Primary references for the chapters and exercises in this module. Standards and primary vendor documentation first; peer-reviewed research where it anchors a pattern in production; secondary coverage only where the primary source is not public.

## IBTA RoCEv2 (Chapter 1)

- InfiniBand Trade Association — [infinibandta.org](https://www.infinibandta.org/). Publisher of the IB Architecture Specification and the RoCEv2 Annex.
- IBTA specifications download — [infinibandta.org/ibta-specifications-download](https://www.infinibandta.org/ibta-specifications-download/). Volume 1 includes Annex A16 (RoCEv1) and **Annex A17 (RoCEv2)**. Free download after sign-up.
- IBTA — RoCEv2 specification — the standalone PDF under the specifications page covers UDP encapsulation, the DSCP-to-PFC mapping references, CNP, and ICRC coverage.
- IANA — UDP port registry — [iana.org/assignments/service-names-port-numbers](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xml). Port **4791** (RoCEv2), port **4789** (VXLAN).

## IETF RFCs cited in this module

- RFC 3168 — The Addition of Explicit Congestion Notification (ECN) to IP — [datatracker.ietf.org/doc/html/rfc3168](https://datatracker.ietf.org/doc/html/rfc3168).
- RFC 6040 — Tunnelling of Explicit Congestion Notification — [datatracker.ietf.org/doc/html/rfc6040](https://datatracker.ietf.org/doc/html/rfc6040).
- RFC 7348 — VXLAN: A Framework for Overlaying Virtualized Layer 2 Networks — [datatracker.ietf.org/doc/html/rfc7348](https://datatracker.ietf.org/doc/html/rfc7348).
- RFC 7432 — BGP MPLS-Based Ethernet VPN (EVPN) — [datatracker.ietf.org/doc/html/rfc7432](https://datatracker.ietf.org/doc/html/rfc7432).
- RFC 7604 — Comparison of Different NAT Traversal Techniques for Media Controlled by SIP — notes UDP port 4791 registration context.
- RFC 8365 — EVPN for VXLAN — [datatracker.ietf.org/doc/html/rfc8365](https://datatracker.ietf.org/doc/html/rfc8365).
- RFC 9135 — EVPN Integrated Routing and Bridging — [datatracker.ietf.org/doc/html/rfc9135](https://datatracker.ietf.org/doc/html/rfc9135).
- RFC 5549 (updated by RFC 8950) — Advertising IPv4 Network Layer Reachability Information with IPv6 Next Hop — [datatracker.ietf.org/doc/html/rfc8950](https://datatracker.ietf.org/doc/html/rfc8950). BGP-unnumbered foundations.
- RFC 6935 — IPv6 and UDP Checksums for Tunneled Packets — [datatracker.ietf.org/doc/html/rfc6935](https://datatracker.ietf.org/doc/html/rfc6935).

## IEEE 802.1 standards (Chapter 2)

- IEEE 802.1Qbb — Priority-based Flow Control — [standards.ieee.org/standard/802_1Qbb-2011.html](https://standards.ieee.org/standard/802_1Qbb-2011.html). PFC specification.
- IEEE 802.1Qaz — Enhanced Transmission Selection (ETS) and DCBX — [standards.ieee.org/standard/802_1Qaz-2011.html](https://standards.ieee.org/standard/802_1Qaz-2011.html).
- IEEE 802.1Qau — Quantized Congestion Notification (QCN) — foundational for DCQCN.
- IEEE 802.3 Ethernet — [ieee802.org/3](https://www.ieee802.org/3/).

## Research papers (Chapters 2 and 5)

- Zhu et al., *"Congestion Control for Large-Scale RDMA Deployments,"* SIGCOMM 2015 — [dl.acm.org/doi/10.1145/2785956.2787484](https://dl.acm.org/doi/10.1145/2785956.2787484). DCQCN origin.
- Guo et al., *"RDMA over Commodity Ethernet at Scale,"* SIGCOMM 2016 — [dl.acm.org/doi/10.1145/2934872.2934908](https://dl.acm.org/doi/10.1145/2934872.2934908). The Microsoft Azure RDMA foundational paper.
- Hu et al., *"Deadlocks in Datacenter Networks: Why Do They Form and How to Avoid Them,"* HotNets 2016 — [dl.acm.org/doi/10.1145/3005745.3005760](https://dl.acm.org/doi/10.1145/3005745.3005760).
- Li et al., *"HPCC: High Precision Congestion Control,"* SIGCOMM 2019 — [dl.acm.org/doi/10.1145/3341302.3342085](https://dl.acm.org/doi/10.1145/3341302.3342085). Microsoft/Alibaba in-band-telemetry CC.
- Gangidi et al., *"RDMA over Ethernet for Distributed Training at Meta Scale,"* SIGCOMM 2024 — [dl.acm.org/doi/10.1145/3651890.3672233](https://dl.acm.org/doi/10.1145/3651890.3672233).
- Alibaba HPN paper: *"Alibaba HPN: A Data Center Network for Large Language Model Training,"* SOSP 2024 — [dl.acm.org/doi/10.1145/3694715.3695969](https://dl.acm.org/doi/10.1145/3694715.3695969). Rail-optimised topology companion reference.

## NVIDIA / Mellanox platform documentation (Chapters 1–4)

- NVIDIA DOCA SDK — [developer.nvidia.com/networking/doca](https://developer.nvidia.com/networking/doca). Modern NVIDIA networking SDK.
- NVIDIA RoCE deployment guide — see DOCA host docs under "RoCE Design Considerations" at [docs.nvidia.com/networking](https://docs.nvidia.com/networking/).
- NVIDIA ConnectX adapter firmware / driver documentation (ConnectX-6, -7, -8) under the DOCA Networking documentation set.
- NVIDIA Spectrum-X platform — [nvidia.com/en-us/networking/spectrumx](https://www.nvidia.com/en-us/networking/spectrumx/). Product page.
- NVIDIA Spectrum-X whitepaper — download from the Spectrum-X product page; reports the AI collective benchmarks.
- NVIDIA Spectrum-4 switch systems — [nvidia.com/en-us/networking/ethernet-switching](https://www.nvidia.com/en-us/networking/ethernet-switching/). SN5600/SN5400-class 51.2 Tb/s switches.
- NVIDIA BlueField DPUs — [nvidia.com/en-us/networking/products/data-processing-unit](https://www.nvidia.com/en-us/networking/products/data-processing-unit/).
- NVIDIA NetQ documentation — [docs.nvidia.com/networking-ethernet-software/cumulus-netq](https://docs.nvidia.com/networking-ethernet-software/cumulus-netq/).

## NOS documentation (Chapter 3)

- **SONiC** — [sonicfoundation.dev](https://sonicfoundation.dev/). The SONiC Foundation documentation hub.
  - SONiC source — [github.com/sonic-net/sonic-buildimage](https://github.com/sonic-net/sonic-buildimage). The main repo.
  - SONiC QoS and buffer documentation — [github.com/sonic-net/SONiC/tree/master/doc/qos](https://github.com/sonic-net/SONiC/tree/master/doc/qos).
  - SONiC — Switch Abstraction Interface (SAI) — [github.com/opencomputeproject/SAI](https://github.com/opencomputeproject/SAI).
- **NVIDIA Cumulus Linux** — [docs.nvidia.com/networking-ethernet-software/cumulus-linux](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/).
  - NVUE configuration reference — under the Cumulus Linux documentation.
- **Arista EOS** — [arista.com/en/support/product-documentation](https://www.arista.com/en/support/product-documentation).
  - Arista AI Networking — [arista.com/en/solutions/ai-networking](https://www.arista.com/en/solutions/ai-networking).
- **Cisco NX-OS** — [cisco.com/c/en/us/support/switches/nexus-9000-series-switches](https://www.cisco.com/c/en/us/support/switches/nexus-9000-series-switches/series.html).
  - Cisco AI/ML data center networking design guides — [cisco.com/c/en/us/solutions/data-center/ai-ml.html](https://www.cisco.com/c/en/us/solutions/data-center/ai-ml.html).
- **Juniper Junos** — [juniper.net/documentation](https://www.juniper.net/documentation/).
  - Juniper AI data center design guides — on the Juniper documentation hub under QFX AI-ML references.

## Switch silicon (Chapter 3 and 4)

- Broadcom Tomahawk switch family — [broadcom.com/products/ethernet-connectivity/switching/strataxgs](https://www.broadcom.com/products/ethernet-connectivity/switching/strataxgs). Tomahawk-5 / Tomahawk-5-AI.
- Broadcom Jericho switch family — [broadcom.com/products/ethernet-connectivity/switching/stratadnx](https://www.broadcom.com/products/ethernet-connectivity/switching/stratadnx). Jericho-3 / Jericho-3-AI.
- Marvell Teralynx switch family — [marvell.com/products/ethernet-switches/teralynx-ethernet-switches.html](https://www.marvell.com/products/ethernet-switches/teralynx-ethernet-switches.html).
- NVIDIA Spectrum switch ASIC — product page linked above.

## Linux-side RDMA / RoCE tooling (Chapters 1–3)

- Linux-RDMA rdma-core — [github.com/linux-rdma/rdma-core](https://github.com/linux-rdma/rdma-core). `ibv_devinfo`, `rdma`, `perfquery`, etc.
- Linux-RDMA perftest — [github.com/linux-rdma/perftest](https://github.com/linux-rdma/perftest). `ib_write_bw`, `ib_write_lat` run in RoCE mode with `-R`.
- `mlnx_qos` — NVIDIA driver-side QoS configuration CLI — ships with the MLNX_OFED / DOCA host stack; `mlnx_qos --help`.
- `ethtool` — the Linux kernel's primary interface counter tool; priority counters under `-S`.
- `tc` + mqprio — Linux traffic control and multi-queue priority. `tc-mqprio(8)` man page.
- Linux kernel documentation — [docs.kernel.org/infiniband](https://docs.kernel.org/infiniband/) and [docs.kernel.org/networking/dcb](https://docs.kernel.org/networking/dcb/).

## Hyperscaler public talks and whitepapers (Chapter 5)

- Microsoft Azure HPC + RDMA — [learn.microsoft.com/en-us/azure/virtual-machines/sizes-hpc](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes-hpc). HPC VM SKU documentation referencing RoCE / InfiniBand characteristics.
- Microsoft Azure OCP Global Summit talks — [opencompute.org](https://www.opencompute.org/) — search the OCP talks for Azure-specific networking content.
- Meta Engineering blog — [engineering.fb.com](https://engineering.fb.com/). AI-infra and networking posts.
- Meta AI Research Super Cluster (RSC) — architecture disclosures on the Meta engineering blog.
- Google Cloud infrastructure docs — [cloud.google.com/compute/docs](https://cloud.google.com/compute/docs) — the Google RDMA posture and Swift CC references.
- Alibaba HPN — academic paper linked above; Alibaba Cloud infrastructure disclosures.

## EVPN-VXLAN references (Chapter 6)

- RFC 7432 / RFC 8365 / RFC 9135 — linked above.
- FRR documentation — [docs.frrouting.org](https://docs.frrouting.org/). The FRR routing suite used by SONiC and Cumulus for EVPN.
- Cumulus EVPN with VXLAN documentation — in the Cumulus Linux docs.
- Arista EVPN overlay design guide — [arista.com](https://www.arista.com/) EOS CloudVision / EVPN resources.

## Ultra Ethernet Consortium (Chapter 7)

- Ultra Ethernet Consortium — [ultraethernet.org](https://ultraethernet.org/). The spec distribution site.
- UEC v1.0 Specification (June 2025) — download from [ultraethernet.org](https://ultraethernet.org/).
- UEC member list — [ultraethernet.org/members](https://ultraethernet.org/members/).
- UEC whitepaper (July 2023, "Ultra Ethernet Consortium: Overview") — [ultraethernet.org/wp-content/uploads/sites/20/2023/10/23.07.12-UEC-1.0-Overview-FINAL-WITH-LOGO.pdf](https://ultraethernet.org/wp-content/uploads/sites/20/2023/10/23.07.12-UEC-1.0-Overview-FINAL-WITH-LOGO.pdf).
- Linux Foundation UEC Project page — [linuxfoundation.org/press/ultra-ethernet-consortium](https://www.linuxfoundation.org/press/ultra-ethernet-consortium).

## NCCL and collective libraries (Chapters 5, 8)

- NVIDIA NCCL — [github.com/NVIDIA/nccl](https://github.com/NVIDIA/nccl). Reference open-source implementation.
- NCCL documentation — [docs.nvidia.com/deeplearning/nccl](https://docs.nvidia.com/deeplearning/nccl/). Env-vars including `NCCL_IB_HCA`, `NCCL_IB_SPLIT_DATA_ON_QPS`, `NCCL_IB_TC`.
- nccl-tests — [github.com/NVIDIA/nccl-tests](https://github.com/NVIDIA/nccl-tests). Benchmark harness.
- AMD RCCL — [github.com/ROCm/rccl](https://github.com/ROCm/rccl).
- Microsoft MSCCL — [github.com/microsoft/msccl](https://github.com/microsoft/msccl).

## Related protocol / overlay specifications

- VXLAN RFC 7348 (linked above).
- Geneve RFC 8926 — [datatracker.ietf.org/doc/html/rfc8926](https://datatracker.ietf.org/doc/html/rfc8926). Alternative overlay; some NOS vendors prefer Geneve to VXLAN.
- MACsec IEEE 802.1AE — [standards.ieee.org/standard/802_1AE-2018.html](https://standards.ieee.org/standard/802_1AE-2018.html). Link-layer encryption (relevant for `mod-110` tenant isolation).

## Peer modules in this track

- [`mod-103-infiniband-fabric-engineering`](../mod-103-infiniband-fabric-engineering/) — the IB side of the compare-point. Chapter 1 of this module assumes `mod-103` Chapters 1 and 2.
- [`mod-105-collective-communication-engineering`](../mod-105-collective-communication-engineering/) — NCCL/RCCL/MSCCL algorithm selection downstream of this module.
- [`mod-106-topology-and-rail-engineering`](../mod-106-topology-and-rail-engineering/) — rail-optimised topology that Chapter 5 Meta references.
- [`mod-107-congestion-control-and-routing`](../mod-107-congestion-control-and-routing/) — deep dive on adaptive routing (Chapter 4) and CC algorithms (Chapters 2/4/7).
- [`mod-108-storage-fabric-for-ai`](../mod-108-storage-fabric-for-ai/) — storage-fabric treatment that shares some of this module's QoS primitives.
- [`mod-109-fabric-observability-and-telemetry`](../mod-109-fabric-observability-and-telemetry/) — SLI/SLO catalogue downstream of this module's counters.
- [`mod-110-fabric-security-and-multi-tenant-isolation`](../mod-110-fabric-security-and-multi-tenant-isolation/) — full multi-tenant isolation on top of Chapter 6.
- [`mod-111-scheduler-and-platform-integration`](../mod-111-scheduler-and-platform-integration/) — Kubernetes / Slurm consumers.
- [`mod-112-qualification-benchmarks-and-incident-response`](../mod-112-qualification-benchmarks-and-incident-response/) — pod-wide qualification.

## Peer-role resources

- `ai-infra-inference-engineer-learning` — the peer role Chapter 8 names.
- `ai-infra-sre-learning` — the SRE peer named by `mod-103` Chapter 7; the equivalent boundary for Ethernet-fabric operations.

## Reading-order recommendation

If you only have three hours:

1. Read Chapter 1 (RoCEv2 end-to-end) in full.
2. Read Chapter 2 (DCB, PFC, ECN) in full.
3. Skim Chapter 3's twelve-knob matrix.
4. Attempt `exercise-01` end-to-end.

If you have the full 18 hours, follow the sequence in the module README's "How to work through it."
