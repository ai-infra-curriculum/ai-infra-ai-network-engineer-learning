# Vendor-Neutral Streaming — gNMI, OpenConfig, Prometheus, DCGM, and mlxlink

Chapter 3 is the vendor-platform side of the pipeline. This chapter is the open side — the vendor-neutral telemetry that stitches a heterogeneous fabric (Spectrum + Arista + Cisco + Juniper on the Ethernet side; mixed-vendor NICs on the host side) into one schema. Four moving parts:

- **gNMI + OpenConfig** — the switch / router streaming interface and the schema it speaks.
- **Prometheus + node_exporter** — the OS-side counter pipeline on hosts.
- **`mlxlink` (and vendor equivalents)** — the per-NIC per-lane diagnostic that is the ground truth for Family 1 SLIs (link integrity).
- **DCGM + `dcgm-exporter`** — the GPU-side pipeline that closes Family 6.

Together with Chapter 3's platform-native pipelines, these cover every SLI in Chapter 2 with a defensible counter path.

Primary references:

- OpenConfig project — [openconfig.net](https://www.openconfig.net/). Models repository: [github.com/openconfig/public](https://github.com/openconfig/public).
- gNMI specification — [github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-specification.md](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-specification.md).
- `gnmic` CLI — [docs.openconfig.net/projects/gnmic](https://docs.openconfig.net/projects/gnmic/).
- IETF RFC 6020, *YANG - A Data Modeling Language for the Network Configuration Protocol (NETCONF)* — [rfc-editor.org/rfc/rfc6020](https://www.rfc-editor.org/rfc/rfc6020).
- Prometheus documentation — [prometheus.io/docs](https://prometheus.io/docs/).
- `node_exporter` — [github.com/prometheus/node_exporter](https://github.com/prometheus/node_exporter).
- NVIDIA DCGM documentation — [docs.nvidia.com/datacenter/dcgm](https://docs.nvidia.com/datacenter/dcgm/latest/).
- `dcgm-exporter` — [github.com/NVIDIA/dcgm-exporter](https://github.com/NVIDIA/dcgm-exporter).
- NVIDIA `mlxlink` reference — [docs.nvidia.com/networking/display/mlnxofedv](https://docs.nvidia.com/networking/display/mlnxofedv/) (search "mlxlink").

## gNMI and OpenConfig — the switch streaming interface

### What it is

OpenConfig is a vendor-neutral set of YANG models (RFC 6020) describing interface counters, BGP state, QoS, LLDP, system state, and dozens of other objects. gNMI is the gRPC-based transport over which a client subscribes to those models. Every modern switch vendor — Arista EOS, Cisco NX-OS, Juniper Junos, NVIDIA Cumulus and SONiC — exposes gNMI with at least a subset of the OpenConfig models.

A working mental model:

- **YANG model** = the *schema*. `openconfig-interfaces.yang`, `openconfig-qos.yang`, `openconfig-platform.yang`, etc.
- **gNMI** = the *protocol*. `Get`, `Set`, `Subscribe` RPCs over gRPC, with TLS and mTLS for authentication.
- **Path** = a `/`-separated subscript into the model, e.g. `/interfaces/interface[name=Ethernet1]/state/counters/in-errors`.
- **Subscription** = a long-running RPC that streams updates whenever the path's value changes (`ON_CHANGE`) or at a fixed interval (`SAMPLE` with a `sample_interval`).

### The OpenConfig models this module cares about

| Catalogue SLI | OpenConfig path |
|---|---|
| 1.1 Link flap | `/interfaces/interface[name=X]/state/counters/last-change` (deltas) + `/interfaces/interface[name=X]/state/oper-status` transitions |
| 1.3 CRC rate | `/interfaces/interface[name=X]/ethernet/state/counters/in-crc-errors` |
| 1.4 FEC | `/interfaces/interface[name=X]/ethernet/state/counters/in-block-errors` (vendor extensions needed for RS-FEC subcounters) |
| 2.1 PFC pause | `/qos/interfaces/interface[interface-id=X]/output/queues/queue[name=Q]/state/dropped-pkts` + vendor-specific `pfc-pause-duration-ns` augmentations |
| 2.2 ECN marks | `/qos/interfaces/interface[interface-id=X]/output/queues/queue[name=Q]/state/wred-dropped-pkts` and `transmit-pkts` |
| 3.1 Discards | `/interfaces/interface[name=X]/state/counters/in-discards`, `/out-discards`, and per-queue `/qos/.../queue/state/dropped-pkts` |
| Platform / linecard | `/components/component` — temperature, fan, PSU, transceiver DDM data |

Two caveats to keep front-of-mind:

1. **AI-fabric PFC / ECN counters are usually vendor-augmented.** The standard `openconfig-qos` model is thinner than what any production RoCE switch actually exposes. Every major vendor ships an `openconfig-qos-elements-*-aug` deviation with the fuller per-priority pause / mark / drop counter surface. Pin the models you consume to the vendor's released augment files; otherwise your subscription silently gets fewer leaves on an upgrade.

2. **InfiniBand is not covered by OpenConfig.** OpenConfig targets routers and Ethernet switches. Use UFM (Chapter 3) for IB; use OpenConfig for Ethernet.

### A working gNMI subscription

The reference CLI is `gnmic`. A subscription to the per-port priority-pause counter stream at 1 s granularity on an Arista switch:

```bash
gnmic -a leaf-07.example.com:6030 \
      -u admin --skip-verify \
      --encoding json_ietf \
      subscribe \
      --path '/interfaces/interface[name=Ethernet1]/openconfig-if-ethernet-ext:priorities/priority[priority-code-point=3]/state/pause-time-duration-ns' \
      --stream-mode sample \
      --sample-interval 1s
```

(Exact augment path differs by vendor; the structure is the same.)

Converted to continuous pipeline input, `gnmic` has a built-in Prometheus output plugin:

```yaml
# gnmic.yaml
targets:
  leaf-07.example.com:6030:
    username: admin
    password: ${GNMI_PW}
    skip-verify: true

subscriptions:
  interfaces-counters:
    paths:
      - /interfaces/interface/state/counters
      - /qos/interfaces/interface/output/queues/queue/state
    stream-mode: sample
    sample-interval: 1s

outputs:
  prom-output:
    type: prometheus
    listen: :9804
```

Prometheus then scrapes `gnmic` on port 9804 and sees series named `gnmic_interfaces_interface_state_counters_in_discards` with labels `source`, `name`, `priority`, and so on. This is the single-schema entry point for the Ethernet side.

### Why gNMI, not SNMP?

SNMP still works. SNMP is also:

- **Pull-only**, so sample cadence is bounded by polling. A 1 s poll across 1k ports with 50 counters per port per priority is 50k SNMP GETs per second — infeasible at scale.
- **UDP, best-effort, no auth** in v2c; v3 adds auth but complicates the deployment.
- **Vendor MIB sprawl** — the same per-priority pause counter has three different OIDs across three vendors.

gNMI is TCP + TLS + mTLS, push-based, model-driven. On any production AI fabric below the pod boundary, use gNMI. SNMP has a role only at the mgmt plane edge, if at all.

### Topology and `last-change` for Family 1 SLIs

Link-flap detection via gNMI uses two ingredients:

1. `/interfaces/interface[name=X]/state/oper-status` — subscribed `ON_CHANGE`. Every transition emits an event.
2. `/interfaces/interface[name=X]/state/last-change` — a timestamp. The SLI is "count of `last-change` transitions in the last 5 min."

Combined with LLDP from `/lldp/interfaces/interface/neighbors/neighbor/state`, you can derive the peer that flapped alongside and, with the rail map from `mod-106`, the specific rail position. Chapter 6's correlation walk uses exactly this.

## Prometheus — the single-schema layer

### Why one schema matters

Chapter 3 ended with "all three pipelines fan into one Prometheus." This section is how.

The naming convention for cross-pipeline joins:

| Prefix | Pipeline | Example series |
|---|---|---|
| `fabric_` | Switch-side, normalised | `fabric_pfc_pause_duration_ns_total{prio="3"}` |
| `host_` | Host-side NIC + OS | `host_nic_cnp_sent_total{nic="mlx5_0"}` |
| `gpu_` | DCGM / nvml | `gpu_nvlink_replay_errors_total{gpu="0"}` |
| `coll_` | NCCL-level | `coll_allreduce_latency_seconds{comm="train",msg_bucket="1GB"}` |

The common label set every series must carry:

- `pod` — the physical pod (SU)
- `rail` — the rail number (1–8 on a DGX H100 / H200)
- `role` — `compute | storage | mgmt`
- `switch_role` — `leaf | spine | super_spine | host_nic`
- `host`, `switch`, `port`, `nic` — identity; derived from the raw source

A `metric_relabel_configs` in Prometheus rewrites raw pipeline outputs (UFM's `switch_name`, NetQ's `hostname`, `gnmic`'s `source`) to these common labels.

### A minimal Prometheus scrape layout

```yaml
scrape_configs:
  - job_name: ufm
    scrape_interval: 10s
    metrics_path: /metrics
    static_configs:
      - targets: ['ufm-telemetry-01:9001', 'ufm-telemetry-02:9001']
    metric_relabel_configs:
      - source_labels: [switch_name]
        target_label: switch
      - source_labels: [__name__]
        regex: 'ib_(.*)'
        target_label: __name__
        replacement: 'fabric_${1}'

  - job_name: gnmic
    scrape_interval: 1s
    static_configs:
      - targets: ['gnmic-01:9804', 'gnmic-02:9804']
    metric_relabel_configs:
      - source_labels: [source]
        target_label: switch

  - job_name: netq-remote-write
    # NetQ sends via remote-write; this is the receive side configured separately

  - job_name: node
    scrape_interval: 10s
    static_configs:
      - targets: ['dgx-%d.example.com:9100' % i for i in range(1,33)]

  - job_name: dcgm
    scrape_interval: 1s
    static_configs:
      - targets: ['dgx-%d.example.com:9400' % i for i in range(1,33)]

  - job_name: nccl-profiler
    # Custom pushgateway or direct scrape of the NCCL plugin emission; see Chapter 6
```

### Storage and cardinality

A 4096-GPU fabric has roughly:

- 1024 switch ports (leaf) + 128 spine ports (× 2 if HA) = ~1200 ports.
- 8 priorities × 5 PFC-related counters × 1200 = 48k per-priority series.
- Per-NIC: 4 NICs × 512 hosts × 30 hw_counters = ~60k.
- DCGM: 8 GPUs × 512 hosts × 50 fields = ~200k.

Total ~300–500k active series per pod. Prometheus can handle this; Mimir / Cortex / Thanos backends handle multi-pod aggregation. Sample intervals must be chosen per-SLI (1 s for PFC / CNP; 10 s for FEC / link state) to keep TSDB write amplification bounded.

## node_exporter + `mlxlink` text collector — the OS side

### What node_exporter handles natively

`node_exporter` on each host covers:

- CPU, memory, disk, filesystem, network interface counters (via `/proc/net/dev`, which is the Linux kernel's rollup — not per-priority).
- `node_infiniband_port_*` collector enables IB port counters from `/sys/class/infiniband/*/ports/*/counters/` and `/hw_counters/`. This is the host-side read of the NIC the DOCA DTS covers in Chapter 3; useful as a redundant cross-check.

### What `mlxlink` adds

`mlxlink` is NVIDIA's per-link diagnostic tool, part of MLNX_OFED / DOCA. It exposes:

- Per-lane BER, FEC pre-/post-correction rates, symbol-error rate.
- Transceiver DDM (DOM) — Tx/Rx power per lane, temperature, VCC.
- Link state transitions with timestamps.
- Historical error histogram.

These are not in `/sys`; they come over the NIC's internal management channel. To put them in Prometheus, use `node_exporter`'s textfile collector:

```bash
# /etc/systemd/system/mlxlink-textfile.service
[Unit]
Description=mlxlink text collector for node_exporter
[Service]
Type=oneshot
ExecStart=/usr/local/bin/mlxlink-to-prom.sh /var/lib/node_exporter/textfile_collector/mlxlink.prom
```

The script runs `mlxlink --json --show_module --show_counters --show_ber -d /dev/mst/mt4125_pciconf0` and reformats to Prometheus exposition:

```
# HELP nic_rs_fec_corrected_total RS-FEC corrected codewords
# TYPE nic_rs_fec_corrected_total counter
nic_rs_fec_corrected_total{nic="mlx5_0",port="1",lane="0"} 123456
...
```

A systemd timer fires it every 10 s. `node_exporter`'s textfile collector picks up the file and exposes it on the same `:9100/metrics` endpoint. Family 1 SLIs (link integrity, 1.1–1.4) are now in the single-schema Prometheus.

### The alternative

If you run DOCA DTS (Chapter 3) in your fleet, DTS already exposes these as `dts_mlx5_*` series and the textfile collector is unnecessary. The textfile route is the fallback when DTS is not viable (older hosts, non-BlueField environments, simpler operational footprint).

## DCGM and `dcgm-exporter` — the GPU side

### What DCGM is

DCGM (Data Center GPU Manager) is NVIDIA's host-side GPU management library. It exposes:

- **Health checks** — passive and active diagnostics across memory, SM, NVLink, power, thermal, PCIe.
- **Field API** — structured fields (prefixed `DCGM_FI_`) that cover every telemetry axis NVML exposes plus profiling-only fields (`DCGM_FI_PROF_*`) that use the DCX profiling interface.
- **Monitoring APIs** — `dcgmi` CLI, `nvidia-dcgm-exporter` Prometheus endpoint, programmatic C/Python bindings.

### The fields this module cares about

Family 6 (host-side NIC/GPU SLIs) picks these fields in particular:

| Field | Meaning | Chapter 2 SLI |
|---|---|---|
| `DCGM_FI_DEV_NVLINK_REPLAY_ERROR_COUNT_TOTAL` | NVLink lane replay events | 6.1 |
| `DCGM_FI_DEV_NVLINK_RECOVERY_ERROR_COUNT_TOTAL` | NVLink recovery | 6.1 |
| `DCGM_FI_DEV_NVLINK_FLIT_CRC_ERROR_COUNT_TOTAL` | NVLink CRC | 6.1 |
| `DCGM_FI_DEV_NVLINK_DATA_CRC_ERROR_COUNT_TOTAL` | NVLink data CRC | 6.1 |
| `DCGM_FI_DEV_PCIE_REPLAY_COUNTER` | PCIe replay (GPU ↔ NIC) | 6.1 |
| `DCGM_FI_PROF_PCIE_RX_BYTES` / `_TX_BYTES` | PCIe BW | 6.1 |
| `DCGM_FI_DEV_ECC_SBE_VOL_TOTAL` / `_DBE_VOL_TOTAL` | GPU memory ECC | adjacent |
| `DCGM_FI_DEV_GPU_TEMP`, `DCGM_FI_DEV_POWER_USAGE` | Thermal / power | adjacent |

Each is exposed by `dcgm-exporter` as a Prometheus series named after the field. A typical scrape interval is 1 s for the error counters (so a transient NVLink replay is visible as a step function) and 5 s for power / temp (slower-moving).

### Running `dcgm-exporter` on every host

`dcgm-exporter` can run as a DaemonSet on Kubernetes or a plain systemd unit:

```
# /etc/systemd/system/dcgm-exporter.service
[Unit]
Description=NVIDIA DCGM exporter
After=nvidia-dcgm.service
Requires=nvidia-dcgm.service
[Service]
ExecStart=/usr/bin/dcgm-exporter \
    --address=:9400 \
    --collectors=/etc/dcgm-exporter/default-counters.csv
```

The CSV is the field selection; keep the default set but prune profiling fields on hosts where the DCX profiling interface is contended with another consumer (Nsight Systems, PyTorch Profiler, DLProf) — the profiling interface is single-consumer at the hardware level.

### Where DCGM ties into fabric correlation

A "slow training" investigation starts in NCCL, often goes through the fabric, and sometimes ends on a single GPU whose NVLink lane has been replaying for an hour. Without `dcgm-exporter` in the single-schema Prometheus, that last leg of the correlation is invisible from the fabric dashboard. Keep it.

## What a "complete" host-side agent stack looks like

On every GPU host, the production footprint is:

| Agent | Port | Purpose |
|---|---|---|
| `node_exporter` | 9100 | OS counters, textfile for `mlxlink` |
| `dcgm-exporter` | 9400 | GPU + NVLink + PCIe |
| DOCA DTS (optional) | 9101 | NIC hw_counters, RoCE CNP / handling |
| NCCL profiler emitter (Chapter 6) | — | Pushgateway / OTLP |

All scraped into one Prometheus; all carrying the common labels. On every switch side, UFM Telemetry + NetQ + gNMI do the equivalent.

## The three vendor-neutral-layer anti-patterns

1. **Pin to an outdated OpenConfig release.** The YANG models evolve; a 2021 release misses the pause-per-priority augment that a 2025 Spectrum-4 firmware exposes. Track the vendor's current public YANG and refresh quarterly.

2. **Scrape at wall-clock-aligned intervals from thousands of hosts simultaneously.** Prometheus default scrape jitter is enough on small fleets. At pod scale, explicit `scrape_interval_jitter` or staggered sharding is needed; otherwise a 1 s scrape produces a 5 s "spike" of write amplification in TSDB.

3. **Mix of mTLS / plaintext across vendors.** gNMI is TLS. Either set up a shared CA for every switch and NIC endpoint, or accept that one vendor's "self-signed, skip verify" default is a credential-hygiene liability for the whole pipeline.

## Summary

- **gNMI + OpenConfig** is the vendor-neutral switch streaming path. Subscribe at 1 s, encode `json_ietf`, land into Prometheus via `gnmic`'s built-in exporter. Covers Families 1–4 on Ethernet.
- **OpenConfig does not cover InfiniBand** — use UFM there.
- **Prometheus is the single-schema layer.** Enforce common labels (`pod`, `rail`, `role`, `switch_role`, `priority`) via `metric_relabel_configs` on ingest. The `fabric_`, `host_`, `gpu_`, `coll_` prefixes give Chapter 6's queries a stable namespace.
- **`node_exporter` + `mlxlink` textfile collector** covers the OS and the per-lane NIC diagnostics; optional with DOCA DTS.
- **`dcgm-exporter`** closes Family 6 (GPU / NVLink / PCIe side).
- **Cardinality is the design constraint.** Hundreds of thousands of active series per pod; sample intervals per-SLI (1 s PFC/CNP; 10 s link / FEC trend); Mimir / Thanos / Cortex for multi-pod aggregation.

Chapter 5 turns the pipeline from per-port to per-flow — sFlow, IPFIX, and INT/P4.
