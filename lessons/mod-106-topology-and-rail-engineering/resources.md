# Resources — mod-106-topology-and-rail-engineering

Primary references for the chapters and exercises in this module. Standards and vendor documentation first; original research where the topic descends from a specific paper; secondary coverage where the primary source needs an explainer.

## Fat-tree and Clos foundations (Chapter 1)

- Clos, *"A Study of Non-Blocking Switching Networks"*, Bell System Technical Journal 1953 — [doi.org/10.1002/j.1538-7305.1953.tb01433.x](https://doi.org/10.1002/j.1538-7305.1953.tb01433.x). The 1953 proof of three-stage non-blocking switching.
- Leiserson, *"Fat-Trees: Universal Networks for Hardware-Efficient Supercomputing"*, IEEE Trans. Computers 1985 — [doi.org/10.1109/TC.1985.6312192](https://doi.org/10.1109/TC.1985.6312192). Original fat-tree.
- Al-Fares, Loukissas, Vahdat, *"A Scalable, Commodity Data Center Network Architecture"*, SIGCOMM 2008 — [doi.org/10.1145/1402958.1402967](https://doi.org/10.1145/1402958.1402967). k-ary fat-tree in the data centre.
- Mudigonda, Yalagandula, Mogul, *"Taming the Flying Cable Monster: A Topology Design and Optimization Framework for Data-Center Networks"*, USENIX ATC 2011 — further systematisation of DC fat-tree cabling considerations.

## Rail-optimised designs (Chapter 2)

- NVIDIA *DGX H100 SuperPOD Reference Architecture* — [docs.nvidia.com/dgx-superpod/reference-architecture-scalable-infrastructure-h100](https://docs.nvidia.com/dgx-superpod/reference-architecture-scalable-infrastructure-h100/latest/index.html). Canonical rail-optimised reference.
- NVIDIA technical blog, *"Doubling all2all Performance with NCCL 2.12"* — [developer.nvidia.com/blog/doubling-all2all-performance](https://developer.nvidia.com/blog/doubling-all2all-performance-with-nvidia-collective-communication-library-2-12/). PXN introduced.
- NVIDIA NCCL documentation — [docs.nvidia.com/deeplearning/nccl](https://docs.nvidia.com/deeplearning/nccl/) — topology-aware algorithm selection, `NCCL_TOPO_FILE`, `NCCL_PXN_DISABLE`.
- NVIDIA NCCL source — [github.com/NVIDIA/nccl](https://github.com/NVIDIA/nccl). Ground truth for the topology-aware behaviours cited.

## Scaling units, pods, and SuperPODs (Chapter 3)

- NVIDIA *DGX H100 SuperPOD Reference Architecture* (above) — SU / pod / SuperPOD numbers.
- NVIDIA *Spectrum-X Networking Platform* — [nvidia.com/en-us/networking/spectrum-x](https://www.nvidia.com/en-us/networking/spectrum-x/) and *Spectrum-X Reference Architectures* on [docs.nvidia.com](https://docs.nvidia.com/).
- NVIDIA *GB200 NVL72* overview — [nvidia.com/en-us/data-center/gb200-nvl72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/). Rack-scale node.
- NVIDIA Quantum-2 switch family — [nvidia.com/en-us/networking/infiniband-switching](https://www.nvidia.com/en-us/networking/infiniband-switching/). QM9700 / QM9790.
- NVIDIA Quantum-X800 switch family — [nvidia.com/en-us/networking/quantum-x800](https://www.nvidia.com/en-us/networking/quantum-x800/). 800G generation silicon.
- NVIDIA Spectrum-4 / SN5600 product pages — [nvidia.com/en-us/networking/spectrum/](https://www.nvidia.com/en-us/networking/spectrum/).
- NVIDIA ConnectX-7 / ConnectX-8 NIC product pages — [nvidia.com/en-us/networking/connectx](https://www.nvidia.com/en-us/networking/).
- NVIDIA BlueField-3 SuperNIC — [nvidia.com/en-us/networking/bluefield](https://www.nvidia.com/en-us/networking/bluefield/).

## Alternative topologies (Chapter 4)

### Dragonfly / DragonFly+

- Kim, Dally, Scott, Abts, *"Technology-Driven, Highly-Scalable Dragonfly Topology"*, ISCA 2008 — [doi.org/10.1145/1366192.1366221](https://doi.org/10.1145/1366192.1366221). Original Dragonfly.
- Shpiner, Haramaty, Eiger, Zahavi, Gabbay, Talpey, *"Dragonfly+: Low Cost Topology for Scaling Datacenters"*, HiPINEB 2017 — [doi.org/10.1109/HiPINEB.2017.11](https://doi.org/10.1109/HiPINEB.2017.11). DragonFly+.

### Slingshot

- De Sensi, De Matteis, Taranov, Di Girolamo, Rahn, Hoefler, *"An In-Depth Analysis of the Slingshot Interconnect"*, SC 2020 — [doi.org/10.1109/SC41405.2020.00039](https://doi.org/10.1109/SC41405.2020.00039). Independent benchmarks.
- HPE Cray EX documentation — [hpe.com/us/en/high-performance-computing/hpc-networking](https://www.hpe.com/) (search "Cray Slingshot" / "HPE Cray EX"). Vendor product page.

### Google Jupiter / Aquila

- Singh, Ong, Agarwal, Anderson, Armistead, Bannon, Boving, Desai, Felderman, Germano, Kanagala, Provost, Simmons, Tanda, Wanderer, Hölzle, Stuart, Vahdat, *"Jupiter Rising: A Decade of Clos Topologies and Centralized Control in Google's Datacenter Network"*, SIGCOMM 2015 — [dl.acm.org/doi/10.1145/2829988.2787508](https://dl.acm.org/doi/10.1145/2829988.2787508).
- Poutievski, Mashayekhi, Ong, Singh, Tariq, Wang, Zhang, Beauregard, Conner, Gribble, Kapoor, Kratzer, Lee, Liao, Mandal, McLaughlin, Mohsin, Moncaster, Ong, Proulx, Rolston, Satterfield, Seaton, Sharma, Singh, Specht, Suresh, Tariq, Tierney, Tipirneni, Vadalia, Wang, Wen, Zalewski, Zhu, *"Jupiter evolving: transforming Google's datacenter network via optical circuit switches and software-defined networking"*, SIGCOMM 2022 — [dl.acm.org/doi/10.1145/3544216.3544265](https://dl.acm.org/doi/10.1145/3544216.3544265). OCS at the spine.
- Gibson, Hare, Fornell, Fox, Ganly, Grobler, Hassan, Lai, Lin, Mistry, Monaghan, Roy, Sheth, Stansbury, Vahdat, *"Aquila: A unified, low-latency fabric for datacenter networks"*, NSDI 2022 — [usenix.org/conference/nsdi22/presentation/gibson](https://www.usenix.org/conference/nsdi22/presentation/gibson). Google's low-latency scale-up fabric.

### Meta

- Meta Engineering blog, *"Building Meta's GenAI Infrastructure"* (March 2024) — [engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure](https://engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/). The two 24k-H100 cluster descriptions.
- Open Compute Project — [opencompute.org](https://www.opencompute.org/). Meta's OCP talks on rail-switched Ethernet.

### Optical circuit switching / photonics

- Jupiter 2022 paper (above) — spine-tier OCS deployment.
- Lightmatter — [lightmatter.co](https://lightmatter.co/). Photonic switching and interconnect products.
- Polatis / HUBER+SUHNER — [hubersuhnerpolatis.com](https://www.hubersuhner.com/en) (search Polatis). MEMS OCS products.

## Digital-twin tooling (Chapter 5)

- NVIDIA Air — [air.nvidia.com](https://air.nvidia.com/). Hosted simulation platform.
- NVIDIA Air user guide — [docs.nvidia.com/networking-ethernet-software/knowledge-base/NVIDIA-Air](https://docs.nvidia.com/networking-ethernet-software/knowledge-base/NVIDIA-Air/).
- Containerlab — [containerlab.dev](https://containerlab.dev/). Open-source network emulation.
- Containerlab GitHub — [github.com/srl-labs/containerlab](https://github.com/srl-labs/containerlab).
- FRRouting — [frrouting.org](https://frrouting.org/). The routing suite.
- FRR source — [github.com/FRRouting/frr](https://github.com/FRRouting/frr).
- SONiC — [sonicfoundation.dev](https://sonicfoundation.dev/).
- SONiC GitHub organisation — [github.com/sonic-net](https://github.com/sonic-net).
- NVIDIA Cumulus Linux docs — [docs.nvidia.com/networking-ethernet-software/cumulus-linux](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/).
- NVIDIA Cumulus Linux source references and VX image — [github.com/CumulusNetworks](https://github.com/CumulusNetworks) (where open).
- NVIDIA UFM / OpenSM documentation — [docs.nvidia.com/networking/display/mlnxofedv24010331](https://docs.nvidia.com/networking/display/mlnxofedv24010331) and the UFM product page on [nvidia.com/en-us/networking/software/ufm](https://www.nvidia.com/en-us/networking/software/ufm/).
- OpenSM source — [github.com/linux-rdma/opensm](https://github.com/linux-rdma/opensm).
- NVIDIA NetQ — [docs.nvidia.com/networking-ethernet-software/cumulus-netq](https://docs.nvidia.com/networking-ethernet-software/cumulus-netq/). Expected-state diff tooling.

## Optics, cabling, and the physical layer (Chapter 6)

- IEEE 802.3 Ethernet standards — [ieee802.org/3](https://www.ieee802.org/3/). Especially 802.3bs (400G), 802.3df (800G), 802.3dj (future 1.6T).
- IBTA specifications — [infinibandta.org](https://www.infinibandta.org/). NDR 400G, XDR 800G link specs.
- OSFP MSA — [osfpmsa.org](https://osfpmsa.org/). Spec for the OSFP form factor.
- QSFP-DD MSA — [qsfp-dd.com](https://www.qsfp-dd.com/). Spec for the QSFP-DD form factor.
- NVIDIA LinkX cables and transceivers — [nvidia.com/en-us/networking/interconnect](https://www.nvidia.com/en-us/networking/interconnect/). NVIDIA-branded SKUs.
- LPO industry consortium pages — vendor press releases from NVIDIA, Broadcom, and others on 800G LPO interop; see linked announcements from the industry publications below.
- Optical Connections — [opticalconnectionsnews.com](https://opticalconnectionsnews.com/). Industry news with occasional explainers on new optics generations.
- Lightwave Online — [lightwaveonline.com](https://www.lightwaveonline.com/). Industry publication.
- *Fiber Optic Reference Guide* (Hayes / Rosenberg, print book editions) — for cable-loss budget basics, bend-radius physics, splice losses. No single canonical web URL; find current editions on publisher sites.

## Routing, congestion, and collective interaction (cross-module)

- `mod-103-infiniband-fabric-engineering/` — the IB side of the fabric (subnet manager, SHARP, pkeys).
- `mod-104-rocev2-and-lossless-ethernet-fabric/` — the Ethernet / RoCE alternative; Spectrum-X runs here.
- `mod-105-collective-communication-engineering/` — NCCL's topology-aware algorithm selection; PXN; `topo.xml`.
- `mod-107-congestion-control-and-routing/` — adaptive routing, ECMP, DragonFly+ routing specifics.
- `mod-108-storage-fabric-for-ai/` — the separate storage fabric, usually 2:1 oversubscribed.
- `mod-109-fabric-observability-and-telemetry/` — NetQ / UFM / counters / dashboards.
- `mod-110-fabric-security-and-multi-tenant-isolation/` — tenant isolation that interacts with rail boundaries.
- `mod-111-scheduler-and-platform-integration/` — scheduler placement policies that benefit from rail / pod awareness.
- `mod-112-qualification-benchmarks-and-incident-response/` — bring-up and operational-health.
- `mod-113-cross-functional-program-and-vendor-engagement/` — vendor engagement for custom pod designs or new SKUs.

## Peer-role resources

- `ai-infra-ai-infra-architect-learning` (hypothetical path for the level-40 architect) — the peer role whose boundary Chapter 7 names. Covers multi-SuperPOD, multi-region, vendor-catalogue topics that sit above this module.
- `ai-infra-ai-infra-sre-learning` — the peer who operates the fabric you deliver.
- `ai-infra-training-pipeline-engineer-learning` — the peer who uses the collective layer on the fabric.

## Conference proceedings worth skimming

- **SIGCOMM** (annual) — data-centre networking papers; Jupiter, Snap, more.
- **NSDI** (annual) — Aquila, Snap, data-plane systems research.
- **ISCA** / **HPCA** — interconnect research including Dragonfly, Slingshot derivatives.
- **SC** (Supercomputing) — fabric analysis papers including the Slingshot in-depth analysis.
- **HotNets** (annual) — early-stage ideas, OCS directions.
- **HiPINEB** (SC workshop) — DragonFly+ origin.
- **OCP Global Summit** — Meta, hyperscaler disclosures on AI networking.

## Reading-order recommendation

If you only have three hours for the whole module:

1. Chapter 1 (parameter derivation) — end-to-end.
2. Chapter 2 (rail-optimised) — end-to-end.
3. Chapter 3 (scaling units) — section on "reading a reference architecture".
4. Attempt Exercise 01 (parameter derivation).

If you have the full 14 hours this module budgets:

1. Chapters 1 → 2 → 3, then Exercise 01, 02.
2. Chapter 4, Exercise 03.
3. Chapter 5, Exercise 04.
4. Chapter 6, Exercise 05.
5. Chapter 7 last — it reframes the module as a role boundary with the level-40 architect.

## When to depart from the reading order

- **If you're on-call during this learning sprint**: Chapter 2 and Chapter 5 give you the most direct operational payoff. Rail-alignment thinking plus the digital-twin workflow.
- **If you're writing a procurement doc this week**: Chapter 6 (optics / cabling / BOM) and Exercise 05. The optics BOM lives on a tighter deadline than everything else.
- **If you're evaluating a HPE Cray EX proposal**: Chapter 4, with the Slingshot references. Then Chapter 1 for the fat-tree math to compare.
- **If you're thinking about the career path**: Chapter 7 first. The level-40 boundary is where the "what's next" decisions live.
