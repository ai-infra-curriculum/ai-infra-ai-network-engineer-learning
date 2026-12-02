# Resources — mod-107-congestion-control-and-routing

Primary references for the chapters and exercises in this module. Standards first; original research where the topic descends from a specific paper; vendor documentation for operational detail; operational / hyperscaler papers where they are the authoritative account of production practice.

## Standards

### ECN / AQM

- IETF RFC 3168, *The Addition of Explicit Congestion Notification (ECN) to IP*, K. Ramakrishnan, S. Floyd, D. Black, September 2001 — [rfc-editor.org/rfc/rfc3168](https://www.rfc-editor.org/rfc/rfc3168). Chapter 6's primary citation.
- IETF RFC 7567, *IETF Recommendations Regarding Active Queue Management*, F. Baker, G. Fairhurst (eds.), July 2015 — [rfc-editor.org/rfc/rfc7567](https://www.rfc-editor.org/rfc/rfc7567). The AQM BCP.
- IETF RFC 6040, *Tunnelling of Explicit Congestion Notification*, November 2010 — [rfc-editor.org/rfc/rfc6040](https://www.rfc-editor.org/rfc/rfc6040). ECN through VXLAN / GENEVE.
- IETF RFC 8311, *Relaxing Restrictions on Explicit Congestion Notification (ECN) Experimentation*, January 2018 — [rfc-editor.org/rfc/rfc8311](https://www.rfc-editor.org/rfc/rfc8311). The L4S enabler.
- IETF RFC 8257, *Data Center TCP (DCTCP): TCP Congestion Control for Data Centers*, October 2017 — [rfc-editor.org/rfc/rfc8257](https://www.rfc-editor.org/rfc/rfc8257).
- IETF RFC 2474, *Definition of the Differentiated Services Field (DS Field)* — [rfc-editor.org/rfc/rfc2474](https://www.rfc-editor.org/rfc/rfc2474). DSCP.

### IEEE 802.1 (PFC, ETS, DCBX, VLAN)

- IEEE 802.1Qbb-2011, *Priority-based Flow Control* — [standards.ieee.org/standard/802_1Qbb-2011](https://standards.ieee.org/standard/802_1Qbb-2011.html). Folded into 802.1Q-2022.
- IEEE 802.1Qaz-2011, *Enhanced Transmission Selection (ETS) + DCBX* — folded into 802.1Q-2022.
- IEEE 802.1Q-2022, *Bridges and Bridged Networks* — [standards.ieee.org/standard/802_1Q-2022](https://standards.ieee.org/standard/802_1Q-2022.html). The base bridging standard; Clauses 36 (PFC), 37 (ETS), 38 (DCBX).
- IEEE 802.3-2022, *Ethernet* — base standard, including 802.3x PAUSE.

### InfiniBand

- *InfiniBand Architecture Specification Volume 1, Release 1.5* — [infinibandta.org/ibta-specifications-download](https://www.infinibandta.org/ibta-specifications-download/). Chapters 7 (Flow Control), 11 (SL-to-VL mapping), and Annex A17 (RoCEv2) are the ones this module relies on.

## The congestion-control family (Chapter 1)

- Zhu, Eran, Firestone, Guo, Lipshteyn, Liron, Padhye, Raindel, Yahia, Zhang, *"Congestion Control for Large-Scale RDMA Deployments,"* SIGCOMM 2015 — [doi.org/10.1145/2785956.2787484](https://doi.org/10.1145/2785956.2787484). DCQCN.
- Guo, Li, Dang, Lin, Eran, Liron, Padhye, Raindel, Yahia, Zhang, *"RDMA over Commodity Ethernet at Scale,"* SIGCOMM 2016 — [doi.org/10.1145/2934872.2934908](https://doi.org/10.1145/2934872.2934908). The Microsoft Azure DCQCN deployment experience.
- Mittal, Lam, Dukkipati, Blem, Wassel, Ghobadi, Vahdat, Wang, Wetherall, Zats, *"TIMELY: RTT-Based Congestion Control for the Datacenter,"* SIGCOMM 2015 — [doi.org/10.1145/2785956.2787510](https://doi.org/10.1145/2785956.2787510).
- Kumar, Dukkipati, Lewis, Cui, Wang, Li, Valancius, Lam, Liu, Blem, Ramachandra, Chavarria-Miranda, Wetherall, Vahdat, *"Swift: Delay is Simple and Effective for Congestion Control in the Datacenter,"* SIGCOMM 2020 — [doi.org/10.1145/3387514.3406591](https://doi.org/10.1145/3387514.3406591).
- Li, Miao, Liu, Zhang, Liu, Yu, Hu, Chen, Wu, Wang, Gao, Lu, Chu, *"HPCC: High Precision Congestion Control,"* SIGCOMM 2019 — [doi.org/10.1145/3341302.3342085](https://doi.org/10.1145/3341302.3342085).
- Mittal, Shpiner, Panda, Zahavi, Krishnamurthy, Ratnasamy, Shenker, *"Revisiting Network Support for RDMA,"* SIGCOMM 2018 — [doi.org/10.1145/3230543.3230557](https://doi.org/10.1145/3230543.3230557). IRN.
- Olteanu, Agache, Voinescu, Raiciu, *"An edge-queued datagram service for all datacenter traffic,"* NSDI 2022 — [usenix.org/conference/nsdi22/presentation/olteanu](https://www.usenix.org/conference/nsdi22/presentation/olteanu). EQDS.
- Alizadeh, Greenberg, Maltz, Padhye, Patel, Prabhakar, Sengupta, Sridharan, *"Data Center TCP (DCTCP),"* SIGCOMM 2010 — [doi.org/10.1145/1851182.1851192](https://doi.org/10.1145/1851182.1851192). Original DCTCP algorithm (RFC 8257 is the standards track).
- Addanki, Michel, Hoefler, *"PowerTCP: Pushing the Performance Limits of Datacenter Networks,"* NSDI 2022 — INT-family successor to HPCC.
- Alizadeh, Edsall, Dharmapurikar, Vaidyanathan, Chu, Fingerhut, Lam, Matus, Pan, Yadav, Varghese, *"CONGA: Distributed Congestion-Aware Load Balancing for Datacenters,"* SIGCOMM 2014 — [doi.org/10.1145/2619239.2626316](https://doi.org/10.1145/2619239.2626316). Flowlet switching / AR ancestor.
- Vanini, Pan, Alizadeh, Taheri, Edsall, *"Let It Flow: Resilient Asymmetric Load Balancing with Flowlet Switching,"* NSDI 2017 — [usenix.org/conference/nsdi17/technical-sessions/presentation/vanini](https://www.usenix.org/conference/nsdi17/technical-sessions/presentation/vanini).

## DCQCN tuning (Chapter 2)

- NVIDIA MLNX_OFED / DOCA documentation, *RoCE Congestion Control* — [docs.nvidia.com/networking/display/mlnxofedv](https://docs.nvidia.com/networking/display/mlnxofedv). The authoritative knob reference.
- NVIDIA Enterprise Support knowledge base, *RoCE Configuration* — [enterprise-support.nvidia.com/s/article/roce-configuration](https://enterprise-support.nvidia.com/s/article/roce-configuration).
- NVIDIA Cumulus Linux documentation — [docs.nvidia.com/networking-ethernet-software/cumulus-linux/Network-Solutions/RDMA-over-Converged-Ethernet-RoCE/](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/Network-Solutions/RDMA-over-Converged-Ethernet-RoCE/).
- SONiC community wiki, *QoS and ACL* — [github.com/sonic-net/SONiC/wiki](https://github.com/sonic-net/SONiC/wiki).
- Arista EOS *RoCE and PFC* configuration guide — [arista.com](https://www.arista.com/) (search EOS User Manual, PFC chapter).
- Cisco NX-OS *Priority Flow Control* configuration guide — [cisco.com](https://www.cisco.com/) (search Nexus 9000 QoS).

## Adaptive routing and packet spraying (Chapter 3)

- NVIDIA UFM *Adaptive Routing* documentation — [docs.nvidia.com/networking/display/mlnxofedv](https://docs.nvidia.com/networking/display/mlnxofedv) (search "Adaptive Routing").
- Zahavi, Keslassy, Kolodny, *"Quasi-Adaptive Routing on Fat-Trees with Probabilistic Packet Spraying,"* HPDC 2010 — [doi.org/10.1145/1851476.1851480](https://doi.org/10.1145/1851476.1851480).
- Zahavi, *"D-Mod-K Routing Providing Non-Blocking Traffic for Shift Permutations on Real Life Fat-Trees,"* CCGRID 2010.
- NVIDIA Spectrum-X whitepapers — [nvidia.com/en-us/networking/spectrum-x](https://www.nvidia.com/en-us/networking/spectrum-x/).
- OpenSM source — [github.com/linux-rdma/opensm](https://github.com/linux-rdma/opensm). The `ar_ftree` routing engine implementation.
- *Ultra Ethernet Transport (UET) Specification v1.0*, UEC, June 2025 — [ultraethernet.org/specifications](https://ultraethernet.org/specifications/).

## QoS and traffic-class mapping (Chapter 4)

- RFC 2474 (DSCP) — above.
- RFC 4594, *Configuration Guidelines for DiffServ Service Classes* — [rfc-editor.org/rfc/rfc4594](https://www.rfc-editor.org/rfc/rfc4594). The DSCP class vocabulary.
- Guo et al., SIGCOMM 2016 (above). The Microsoft Azure DSCP table every operator cites.
- `mod-104` Chapter 3 — per-NOS syntax for DSCP/TC/PFC/ETS on SONiC, Cumulus, EOS, NX-OS, Junos.
- `mod-103` Chapter 5 — IB pkey + SL isolation primitives.

## Alternative transports (Chapter 5)

### AWS SRD / EFA

- Shalev, Ayoub, Bshara, Sabbag, *"Supercomputing in the Cloud with Elastic Fabric Adapter,"* AWS re:Invent and IEEE Micro — [ieeexplore.ieee.org/document/9105080](https://ieeexplore.ieee.org/document/9105080).
- AWS *Elastic Fabric Adapter User Guide* — [docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html).
- `libfabric` with EFA provider — [github.com/ofiwg/libfabric](https://github.com/ofiwg/libfabric).
- `aws-ofi-nccl` plugin — [github.com/aws/aws-ofi-nccl](https://github.com/aws/aws-ofi-nccl).

### Google Aquila / Falcon

- Gibson, Hare, Fornell, Fox, Ganly, Grobler, Hassan, Lai, Lin, Mistry, Monaghan, Roy, Sheth, Stansbury, Vahdat, *"Aquila: A unified, low-latency fabric for datacenter networks,"* NSDI 2022 — [usenix.org/conference/nsdi22/presentation/gibson](https://www.usenix.org/conference/nsdi22/presentation/gibson).
- Addanki et al., *"Falcon: Reliable, Low Latency Hardware Network Transport,"* USENIX ATC 2024 — [usenix.org/conference/atc24/presentation/addanki](https://www.usenix.org/conference/atc24/presentation/addanki).
- Marty, de Kruijf, Adriaens, Alfeld, Bauer, Contavalli, Dalton, Dukkipati, Evans, Gribble, Kidd, Kononov, Kumar, Mauer, Musick, Olson, Rubow, Ryan, Springborn, Turner, Valancius, Wang, Vahdat, *"Snap: a Microkernel Approach to Host Networking,"* SOSP 2019 — [doi.org/10.1145/3341301.3359657](https://doi.org/10.1145/3341301.3359657). The Pony-Express / Snap substrate on which Swift runs.

### UEC Ultra Ethernet

- Ultra Ethernet Consortium — [ultraethernet.org](https://ultraethernet.org/).
- *UET v1.0 Specification* — [ultraethernet.org/specifications](https://ultraethernet.org/specifications/). The primary document.
- UEC whitepapers — [ultraethernet.org/resources](https://ultraethernet.org/resources/). Architecture overviews, pillars, use-case papers.
- Linux Foundation Ultra Ethernet Consortium page — [linuxfoundation.org/projects/ultra-ethernet-consortium](https://www.linuxfoundation.org/projects/ultra-ethernet-consortium/).

## Standards reading — the three primary (Chapter 6)

- RFC 3168, RFC 7567, RFC 6040, RFC 8311 — all above.
- IEEE 802.1Q-2022 — above.

## Hyperscaler operational papers

- Guo et al., SIGCOMM 2016 — Microsoft Azure DCQCN at scale (above).
- Mittal et al., SIGCOMM 2015 — TIMELY, Google (above).
- Kumar et al., SIGCOMM 2020 — Swift, Google (above).
- Meta Engineering, *"Building Meta's GenAI Infrastructure,"* March 2024 — [engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure](https://engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/).
- *Meta* SIGCOMM 2024 AI RoCE deployment paper (follow current citations — authoritative if primary references are found; `mod-104` Chapter 5 is the module where this paper is read in depth).
- Alibaba and Microsoft HPCC papers (Li 2019, Guo 2016) — above.

## Vendor documentation (operational)

- NVIDIA DOCA — [docs.nvidia.com/doca](https://docs.nvidia.com/doca/).
- NVIDIA UFM — [docs.nvidia.com/networking/display/ufmenterpriseumlatest](https://docs.nvidia.com/networking/display/ufmenterpriseumlatest/).
- NVIDIA NetQ — [docs.nvidia.com/networking-ethernet-software/cumulus-netq](https://docs.nvidia.com/networking-ethernet-software/cumulus-netq/).
- Broadcom Trident / Tomahawk / Jericho family product pages — [broadcom.com/products/ethernet-connectivity](https://www.broadcom.com/products/ethernet-connectivity).
- Cisco Nexus 9000 series documentation.
- Arista EOS user manuals.
- Juniper QFX series user manuals.

## Related modules

- `mod-101-ai-cluster-network-position-and-fundamentals/` — the five-fabric mental model.
- `mod-103-infiniband-fabric-engineering/` — IB routing engines, OpenSM QoS, SL/VL mapping.
- `mod-104-rocev2-and-lossless-ethernet-fabric/` — DCB/PFC/ECN/DCQCN first principles and per-NOS syntax; Spectrum-X; Meta/Microsoft case studies; UEC v1.0 at module-level depth.
- `mod-105-collective-communication-engineering/` — NCCL / RCCL / MSCCL; PXN; topology-aware algorithm selection.
- `mod-106-topology-and-rail-engineering/` — the rail-optimised fat-tree on which this module's routing lives.
- `mod-108-storage-fabric-for-ai/` — storage fabric specifics; the TC1 class.
- `mod-109-fabric-observability-and-telemetry/` — per-TC counter dashboards, DCQCN SLIs.
- `mod-110-fabric-security-and-multi-tenant-isolation/` — tenant isolation layered on the TC policy.
- `mod-111-scheduler-and-platform-integration/` — scheduler placement with rail / TC awareness.
- `mod-112-qualification-benchmarks-and-incident-response/` — DCQCN tuning burn-in protocol, PFC-storm incident playbook.
- `mod-113-cross-functional-program-and-vendor-engagement/` — vendor-engagement for UEC commits and alternative-transport pilots.

## Conferences and venues worth skimming

- **SIGCOMM** (annual) — DCQCN, DCTCP, Timely, Swift, HPCC, IRN, CONGA all come from here. The field's primary venue.
- **NSDI** (annual) — EQDS, Aquila, Falcon, and PowerTCP all come from NSDI.
- **USENIX ATC** — Falcon.
- **IEEE Micro / ICPP** — the AWS SRD paper and derivatives.
- **HotNets** — speculative / early-stage ideas, often prefiguring the next SIGCOMM / NSDI paper.
- **OCP Global Summit** — hyperscaler disclosures on AI networking; UEC-related announcements.

## Reading-order recommendation

If you only have three hours for the whole module:

1. Chapter 6 (standards) — 30 min.
2. Chapter 1 (CC family) — 60 min.
3. Chapter 2 (DCQCN tuning) — 60 min.
4. Attempt `exercise-02` (the cookbook) — the rest.

If you have the full 16 hours:

1. Chapter 1 → `exercise-01` (3 hours).
2. Chapter 6 (1 hour).
3. Chapter 2 → `exercise-02` (3 hours).
4. Chapter 3 → `exercise-03` (3 hours).
5. Chapter 4 → `exercise-04` (2 hours).
6. Chapter 5 → `exercise-05` (3 hours).
7. Reading buffer / spec read (1 hour).

## When to depart from the reading order

- **If you're mid-DCQCN-tuning incident this week**: Chapter 2 first, then Chapter 6's PFC clauses. Exercise-02 is the direct deliverable.
- **If you're writing a procurement doc on UEC**: Chapter 5 and `exercise-05`. Chapters 1 and 3 give you the research vocabulary you need in the vendor review.
- **If you're onboarding a new engineer**: Chapter 1 first; it is the mental model everything else sits on. The exercise-01 read-through is the best single investment for a new hire.
- **If you're working with the `ai-infra-sre` peer**: Chapters 2, 4, and 6. The tuning document and the per-TC alerting posture are their primary consumers.
