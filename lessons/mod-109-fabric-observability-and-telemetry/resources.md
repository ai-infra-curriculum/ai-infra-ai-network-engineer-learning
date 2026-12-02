# Resources — mod-109-fabric-observability-and-telemetry

Primary references for the chapters and exercises in this module. Standards first; vendor documentation for the operational detail; research + operational papers where they are the authoritative account. Ordering follows the chapter flow where it can.

## Standards — counter definitions and transports

### Counter definitions

- IBTA, *InfiniBand Architecture Specification, Volume 1, Release 1.5*, Chapter 16 "Performance Management" — [infinibandta.org/ibta-specifications-download](https://www.infinibandta.org/ibta-specifications-download/). Canonical IB performance-counter definitions (`PortCounters`, extended counters, `PortSamplesControl`).
- IEEE 802.3-2022, Clause 30 "Management" — [standards.ieee.org/standard/802_3-2022](https://standards.ieee.org/standard/802_3-2022.html). Ethernet management counters; the authoritative source for interface counter semantics and FEC counters at 100 / 200 / 400 / 800 Gb/s.
- IEEE 802.1Q-2022 (DCB) — [standards.ieee.org/standard/802_1Q-2022](https://standards.ieee.org/standard/802_1Q-2022.html). Includes PFC (ex 802.1Qbb), ETS (ex 802.1Qaz), and the per-priority pause-duration counter definitions.
- IETF RFC 3168, *The Addition of Explicit Congestion Notification (ECN) to IP* — [rfc-editor.org/rfc/rfc3168](https://www.rfc-editor.org/rfc/rfc3168).
- IETF RFC 7567, *IETF Recommendations Regarding Active Queue Management* — [rfc-editor.org/rfc/rfc7567](https://www.rfc-editor.org/rfc/rfc7567).

### Streaming-telemetry transports

- OpenConfig project home — [openconfig.net](https://www.openconfig.net/).
- OpenConfig public models repo — [github.com/openconfig/public](https://github.com/openconfig/public). Pin to a release tag in production deployments.
- gNMI specification — [github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-specification.md](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-specification.md).
- gRPC project — [grpc.io](https://grpc.io/). Underlying transport for gNMI.
- IETF RFC 6020, *YANG - A Data Modeling Language for NETCONF* — [rfc-editor.org/rfc/rfc6020](https://www.rfc-editor.org/rfc/rfc6020). The schema language under OpenConfig.
- IETF RFC 7950, *The YANG 1.1 Data Modeling Language* — [rfc-editor.org/rfc/rfc7950](https://www.rfc-editor.org/rfc/rfc7950).
- IETF RFC 8040, *RESTCONF Protocol* — [rfc-editor.org/rfc/rfc8040](https://www.rfc-editor.org/rfc/rfc8040). HTTP sibling of gNMI; less used in production AI fabrics.
- `gnmic` CLI documentation — [docs.openconfig.net/projects/gnmic](https://docs.openconfig.net/projects/gnmic/).

### Flow telemetry (Chapter 5 + Exercise 4)

- IETF RFC 3176, *InMon's sFlow: Method for Monitoring Traffic in Switched and Routed Networks* — [rfc-editor.org/rfc/rfc3176](https://www.rfc-editor.org/rfc/rfc3176).
- sFlow v5 specification — [sflow.org/sflow_version_5.txt](https://sflow.org/sflow_version_5.txt).
- IETF RFC 7011, *Specification of the IP Flow Information Export (IPFIX) Protocol* — [rfc-editor.org/rfc/rfc7011](https://www.rfc-editor.org/rfc/rfc7011).
- IETF RFC 7012, *Information Model for IP Flow Information Export (IPFIX)* — [rfc-editor.org/rfc/rfc7012](https://www.rfc-editor.org/rfc/rfc7012).
- IETF RFC 3954, *Cisco Systems NetFlow Services Export Version 9* — [rfc-editor.org/rfc/rfc3954](https://www.rfc-editor.org/rfc/rfc3954).
- P4.org Applications Working Group, *In-band Network Telemetry (INT) Dataplane Specification, Version 2.1* — [p4.org/p4-spec](https://p4.org/p4-spec/docs/INT_v2_1.pdf). Primary reference for Exercise 4.
- P4-16 Language Specification — [p4.org/p4-spec/docs/P4-16-v1.2.4-spec.html](https://p4.org/p4-spec/docs/P4-16-v1.2.4-spec.html).

## NVIDIA UFM (Chapter 3 + Exercise 2)

- NVIDIA UFM Enterprise User Manual — [docs.nvidia.com/networking/display/ufmenterpriseumlatest](https://docs.nvidia.com/networking/display/ufmenterpriseumlatest/).
- NVIDIA UFM Telemetry Developer Guide — [docs.nvidia.com/networking/category/ufmtelemetry](https://docs.nvidia.com/networking/category/ufmtelemetry).
- `Mellanox/ufm_sdk_3.0` on GitHub — plugin and SDK reference — [github.com/Mellanox/ufm_sdk_3.0](https://github.com/Mellanox/ufm_sdk_3.0).
- NVIDIA MLNX_OFED User Manual — [docs.nvidia.com/networking/display/mlnxofedv](https://docs.nvidia.com/networking/display/mlnxofedv).
- NVIDIA `mlxlink` reference — part of MLNX_OFED / DOCA; "mlxlink" section in the above.
- NVIDIA Quantum / Quantum-2 / Quantum-X switch documentation — [docs.nvidia.com/networking](https://docs.nvidia.com/networking/) (search by product).

## NVIDIA NetQ, Cumulus, SONiC (Chapter 3 + Exercise 2)

- NVIDIA NetQ User Guide — [docs.nvidia.com/networking-ethernet-software/cumulus-netq](https://docs.nvidia.com/networking-ethernet-software/cumulus-netq/).
- NVIDIA Cumulus Linux documentation — [docs.nvidia.com/networking-ethernet-software/cumulus-linux](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/).
- NVIDIA "What Just Happened" (WJH) telemetry — [docs.nvidia.com/networking-ethernet-software/cumulus-linux/Monitoring-and-Troubleshooting/What-Just-Happened](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/Monitoring-and-Troubleshooting/What-Just-Happened/).
- SONiC community wiki — [github.com/sonic-net/SONiC/wiki](https://github.com/sonic-net/SONiC/wiki).
- SONiC gNMI gateway (`sonic-gnmi`) — [github.com/sonic-net/sonic-gnmi](https://github.com/sonic-net/sonic-gnmi).

## NVIDIA DOCA Telemetry (Chapter 3)

- NVIDIA DOCA SDK documentation — [docs.nvidia.com/doca](https://docs.nvidia.com/doca/).
- DOCA Telemetry Service (DTS) — [docs.nvidia.com/doca/sdk/doca-telemetry-service](https://docs.nvidia.com/doca/sdk/doca-telemetry-service/).
- NVIDIA BlueField programming documentation — [docs.nvidia.com/doca/sdk/doca-programming-guide](https://docs.nvidia.com/doca/sdk/doca-programming-guide/).

## Prometheus, Grafana, and hosts (Chapter 4 + Exercises 2–5)

- Prometheus documentation — [prometheus.io/docs](https://prometheus.io/docs/).
- `node_exporter` — [github.com/prometheus/node_exporter](https://github.com/prometheus/node_exporter).
- Grafana documentation — [grafana.com/docs/grafana](https://grafana.com/docs/grafana/).
- Prometheus remote-write specification — [prometheus.io/docs/concepts/remote_write_spec](https://prometheus.io/docs/concepts/remote_write_spec/).
- Grafana Mimir / Cortex / Thanos — multi-pod aggregation options:
  - Grafana Mimir — [grafana.com/docs/mimir](https://grafana.com/docs/mimir/).
  - Thanos — [thanos.io](https://thanos.io/).

## NVIDIA DCGM and GPU observability (Chapter 4)

- NVIDIA DCGM documentation — [docs.nvidia.com/datacenter/dcgm](https://docs.nvidia.com/datacenter/dcgm/).
- DCGM Field IDs reference — [docs.nvidia.com/datacenter/dcgm/latest/dcgm-api/dcgm-api-field-ids.html](https://docs.nvidia.com/datacenter/dcgm/latest/dcgm-api/dcgm-api-field-ids.html).
- `dcgm-exporter` on GitHub — [github.com/NVIDIA/dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter).
- NVIDIA DGX H100 Service Manual — fabric-counter troubleshooting hooks — [docs.nvidia.com/dgx](https://docs.nvidia.com/dgx/).

## NCCL — the end-to-end signal (Chapter 2 Family 5 + Chapter 6)

- NCCL repository and documentation — [github.com/NVIDIA/nccl](https://github.com/NVIDIA/nccl).
- NCCL Developer Guide — [docs.nvidia.com/deeplearning/nccl](https://docs.nvidia.com/deeplearning/nccl/).
- NCCL profiler plugin — `ext-profiler/` in the NCCL repo.
- PyTorch distributed documentation, including flight-recorder (`TORCH_NCCL_DUMP_ON_TIMEOUT`) — [pytorch.org/docs/stable/distributed.html](https://pytorch.org/docs/stable/distributed.html).
- NCCL-tests — [github.com/NVIDIA/nccl-tests](https://github.com/NVIDIA/nccl-tests). The source of the `all_reduce_perf` numbers used for NCCL tail-latency baselines.

## SRE methodology (Chapter 7)

- Google SRE Book, Chapter 4 "Service Level Objectives" — [sre.google/sre-book/service-level-objectives](https://sre.google/sre-book/service-level-objectives/).
- Google SRE Workbook, Chapter 2 "Implementing SLOs" — [sre.google/workbook/implementing-slos](https://sre.google/workbook/implementing-slos/).
- Google SRE Workbook, Chapter 5 "Alerting on SLOs" — [sre.google/workbook/alerting-on-slos](https://sre.google/workbook/alerting-on-slos/).
- Google SRE Book, Chapter 12 "Effective Troubleshooting" — [sre.google/sre-book/effective-troubleshooting](https://sre.google/sre-book/effective-troubleshooting/).
- OpenSLO specification — [github.com/OpenSLO/OpenSLO](https://github.com/OpenSLO/OpenSLO).
- Sloth (OpenSLO → Prometheus rules generator) — [github.com/slok/sloth](https://github.com/slok/sloth).

## Operational papers and vendor whitepapers

- Guo, Li, Dang, Lin, Eran, Liron, Padhye, Raindel, Yahia, Zhang, *"RDMA over Commodity Ethernet at Scale,"* SIGCOMM 2016 — [doi.org/10.1145/2934872.2934908](https://doi.org/10.1145/2934872.2934908). The operational lessons that informed the PFC / ECN counter semantics this module alarms on.
- Meta Engineering, *"Building Meta's GenAI Infrastructure,"* March 2024 — [engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/](https://engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/).
- Meta SIGCOMM 2024 AI RoCE paper — follow current citations; `mod-104` Chapter 5 is the module that reads this paper in depth.
- NVIDIA Spectrum-X white papers — [nvidia.com/en-us/networking/spectrum-x](https://www.nvidia.com/en-us/networking/spectrum-x/). The in-fabric CC + telemetry endpoints.
- NVIDIA DGX SuperPOD Reference Architecture — [docs.nvidia.com/dgx-superpod](https://docs.nvidia.com/dgx-superpod/).
- Intel Tofino / P4 reference — [intel.com/content/www/us/en/products/network-io/programmable-ethernet-switch.html](https://www.intel.com/content/www/us/en/products/network-io/programmable-ethernet-switch.html).

## Open-source tooling frequently paired with the pipelines

- `gnmic` — vendor-neutral gNMI client with Prometheus output — [docs.openconfig.net/projects/gnmic](https://docs.openconfig.net/projects/gnmic/).
- `pmacct` suite (`pmacctd`, `sfacctd`, `nfacctd`) — sFlow/IPFIX collector — [pmacct.net](http://www.pmacct.net/).
- `goflow2` — alternate sFlow/IPFIX/NetFlow collector in Go — [github.com/netsampler/goflow2](https://github.com/netsampler/goflow2).
- ClickHouse — high-cardinality flow / INT store — [clickhouse.com/docs](https://clickhouse.com/docs/).
- Victoria Metrics — Prometheus-compatible TSDB with lower cardinality cost — [docs.victoriametrics.com](https://docs.victoriametrics.com/).
- Fluent Bit — structured telemetry pipeline — [docs.fluentbit.io](https://docs.fluentbit.io/manual/).

## Related modules (where the catalogue's labels and sources come from)

- `mod-101-ai-cluster-network-position-and-fundamentals` — the five-fabric model; labels `role` and `switch_role`.
- `mod-103-infiniband-fabric-engineering` — IB PortCounters and UFM substrate.
- `mod-104-rocev2-and-lossless-ethernet-fabric` — RoCE verbs counters and DCB fields.
- `mod-105-collective-communication-engineering` — NCCL internals, the Family 5 signal source.
- `mod-106-topology-and-rail-engineering` — the `rail` label; the topology artefact that joins SLIs to physical structure.
- `mod-107-congestion-control-and-routing` — PFC / ECN / DCQCN / AR counters; the TC-class policy the catalogue segments on.
- `mod-108-storage-fabric-for-ai` — TC1 storage class SLIs; GDS-side and parallel-FS client SLIs.
- `mod-110-fabric-security-and-multi-tenant-isolation` — tenant isolation of the telemetry pipeline itself; MACsec / IPsec for telemetry.
- `mod-111-scheduler-and-platform-integration` — scheduler-side rank-to-host mapping; the join key for Chapter 6 Step 3.
- `mod-112-qualification-benchmarks-and-incident-response` — burn-in using catalogue SLIs; incident playbooks that invoke the Chapter 6 correlation protocol.

## Conferences and venues worth skimming

- **SIGCOMM / NSDI / OSDI / SOSP** — the operational data-center papers (RDMA at scale, AI RoCE, flow telemetry) come from here.
- **OCP Global Summit** — hyperscaler disclosures on AI telemetry pipelines, switch vendor roadmaps.
- **SRECon (Americas and EMEA)** — SRE practice; the SLI/SLO-methodology talks that Chapter 7's boundary rests on.
- **ONF Connect** — INT and P4 production case studies.
- **Linux Plumbers / Netdev** — kernel-side NIC driver and `ethtool` extensions, `rdma-core` work.

## Reading-order recommendation

If you only have three hours:

1. Chapter 1 (SLI / SLO distinction) — 20 min.
2. Chapter 2 (the catalogue) — 60 min.
3. Chapter 6 (correlation walk) — 40 min.
4. Attempt `exercise-01` (catalogue authoring) — the rest.

If you have the full 12 hours, the sequence in `README.md` applies.

## When to depart from the reading order

- **If an incident this week is a slow collective**: Chapter 6 first, then `exercise-05`. The correlation protocol is the primary artefact that resolves most on-call pages.
- **If you are standing up a new pod's pipeline**: Chapters 3 + 4 first, `exercise-02` and `exercise-03` to build it, Chapter 2 to drive the series contract.
- **If you are writing the SLO spec with your SRE peer**: Chapter 7 + `exercise-01` are the direct inputs.
- **If you are evaluating flow telemetry for the next pod**: Chapter 5 + `exercise-04` are the research + design memo, in that order.
- **If you are onboarding a new engineer**: Chapter 1 + Chapter 2 + `exercise-05` in that order. The correlation drill under supervision is the fastest way to teach the module.
