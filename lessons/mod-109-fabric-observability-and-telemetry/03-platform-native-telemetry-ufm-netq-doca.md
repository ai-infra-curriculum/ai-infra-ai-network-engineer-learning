# Platform-Native Telemetry — UFM, NetQ, and DOCA Telemetry Service

Chapter 2's catalogue lives in counters. This chapter is how the counters leave the device. Three NVIDIA platform-native pipelines together cover most of an AI fabric in 2026:

| Pipeline | Fabric it covers | What it reads | What it exports |
|---|---|---|---|
| **UFM** (Unified Fabric Manager) | InfiniBand (Quantum, Quantum-2, Quantum-X / XDR) | Subnet Manager traps, PM counters, SM trap events | REST, gRPC, Prometheus, syslog, SNMP |
| **NetQ** (NVIDIA NetQ) | Cumulus Linux / SONiC on Spectrum (Spectrum-X, Spectrum-4) | Interface counters, BGP state, PFC watchdog, LLDP, host telemetry agent | gRPC (NetQ Fabric API), Prometheus, Kafka export |
| **DOCA Telemetry Service** (DTS) | BlueField DPUs (BlueField-2, -3) and ConnectX host NICs via DOCA | NIC-side hw_counters, host GPU-NIC path, custom providers | Fluent Bit / Kafka / Prometheus exporter / gRPC |

If your fabric is IB-only you run UFM + DTS. If it is Spectrum-X RoCE you run NetQ + DTS. Most production AI fabrics in 2026 run some of each because the storage fabric (`mod-108`) and the compute fabric often differ in substrate.

Primary references:

- NVIDIA UFM Enterprise User Manual — [docs.nvidia.com/networking/display/ufmenterpriseumlatest](https://docs.nvidia.com/networking/display/ufmenterpriseumlatest/).
- NVIDIA UFM Telemetry Developer Guide — [docs.nvidia.com/networking/category/ufmtelemetry](https://docs.nvidia.com/networking/category/ufmtelemetry).
- NVIDIA NetQ User Guide — [docs.nvidia.com/networking-ethernet-software/cumulus-netq](https://docs.nvidia.com/networking-ethernet-software/cumulus-netq/).
- NVIDIA DOCA Telemetry Service documentation — [docs.nvidia.com/doca/sdk/doca-telemetry-service](https://docs.nvidia.com/doca/sdk/doca-telemetry-service/).
- `mellanox/ufm_sdk_3.0` on GitHub — plugin and SDK reference — [github.com/Mellanox/ufm_sdk_3.0](https://github.com/Mellanox/ufm_sdk_3.0).

## UFM — InfiniBand side

### What UFM is

UFM Enterprise is NVIDIA's management + telemetry platform for IB fabrics. It is built around the IB **Subnet Manager** (SM) and the IB **Performance Manager** (PM). The SM owns routing and topology; the PM polls PortCounters via `PortSamplesControl` / `PortCounters` MAD queries on a schedule.

For this module, UFM provides:

- **Periodic counter polling** at configurable intervals (default is 30 s; you want 1 s for the AI-fabric SLI catalogue in Chapter 2). The `UFM Telemetry` subcomponent is specifically designed for high-rate streaming and is separable from the main UFM Enterprise GUI.
- **Trap handling** — `PortRcvErrors`, `PortRcvRemotePhysicalErrors`, `LinkDowned`, etc., arrive as SM traps and become events.
- **SHARP telemetry** — AllReduce acceleration tree completion times, per-tree utilisation.
- **Topology state** — the physical graph (GUID → GUID with lid + lane state), which the correlation chapter (6) joins against.

UFM Telemetry is a standalone container. Deploy it on a management host alongside a Prometheus scraper; it exports in Prometheus text format out of the box. Prior to 2023, UFM Telemetry CSV was the primary format; the Prometheus exporter is now the preferred path.

### The relevant counter families

UFM exposes most of the IB-side SLIs in Chapter 2:

| Catalogue SLI | UFM counter name (as rendered in `/counters` endpoint) |
|---|---|
| 1.1 Link flap | `PortInfoExtended.link_downed_counter`; the `LinkDowned` SM trap |
| 1.2 Symbol error rate | `PortRcvErrors.symbol_error_counter` (extended counter) |
| 1.3 CRC error rate | `PortRcvErrors.link_error_recovery_counter`, `PortRcvErrors.port_rcv_errors` |
| 1.4 FEC | `PortExtendedPortCounters.rs_fec_corrected` / `..._uncorrectable` on Quantum / Quantum-2 |
| 2.1 PFC pause / VL pause | `PortXmitWait` per-VL; `PortExtendedPortCounters.port_xmit_wait` |
| 2.2 ECN / BECN | `PortRcvCongestionsNotification`; `cc_marked_packets` (Quantum-2 and later) |
| 3.1 PortRcvDiscards / PortXmitDiscards | Directly named; `PortCounters.port_rcv_discards`, `PortCounters.port_xmit_discards` |
| 4.1 AR reroute | `AR_rerouting_counter` (where exposed) |

The authoritative list is UFM Enterprise User Manual, "Performance Counters" — the exact rendering depends on UFM version.

### The three deployment shapes

1. **UFM Enterprise integrated.** Single VM / container running SM + telemetry + GUI. Usual choice for ≤2048 nodes.
2. **UFM Telemetry standalone.** The telemetry collector runs separately from the SM; the SM is on another host (or distributed). This is the shape for high-rate SLI streaming into Prometheus.
3. **UFM HA pair.** Two managers, one active, state replicated. Required for any production fabric; the SM is a single point of failure for the IB routing table.

### Example — scraping UFM Telemetry into Prometheus

UFM Telemetry provides an HTTP endpoint that emits Prometheus text. A typical Prometheus job:

```yaml
scrape_configs:
  - job_name: ufm-telemetry
    scrape_interval: 10s
    metrics_path: /metrics
    static_configs:
      - targets: ['ufm-telemetry-01.example.com:9001']
    relabel_configs:
      - source_labels: [__name__]
        regex: 'ib_(.*)'
        action: keep
```

The exported series have names like `ib_port_xmit_wait_total`, `ib_port_rcv_errors_total`, `ib_link_downed_total`. Each has labels for `switch_guid`, `switch_name`, `port`, and (for VL-separated counters) `vl`.

### The limits of UFM

- UFM is NVIDIA / IB-specific. If your fabric is heterogeneous (IB for compute, Ethernet for storage), UFM only covers the IB half.
- SM load scales with fabric size. Polling intervals below 1 s on large fabrics (10k+ nodes) can impact SM responsiveness; validate in staging before rolling out.
- UFM Telemetry is distinct from the UFM Enterprise GUI; the GUI's "dashboards" are a human UX and are not the right export path for a programmatic SLI pipeline. Use the telemetry container.

## NetQ — Cumulus and Spectrum-X side

### What NetQ is

NetQ is NVIDIA's fabric-validation and telemetry platform for Ethernet switches running Cumulus Linux or SONiC, including Spectrum-X deployments. It consists of:

- **`netq-agent` on each switch** — collects state (interface counters, LLDP, BGP, PFC, ECMP, buffer stats), formats into Protobuf, pushes to the NetQ server over gRPC.
- **NetQ server** (`netq-server`) — accepts the stream, stores in a time-series DB (originally InfluxDB; recent NetQ 4.x versions use the NetQ Fabric API internal store), serves the Fabric API.
- **`netq` CLI** — the operator interface.
- **GUI** — browser dashboard, backed by the Fabric API.
- **Export** — Prometheus remote-write, Kafka export, webhook integrations for alerting.

For this module, the per-switch agent exports Chapter 2's Ethernet SLIs with correct per-priority disaggregation.

### What NetQ gives you that raw `ethtool` does not

Running `ethtool -S` on every switch and shipping to Prometheus works. NetQ adds:

- **Correlation at the fabric layer** — "what changed on the whole fabric in the last 5 minutes" is a single query. Useful for Chapter 6.
- **PFC watchdog unified** — NetQ normalises Cumulus `nv show qos pfc-watchdog` and SONiC `show pfcwdstats` behind one event stream. Vendor rename-churn stops being your problem.
- **What-just-changed events** — route additions, BGP flaps, interface state transitions as structured events rather than raw counter deltas.
- **Validation checks** — NetQ runs standing "fabric is healthy" checks (BGP neighbours expected, MTU consistent across ECMP group, LLDP topology matches intended) whose results become their own SLIs.

### The relevant NetQ-side SLIs

| Catalogue SLI | NetQ source |
|---|---|
| 1.1 Link flap | Interface state-change event stream |
| 1.3 CRC error rate | Interface counter `rx_crc_errors`, exported as `netq_intf_rx_crc_errors_total` |
| 1.4 FEC | Interface counter stream (Cumulus / SONiC agent reads FEC counters via `mlxlink` or the SAI API) |
| 2.1 PFC pause duration | PFC counter stream, `netq_pfc_prio_pause_duration_ns{prio}` per port |
| 2.2 ECN mark rate | QoS counter stream, `netq_wred_marked_total{prio}` per port |
| 2.4 PFC watchdog storm | Discrete event in the alert stream; raises an incident |
| 3.1 Rx/TxDiscards | Per-priority discard counters |
| 4.1 AR reroute (Spectrum-X) | Spectrum AR counter stream |
| 4.2 Congested-queue events | Buffer-occupancy watermark counter |

### A scraping setup

NetQ exports metrics through its remote-write / webhook interface. A typical path is NetQ server → Kafka → Prometheus remote-write adapter, or NetQ → direct Prometheus remote-write.

```bash
# Enable the remote-write exporter in NetQ (indicative; consult current docs)
sudo netq config add remote-write url http://prometheus:9090/api/v1/write
sudo netq config apply remote-write
```

With the remote-write enabled, Chapter 4's single-schema Prometheus layer sees NetQ-sourced counters alongside UFM-sourced ones.

### The limits of NetQ

- NetQ is specifically for Cumulus Linux / SONiC on NVIDIA silicon. For a mixed-vendor Ethernet fabric (Arista EOS, Cisco NX-OS), it is not the right pipeline; use gNMI with OpenConfig (Chapter 4) across all vendors.
- The NetQ Fabric API changes between major versions; code against a version-pinned API server.
- NetQ's built-in alerting is reasonable for small fabrics but is not a substitute for a production alertmanager — treat NetQ as the *source*, not the alerting engine, for large deployments.

## DOCA Telemetry Service (DTS) — the host/NIC side

### What DTS is

DOCA Telemetry Service (DTS) is a lightweight, pluggable telemetry agent that runs on BlueField DPUs or on x86 hosts with ConnectX NICs via the DOCA runtime. It is designed to:

- **Collect from local providers** — NIC hw_counters, OVS flows, DPDK stats, custom IPC endpoints.
- **Aggregate / tag** with host / NIC identity, PCIe BDF, cluster labels.
- **Export** via Fluent Bit (to Fluent Bit / Fluentd pipelines), Prometheus exporter, gRPC to an upstream collector, or directly to Kafka.

For this module, DTS is the host-side pipeline that covers Family 6 (host NIC + GPU-facing fabric SLIs) and the NIC-side parts of Family 2 (CNP generation + handling, which are NIC counters, not switch counters).

### Why not just node_exporter + a text_collector?

You can scrape `/sys/class/infiniband/mlx5_X/ports/1/hw_counters/*` with `node_exporter`'s `textfile` collector and get the same NIC counters. Two reasons DTS is worth the extra moving part on production hosts:

1. **BlueField hosts don't easily run full node_exporter in the ARM datapath**; DTS is already DOCA-native and does not require reserving host cores.
2. **DTS has provider plugins** for RDMA-CM stats, DOCA Flow, NVMe-oF initiator counters, and the full ConnectX-7 / -8 extended counter surface, maintained by NVIDIA. The textfile collector approach is a running maintenance burden.

For a pure x86-GPU-host fleet with no BlueField offload, node_exporter + `mlxlink` textfile collection (Chapter 4) is a reasonable cheaper substitute.

### The relevant DTS providers

| Provider | What it exposes |
|---|---|
| `mlx5_port_counters` | Host NIC `rx/tx` byte/packet counters per-port |
| `mlx5_hw_counters` | RoCE-side: `np_cnp_sent`, `rp_cnp_handled`, `rx_atomic_requests`, `req/resp_cqe_error` |
| `mlx5_rdma_counters` | Extended RDMA accounting; QP-state transitions |
| `mlx5_steering_counters` | Flow-steering hits / misses; `rx_vport_rdma_steering_drops` |
| Custom provider | Operator-defined; e.g. a `cuFile` BW counter from `/proc/driver/nvidia-fs` |

The output is published as structured messages on Fluent Bit tags or as Prometheus exposition.

### A minimal DTS → Prometheus wiring

A sketch of the DTS config that drops mlx5 counters into a local file sink + a Prometheus exporter:

```json
{
  "providers": [
    {"name": "mlx5_hw_counters", "sample_interval_ms": 1000},
    {"name": "mlx5_port_counters", "sample_interval_ms": 1000}
  ],
  "exporters": [
    {"name": "prom_exporter", "listen": "0.0.0.0:9101"},
    {"name": "fluent_bit_tcp", "host": "logagg", "port": 24224}
  ]
}
```

Prometheus then scrapes `host:9101/metrics` and sees series like `dts_mlx5_hw_np_cnp_sent{nic="mlx5_0",host="dgx-07",port="1"}`.

### The limits of DTS

- DTS is NVIDIA-specific. For a non-ConnectX fabric NIC (AWS EFA, Broadcom Thor2, Intel IPU) the equivalent is the vendor's own pipeline; the catalogue in Chapter 2 is still valid, but the collector is different.
- DTS runs best on BlueField; on ARM BlueField, make sure CPU core affinity avoids the DPU datapath.
- Some newer providers lag the NIC firmware release. Always cross-reference the DTS release notes with the MLNX_OFED or DOCA version.

## Stitching the three together

### Deployment pattern — one AI pod

```
┌───────────────────────────────────────────────────────┐
│             AI pod (one cluster, mixed fabric)        │
│                                                       │
│   IB compute fabric ──► UFM Telemetry ─────┐          │
│                                            │          │
│   Spectrum-X RoCE ────► NetQ Agent ────► NetQ Server  │
│                                            │          │
│   Each DGX host ──────► DTS ──────────────┘          │
│                                                       │
│                         ┌─────────────────┐           │
│                         │   Prometheus    │ (single schema)
│                         └────────┬────────┘           │
│                                  │                    │
│                         ┌────────▼────────┐           │
│                         │   Grafana       │           │
│                         └─────────────────┘           │
└───────────────────────────────────────────────────────┘
```

Chapter 4 is what makes "Prometheus single schema" true — the gNMI / OpenConfig layer and the Prometheus labelling that normalises UFM's `switch_name` to NetQ's `hostname` to DTS's `host` so one dashboard query can select "all switches on rail 2."

### The naming convention

A convention worth adopting up front:

- Every series has labels `rail`, `pod`, `role` (compute / storage / mgmt), `switch_role` (leaf / spine), and `priority` (prio0–prio7) where applicable.
- UFM counters are re-exposed as `fabric_{counter_name}` after normalisation.
- NetQ counters are re-exposed as `fabric_{counter_name}`.
- DTS counters are re-exposed as `host_{counter_name}`.

With that convention the correlation queries in Chapter 6 become `fabric_pfc_pause_duration_ns{prio="3",rail=~"2"}` joined on `host_cnp_sent{rail="2"}`, and the Grafana panel is a stable artefact.

## The three pipeline-build anti-patterns

1. **Ship raw counters, no labels.** The Prometheus time series `rx_crc_errors{instance="192.168.42.17:9100"}` is useless to the on-call rotation. Labels must include human-meaningful `switch_name`, `port`, `priority`, and the derived `rail`.

2. **Multiple pipelines, no shared schema.** UFM to one Grafana, NetQ to another, DTS exported to Elastic. Each pipeline works; no cross-layer query can be written. This is the scenario Chapter 1 named as "silent telemetry gap." Fix: single Prometheus + single Grafana, with the pipelines fanning in.

3. **Poll everything at 30 s.** `Default` sampling intervals are often 10–60 s, which is fine for billing counters and useless for sub-second PFC storms. Set the telemetry sample interval to match what the SLI wants: 1 s for pause / CNP / queue depth; 10 s for link state / FEC trend.

## Summary

- **UFM Telemetry** is the IB-side pipeline. Scrapes the SM / PM counters at configurable rates (set to 1 s for Chapter 2's SLIs), exports in Prometheus text, covers Families 1–4 on IB.
- **NetQ** is the Cumulus / Spectrum-X side. Agent-on-switch + central server + Prometheus remote-write; covers Families 1–4 on Ethernet with per-priority disaggregation and PFC-watchdog events.
- **DOCA Telemetry Service (DTS)** is the host / NIC side. Covers Family 6 (host-side NIC) and the NIC half of Family 2 (CNP generation/handling). Preferred on BlueField; optional on pure x86 hosts where `node_exporter` + text collectors can substitute.
- **All three fan into one Prometheus** with one labelling convention (`rail`, `pod`, `role`, `switch_role`, `priority`, `port`, `host`). Chapter 4 is the vendor-neutral layer that makes this true.
- **Avoid:** label-less series; multiple pipelines with no shared schema; default-rate (30 s) polling for sub-second SLIs.

Chapter 4 is the vendor-neutral layer underneath — gNMI/OpenConfig for the switch side, Prometheus + node_exporter + `mlxlink` + `dcgm-exporter` for the host side.
