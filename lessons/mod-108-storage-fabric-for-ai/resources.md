# Resources — mod-108-storage-fabric-for-ai

Primary references for the chapters and exercises in this module. Standards first; vendor documentation for the operational detail; research + operational papers where they are the authoritative account. The ordering matches the chapter flow where it can.

## Standards

### RPC-over-RDMA and NFS

- IETF RFC 8166, *Remote Direct Memory Access Transport for Remote Procedure Call v1*, L. Lever, S. Shepler, C. Callaghan, January 2017 — [rfc-editor.org/rfc/rfc8166](https://www.rfc-editor.org/rfc/rfc8166). Chapter 4's primary citation.
- IETF RFC 8167, *Bidirectional Remote Procedure Call On RPC-over-RDMA Transports*, L. Lever, June 2017 — [rfc-editor.org/rfc/rfc8167](https://www.rfc-editor.org/rfc/rfc8167).
- IETF RFC 8267, *NFS Upper-Layer Binding to RPC-over-RDMA v1*, L. Lever, October 2017 — [rfc-editor.org/rfc/rfc8267](https://www.rfc-editor.org/rfc/rfc8267). How NFSv4 is carried.
- IETF RFC 5666, *RPC-over-RDMA v1 (obsoleted by 8166)* — [rfc-editor.org/rfc/rfc5666](https://www.rfc-editor.org/rfc/rfc5666). Historical.
- IETF RFC 5667, *NFSv2/v3/v4 over RDMA — port numbers and semantics* — [rfc-editor.org/rfc/rfc5667](https://www.rfc-editor.org/rfc/rfc5667). Port 20049.
- IETF RFC 5531, *RPC Protocol Version 2*, R. Thurlow, May 2009 — [rfc-editor.org/rfc/rfc5531](https://www.rfc-editor.org/rfc/rfc5531). The RPC layer under RPC-RDMA.
- IETF RFC 5661, *Network File System (NFS) Version 4 Minor Version 1 Protocol*, S. Shepler et al., January 2010 — [rfc-editor.org/rfc/rfc5661](https://www.rfc-editor.org/rfc/rfc5661). NFSv4.1 and pNFS.
- IETF RFC 8881, *Network File System (NFS) Version 4 Minor Version 2 Protocol*, T. Haynes, D. Noveck, August 2020 — [rfc-editor.org/rfc/rfc8881](https://www.rfc-editor.org/rfc/rfc8881).

### RDMA (verbs, RoCE, iWARP)

- IBTA, *InfiniBand Architecture Specification, Volume 1, Release 1.5* — [infinibandta.org/ibta-specifications-download](https://www.infinibandta.org/ibta-specifications-download/). Chapters 7 (Flow Control), 11 (SL-to-VL mapping), Annex A17 (RoCEv2).
- IETF RFC 5040, *A Remote Direct Memory Access Protocol Specification* — [rfc-editor.org/rfc/rfc5040](https://www.rfc-editor.org/rfc/rfc5040). iWARP RDMAP.
- IETF RFC 5041, *Direct Data Placement over Reliable Transports* — [rfc-editor.org/rfc/rfc5041](https://www.rfc-editor.org/rfc/rfc5041). DDP.

### DCB / lossless Ethernet (for TC1)

- IEEE 802.1Qbb-2011, *Priority-based Flow Control* (now in 802.1Q-2022) — [standards.ieee.org/standard/802_1Q-2022](https://standards.ieee.org/standard/802_1Q-2022.html).
- IEEE 802.1Qaz-2011, *Enhanced Transmission Selection (ETS) + DCBX* (now in 802.1Q-2022).
- IETF RFC 3168, *The Addition of Explicit Congestion Notification (ECN) to IP* — [rfc-editor.org/rfc/rfc3168](https://www.rfc-editor.org/rfc/rfc3168).
- IETF RFC 7567, *IETF Recommendations Regarding Active Queue Management* — [rfc-editor.org/rfc/rfc7567](https://www.rfc-editor.org/rfc/rfc7567).

## NVIDIA GPUDirect Storage (Chapter 2 + Exercise 1)

- NVIDIA, *GPUDirect Storage Design Guide* — [docs.nvidia.com/gpudirect-storage/design-guide](https://docs.nvidia.com/gpudirect-storage/design-guide/index.html). The architectural overview.
- NVIDIA, *GPUDirect Storage Installation and Troubleshooting Guide* — [docs.nvidia.com/gpudirect-storage/troubleshooting-guide](https://docs.nvidia.com/gpudirect-storage/troubleshooting-guide/index.html). The common-failure catalogue.
- NVIDIA, *GPUDirect Storage cuFile API Reference* — [docs.nvidia.com/gpudirect-storage/api-reference-guide](https://docs.nvidia.com/gpudirect-storage/api-reference-guide/index.html). The C API surface.
- NVIDIA, *GPUDirect Storage Overview Guide* — [docs.nvidia.com/gpudirect-storage/overview-guide](https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html).
- NVIDIA, *GPUDirect Storage Release Notes* — [docs.nvidia.com/gpudirect-storage/release-notes](https://docs.nvidia.com/gpudirect-storage/release-notes/index.html). Compat matrix per release.
- `nvidia/gpudirect-storage` on GitHub — [github.com/NVIDIA/gpudirect-storage](https://github.com/NVIDIA/gpudirect-storage). Sample code, headers, issue tracker.
- NVIDIA, *Magnum IO GPUDirect Storage white paper* — [developer.nvidia.com/magnum-io](https://developer.nvidia.com/magnum-io). Marketing-forward but with concrete DMA diagrams.
- NVIDIA DOCA RDMA + PeerDirect documentation — [docs.nvidia.com/doca](https://docs.nvidia.com/doca/).
- `kvikio` (Python cuFile bindings in RAPIDS) — [github.com/rapidsai/kvikio](https://github.com/rapidsai/kvikio).
- NVIDIA DALI (data loader with GDS integration) — [docs.nvidia.com/deeplearning/dali](https://docs.nvidia.com/deeplearning/dali/).

## Parallel filesystems (Chapter 3 + Exercise 2)

### Lustre

- *Lustre Operations Manual* — [doc.lustre.org/lustre_manual.xhtml](https://doc.lustre.org/lustre_manual.xhtml). Especially chapters on LNET, `lnetctl`, tuning (`llite`, `lctl`), routing, and PCC.
- Lustre source — [github.com/whamcloud/lustre-release](https://github.com/whamcloud/lustre-release). The authoritative LNET + LND implementations.
- DDN EXAScaler Reference Architecture for AI — [ddn.com/products/exascaler-ai](https://www.ddn.com/products/exascaler-ai/) (vendor marketing; look for co-engineered GDS pages).
- HPE Cray ClusterStor E1000 documentation — [hpe.com](https://www.hpe.com/) (search HPE Cray ClusterStor E1000 Administration Guide).
- OpenSFS Lustre community page — [opensfs.org](https://www.opensfs.org/).

### WEKA

- *WEKA Documentation Hub* — [docs.weka.io](https://docs.weka.io/). Main entry.
- WEKA Architecture Whitepaper — [weka.io/resources](https://www.weka.io/resources/).
- WEKA Client Reference Guide — [docs.weka.io/client](https://docs.weka.io/client/).
- WEKA + NVIDIA DGX + cuFile joint deployment guides — [weka.io/partner/nvidia](https://www.weka.io/partner/nvidia/).

### VAST Data

- *VAST Data Universal Storage platform documentation* — [vastdata.com/documentation](https://www.vastdata.com/documentation).
- VAST Data DASE Architecture Whitepaper — [vastdata.com/resources](https://www.vastdata.com/resources).
- VAST NFS-over-RDMA + nconnect configuration guide — vendor portal (authentication required for latest) — [support.vastdata.com](https://support.vastdata.com/).

### DAOS

- *DAOS Administration Guide* and *DAOS User Guide* — [docs.daos.io](https://docs.daos.io/).
- DAOS source — [github.com/daos-stack/daos](https://github.com/daos-stack/daos). The OFI providers and `libdaos` implementation.
- Argonne ALCF Aurora documentation (DAOS as the production storage of a top-tier HPC system) — [alcf.anl.gov](https://www.alcf.anl.gov/).
- *libfabric* documentation — [ofiwg.github.io/libfabric](https://ofiwg.github.io/libfabric/). The OFI substrate under DAOS.

### CephFS

- *Ceph Documentation* — [docs.ceph.com/en/latest](https://docs.ceph.com/en/latest/). CephFS and the `async+rdma` messenger.
- Ceph source — [github.com/ceph/ceph](https://github.com/ceph/ceph).

## NFS-over-RDMA + Linux kernel (Chapter 4 + Exercise 3)

- Linux kernel documentation, *NFS and RDMA* — [kernel.org/doc/html/latest/filesystems/nfs](https://www.kernel.org/doc/html/latest/filesystems/nfs/).
- Linux kernel source: `net/sunrpc/xprtrdma/*` and `net/sunrpc/svc_rdma*` — [github.com/torvalds/linux](https://github.com/torvalds/linux/tree/master/net/sunrpc/xprtrdma).
- Chuck Lever's technical talks at Linux Plumbers / SNIA / LSFMM on NFS-RDMA client/server internals — [kernel.org/people/cel](https://www.kernel.org/people/cel/) (author's home page) and [snia.org](https://www.snia.org/) (SNIA SDC archive).
- `rdma-core` userspace tools — [github.com/linux-rdma/rdma-core](https://github.com/linux-rdma/rdma-core).
- `nfs-utils` source — [git.linux-nfs.org/?p=steved/nfs-utils.git](http://git.linux-nfs.org/?p=steved/nfs-utils.git).
- `nfs-ganesha` user-space NFS server (supports RDMA) — [github.com/nfs-ganesha/nfs-ganesha](https://github.com/nfs-ganesha/nfs-ganesha).
- `rxe` software RoCE driver (for labs without real RDMA hardware) — [docs.kernel.org/infiniband/rxe](https://docs.kernel.org/infiniband/rxe.html).
- *Linux `rpcdebug(8)` manual* — [man7.org/linux/man-pages/man8/rpcdebug.8.html](https://man7.org/linux/man-pages/man8/rpcdebug.8.html).

## Bandwidth-budget and checkpoint research (Chapter 5 + Exercise 4)

- Mohan, Phanishayee, Chauhan, *"Analyzing and Mitigating Data Stalls in DNN Training,"* VLDB 2021 — [vldb.org/pvldb/vol14/p771-mohan.pdf](http://www.vldb.org/pvldb/vol14/p771-mohan.pdf). The CoorDL paper; the canonical data-stall analysis.
- Eisenman, Matam, Ingram, Mudigere, Krishnamoorthi, Maltoni, Cherkasova, Saxena, *"Check-N-Run: a Checkpointing System for Training Deep Learning Recommendation Models,"* NSDI 2022 — [usenix.org/conference/nsdi22/presentation/eisenman](https://www.usenix.org/conference/nsdi22/presentation/eisenman).
- Eisenman et al., *"CheckFreq: Frequent, Fine-Grained DNN Checkpointing,"* FAST 2021 — [usenix.org/conference/fast21/presentation/eisenman](https://www.usenix.org/conference/fast21/presentation/eisenman).
- NVIDIA, *DGX SuperPOD Reference Architecture* — [docs.nvidia.com/dgx-superpod](https://docs.nvidia.com/dgx-superpod/). Documented pod-level storage sizing.
- DeepSpeed Universal Checkpointing — [github.com/microsoft/DeepSpeed](https://github.com/microsoft/DeepSpeed) and the DeepSpeed ZeRO paper (Rajbhandari et al., SC 2020).
- Megatron-LM checkpoint code — [github.com/NVIDIA/Megatron-LM](https://github.com/NVIDIA/Megatron-LM).
- NVIDIA NeMo — [docs.nvidia.com/nemo-framework](https://docs.nvidia.com/nemo-framework/).

## Overlay-vs-shared operational papers (Chapter 6 + Exercise 5)

- Guo, Li, Dang, Lin, Eran, Liron, Padhye, Raindel, Yahia, Zhang, *"RDMA over Commodity Ethernet at Scale,"* SIGCOMM 2016 — [doi.org/10.1145/2934872.2934908](https://doi.org/10.1145/2934872.2934908). The PFC-storm narrative behind the shared-fabric risk model.
- Meta Engineering, *"Building Meta's GenAI Infrastructure,"* March 2024 — [engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/](https://engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/). Meta's RoCE + storage posture.
- Meta SIGCOMM 2024 AI RoCE paper — follow current citations. `mod-104` Chapter 5 is the module that reads this paper.
- NVIDIA DGX SuperPOD Reference Architecture — the documented dedicated-storage-fabric design.
- NVIDIA Spectrum-X whitepapers — [nvidia.com/en-us/networking/spectrum-x](https://www.nvidia.com/en-us/networking/spectrum-x/). In-fabric CC + per-TC admission on Spectrum-X.

## Linux kernel + Mellanox / NVIDIA / BlueField documentation

- NVIDIA MLNX_OFED documentation — [docs.nvidia.com/networking/display/mlnxofedv](https://docs.nvidia.com/networking/display/mlnxofedv).
- NVIDIA DOCA documentation — [docs.nvidia.com/doca](https://docs.nvidia.com/doca/). The modern replacement for MLNX_OFED on BlueField.
- NVIDIA NVMe-oF / GDS integration notes within DOCA.
- NVIDIA UFM — [docs.nvidia.com/networking/display/ufmenterpriseumlatest](https://docs.nvidia.com/networking/display/ufmenterpriseumlatest/).
- NVIDIA Cumulus Linux — [docs.nvidia.com/networking-ethernet-software/cumulus-linux/Network-Solutions/RDMA-over-Converged-Ethernet-RoCE](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/Network-Solutions/RDMA-over-Converged-Ethernet-RoCE/).
- SONiC community wiki, *QoS and ACL* — [github.com/sonic-net/SONiC/wiki](https://github.com/sonic-net/SONiC/wiki).

## Training-pipeline-engineer boundary (Chapter 7)

- PyTorch DataLoader + torch.utils.data — [pytorch.org/docs/stable/data](https://pytorch.org/docs/stable/data.html).
- PyTorch io_uring integration and `torch.utils.data.DataLoader` worker patterns — same source.
- NVIDIA DALI — [docs.nvidia.com/deeplearning/dali](https://docs.nvidia.com/deeplearning/dali/).
- MosaicML / Composer and the Mosaic Streaming Dataset — [docs.mosaicml.com](https://docs.mosaicml.com/).
- `webdataset` — [github.com/webdataset/webdataset](https://github.com/webdataset/webdataset).
- AIStore — [github.com/NVIDIA/aistore](https://github.com/NVIDIA/aistore). Cache / sharding front-end for AI object stores.
- `training-pipeline-engineer` role definition — the AI Infra role catalog (level 30, Machine Learning Platforms family).

## Related modules

- `mod-101-ai-cluster-network-position-and-fundamentals` — the five-fabric mental model that places storage.
- `mod-103-infiniband-fabric-engineering` — IB verbs + SL/VL under Lustre `o2iblnd` and DAOS `verbs`.
- `mod-104-rocev2-and-lossless-ethernet-fabric` — RoCEv2 + DCB primitives that TC1 rides.
- `mod-107-congestion-control-and-routing` — the four-class policy; TC1 is this module's working class.
- `mod-109-fabric-observability-and-telemetry` — per-TC counters + the GDS SLI dashboard this module alerts on.
- `mod-110-fabric-security-and-multi-tenant-isolation` — tenant isolation layered on the TC1 overlay; MACsec / IPsec on storage.
- `mod-111-scheduler-and-platform-integration` — scheduler support for ckpt cadence staggering + storage-tier awareness.
- `mod-112-qualification-benchmarks-and-incident-response` — storage burn-in protocol (`gdsio`, IO500 at pod scale) and slow-drain + ckpt-storm incident playbooks.
- `mod-113-cross-functional-program-and-vendor-engagement` — storage-vendor engagement patterns (WEKA / VAST / DDN POCs).

## Conferences and venues worth skimming

- **SIGCOMM / NSDI / OSDI / FAST** — the operational storage-for-AI papers (CheckFreq, CoorDL, Check-N-Run, Meta AI RoCE, etc.) all come from these venues.
- **SC (Supercomputing)** — HPC + Lustre + DAOS depth, Aurora operator reports.
- **SNIA SDC (Storage Developer Conference)** — the authoritative NFS / RDMA + RPC-RDMA talks.
- **OCP Global Summit** — hyperscaler disclosures on AI storage fabrics.
- **Linux Plumbers / LSFMM / Netdev** — kernel-side NFS-RDMA and io_uring developments.

## Reading-order recommendation

If you only have three hours for the whole module:

1. Chapter 1 (position + TC1 contract) — 30 min.
2. Chapter 2 (GDS end-to-end) — 60 min.
3. Chapter 5 (budget worksheet) — 30 min.
4. Attempt `exercise-01` (GDS verification) — the rest.

If you have the full 12 hours, the sequence in `README.md` applies.

## When to depart from the reading order

- **If an incident this week is on NFS-oRDMA**: Chapter 4 first, then `exercise-03`. The RFC 8166 walk resolves most "the RDMA transport is slow" tickets.
- **If you're procuring a new storage vendor**: Chapter 3 + `exercise-02` (vendor drill) are the primary artefacts. Chapter 6 + `exercise-05` close the overlay decision.
- **If you're onboarding a new engineer**: Chapter 1 first. The ownership model is what prevents the typical "two teams, different models" incident.
- **If you're writing a pod capacity plan**: Chapter 5 + `exercise-04` are the direct deliverables. Chapter 6 + `exercise-05` close the overlay decision.
- **If you're working with the `training-pipeline-engineer` peer**: Chapter 7 + the handoff-doc template are the primary consumers.
