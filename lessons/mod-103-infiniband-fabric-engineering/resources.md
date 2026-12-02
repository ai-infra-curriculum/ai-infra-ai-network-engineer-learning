# Resources — mod-103-infiniband-fabric-engineering

Primary references for the chapters and exercises in this module. Standards and vendor documentation first; secondary coverage (community wikis, conference papers) where the primary source is unavailable or benefits from an explainer.

## IBTA standards (Chapter 1 and throughout)

- InfiniBand Trade Association — [infinibandta.org](https://www.infinibandta.org/). Publisher of the IB Architecture Specification.
- IBTA specifications download — [infinibandta.org/ibta-specifications-download](https://www.infinibandta.org/ibta-specifications-download/). Volume 1 (architecture), Volume 2 (physical layer), and the RDMA Protocol Verbs Specification. Requires a free sign-up.
- IBTA roadmap — [infinibandta.org/infiniband-roadmap](https://www.infinibandta.org/infiniband-roadmap/). EDR / HDR / NDR / XDR data rates with the authoritative per-lane signalling numbers.

## OFED, rdma-core, verbs API (Chapter 2)

- Linux-RDMA rdma-core — [github.com/linux-rdma/rdma-core](https://github.com/linux-rdma/rdma-core). Upstream userspace verbs library and tooling (`ibv_devinfo`, `ibstat`, `rdma`).
- Linux-RDMA infiniband-diags — [github.com/linux-rdma/infiniband-diags](https://github.com/linux-rdma/infiniband-diags). `ibdiagnet`, `perfquery`, `ibhosts`, `ibswitches`, `ibnetdiscover`, `smpquery`, `saquery`, `ibtracert`.
- Linux-RDMA perftest — [github.com/linux-rdma/perftest](https://github.com/linux-rdma/perftest). `ib_write_bw`, `ib_write_lat`, `ib_read_bw`, `ib_send_bw`, `ib_atomic_lat`, `--use_cuda` GPUDirect variants.
- NVIDIA DOCA SDK — [developer.nvidia.com/networking/doca](https://developer.nvidia.com/networking/doca). The modern NVIDIA networking stack (successor / sibling to MLNX_OFED).
- NVIDIA DOCA-OFED release notes — primary source for the host OS / driver / firmware matrix.
- `rdma-core` man pages — `ibv_devinfo(1)`, `ibstat(8)`, `perfquery(8)`, `ibdiagnet(8)`, `rdma(8)`.

## ConnectX HCAs (Chapter 2)

- NVIDIA ConnectX-7 product page — [nvidia.com/en-us/networking/ethernet/connectx-7](https://www.nvidia.com/en-us/networking/ethernet/connectx-7/). NDR 400 Gb/s HCA.
- NVIDIA ConnectX-8 product brief — [nvidia.com/en-us/networking/connectx-8](https://www.nvidia.com/en-us/networking/connectx-8/). XDR 800 Gb/s HCA.
- NVIDIA ConnectX adapter family — [nvidia.com/en-us/networking/ethernet-adapters](https://www.nvidia.com/en-us/networking/ethernet-adapters/). Generational overview.
- NVIDIA BlueField DPUs — [nvidia.com/en-us/networking/products/data-processing-unit](https://www.nvidia.com/en-us/networking/products/data-processing-unit/). ConnectX + Arm, relevant for tenant-isolation and offload roles.

## Quantum switches (Chapters 3 and 4)

- NVIDIA Quantum-2 switch family — [nvidia.com/en-us/networking/infiniband-switching](https://www.nvidia.com/en-us/networking/infiniband-switching/). NDR 400 Gb/s, SHARPv3 silicon.
- NVIDIA Quantum-X800 — [nvidia.com/en-us/networking/quantum-x800](https://www.nvidia.com/en-us/networking/quantum-x800/). XDR 800 Gb/s, SHARP future generation.
- NVIDIA NDR switch systems product briefs — detailed port counts, adaptive routing capability, SHARP capacity.

## Subnet management — OpenSM (Chapter 3)

- Linux-RDMA OpenSM — [github.com/linux-rdma/opensm](https://github.com/linux-rdma/opensm). Upstream subnet manager; source is the ground truth on knobs and routing-engine behaviour.
- OpenSM release notes — in the `doc/` subdirectory of the source tree; useful for feature-landing dates.
- OpenSM routing engines — the `doc/` subdirectory also contains routing-engine documentation (fat-tree, dfsssp, updn, torus-2QoS, etc.).
- `opensm.conf.in` — authoritative list of every configuration knob, in the source tree.

## Subnet management — UFM (Chapter 3)

- NVIDIA UFM Enterprise documentation — [docs.nvidia.com/networking/display/ufmenterpriseumdocumentationv63](https://docs.nvidia.com/networking/display/ufmenterpriseumdocumentationv63). Current product documentation hub.
- NVIDIA UFM Cyber-AI — [nvidia.com/en-us/networking/infiniband/ufm](https://www.nvidia.com/en-us/networking/infiniband/ufm/). Fabric manager product page.
- UFM REST API reference — published as part of the UFM documentation.
- UFM Telemetry documentation — the sidecar telemetry agent and its export formats.

## SHARP (Chapter 4)

- NVIDIA SHARP documentation — [docs.nvidia.com/networking/display/sharpv340](https://docs.nvidia.com/networking/display/sharpv340). Product docs for the current SHARP release.
- NVIDIA SHARP overview — [nvidia.com/en-us/networking/infiniband/sharp](https://www.nvidia.com/en-us/networking/infiniband/sharp/). Product page with generational scope.
- NVIDIA HPC-X documentation — [docs.nvidia.com/networking/category/hpcx](https://docs.nvidia.com/networking/category/hpcx). The `libsharp_coll` library used by NCCL / Open MPI for SHARP integration.
- NVIDIA NCCL documentation — [docs.nvidia.com/deeplearning/nccl](https://docs.nvidia.com/deeplearning/nccl/). NCCL env-vars for SHARP / CollNet; algorithm selection.
- NVIDIA NCCL — [github.com/NVIDIA/nccl](https://github.com/NVIDIA/nccl). Source; the `collnet/sharp` plugin.
- NVIDIA nccl-tests — [github.com/NVIDIA/nccl-tests](https://github.com/NVIDIA/nccl-tests). Benchmark harness; use `all_reduce_perf` and friends for SHARP gain measurement.

## Multi-tenant isolation (Chapter 5)

- NVIDIA UFM partition / policy documentation — in the UFM enterprise docs under policies and partitions.
- OpenSM `partitions.conf` reference — in OpenSM source `doc/current-routing.txt` and `man opensm.conf`.
- NVIDIA ConnectX programming reference — covers the pKey enforcement model at the HCA level.
- Linux kernel documentation — InfiniBand sysfs — [docs.kernel.org/infiniband](https://docs.kernel.org/infiniband/) for `/sys/class/infiniband/*/ports/*/pkeys/*`.

## Diagnostics (Chapter 6)

- NVIDIA MFT (Mellanox Firmware Tools) user manual — [docs.nvidia.com/networking/display/mftv472](https://docs.nvidia.com/networking/display/mftv472). `mst`, `flint`, `mlxconfig`, `mlxlink`.
- NVIDIA Networking troubleshooting documentation — part of the DOCA-OFED documentation.
- `perfquery(8)`, `ibdiagnet(8)`, `ibtracert(8)`, `mlxlink(1)` man pages — authoritative on flags and output format.
- NVIDIA MLNX-OS / Cumulus Linux switch-side documentation — the switch CLI counterpart to the host-side tooling.

## Boundary with `ai-infra-sre` (Chapter 7)

- Google SRE book — [sre.google/sre-book/table-of-contents](https://sre.google/sre-book/table-of-contents/). Reference on SLO/SLI definitions and incident command used industry-wide.
- Google SRE Workbook — [sre.google/workbook/table-of-contents](https://sre.google/workbook/table-of-contents/). Postmortem process and runbook patterns.
- AWS Well-Architected — Reliability pillar — [aws.amazon.com/architecture/well-architected](https://aws.amazon.com/architecture/well-architected/). Industry-standard framing for change management and operational excellence.

## Simulation / lab (Exercises throughout)

- Linux-RDMA ibsim — [github.com/linux-rdma/ibsim](https://github.com/linux-rdma/ibsim). Simulated IB fabric for driving OpenSM without real switches.
- `ibsimutils` — bundled with `infiniband-diags` in most distributions; builds simulated topology files for ibsim.

## Related protocol specs

- IEEE 802.3 Ethernet (primary cross-reference for `mod-104` RoCEv2) — [ieee802.org/3](https://www.ieee802.org/3/).
- PCI-SIG PCIe specifications — [pcisig.com/specifications](https://pcisig.com/specifications/). Relevant to the HCA ↔ host path in Chapter 2.

## Academic / research references

- Domke et al., *"Routing on the Dependency Graph: A New Approach to Deadlock-Free High-Performance Routing,"* HPDC 2016 — [dl.acm.org/doi/10.1145/2063384.2063463](https://dl.acm.org/doi/10.1145/2063384.2063463). Original DFSSSP paper cited by OpenSM.
- Gabriel et al., *"The Open MPI Project"* — EuroMPI, foundational reference for the Open MPI side of IB usage.

## Peer modules in this track

- `mod-102-intra-node-gpu-fabric-nvlink-nvswitch` — the GPU side of the GPUDirect RDMA path that Chapter 2 depends on.
- `mod-104-rocev2-and-lossless-ethernet-fabric` — the Ethernet-side compare-point.
- `mod-105-collective-communication-engineering` — NCCL / RCCL algorithm selection downstream of SHARP.
- `mod-106-topology-and-rail-engineering` — fat-tree sizing that drives routing-engine choice (Chapter 3, Exercise 07).
- `mod-107-congestion-control-and-routing` — adaptive routing at the switch level, on top of the SM's static LFT.
- `mod-108-storage-fabric-for-ai` — SL/VL separation for storage (Chapter 5).
- `mod-109-fabric-observability-and-telemetry` — the SLI catalogue that the diagnostics in Chapter 6 feed.
- `mod-110-fabric-security-and-multi-tenant-isolation` — pKey + MACsec + DPU-level isolation for the full multi-tenant picture.
- `mod-111-scheduler-and-platform-integration` — UFM API integration with Slurm / Kubernetes.
- `mod-112-qualification-benchmarks-and-incident-response` — the baseline that perftest in Chapter 2 and triage in Chapter 6 feed into.

## Peer-role resources

- `ai-infra-sre-learning` — the SRE role this module's Chapter 7 boundary names. Read their incident-command and SLO modules to understand the other side of the chord.

## Reading-order recommendation

If you only have three hours:

1. Skim Chapter 1 (IBTA layering).
2. Read Chapter 2 end-to-end — the data-plane qualification is foundational.
3. Scan the [perftest README](https://github.com/linux-rdma/perftest) and [rdma-core README](https://github.com/linux-rdma/rdma-core).
4. Attempt `exercises/exercise-02-ofed-rdma-core-and-perftest-qualification.md` even in simulation mode.

If you have the full 18 hours this module budgets, read all seven chapters and complete all seven exercises. Suggested sequence: Chapters 1-2 → Exercise 01/02; Chapter 3 → Exercise 03; Chapter 4 → Exercise 04; Chapter 5 → Exercise 05; Chapter 6 → Exercise 06; Chapter 7 last, interleaved with Exercise 06's handoff writing; Exercise 07 at the end as a design-review-style capstone.
