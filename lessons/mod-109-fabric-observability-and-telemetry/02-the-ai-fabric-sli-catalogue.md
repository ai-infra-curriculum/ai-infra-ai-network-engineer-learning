# The AI-Fabric SLI Catalogue — Signals and Thresholds

This chapter is the catalogue itself. Every SLI listed here is a counter or derived number that already exists in standard switch / NIC / GPU / NCCL telemetry; this chapter does not invent any new metrics. The engineering work is to pick the *right* ones, define them unambiguously, set defensible thresholds, and know where each lives in the pipeline the next chapters build.

Each entry follows the same schema:

- **Definition** — what the number measures, in precise terms.
- **Source** — which counter / log / API exposes it, with the canonical name on IB and Ethernet where both apply.
- **Measurement rate** — the cadence at which it should be sampled.
- **Aggregation** — how the SLI rolls up from thousands of measurement points.
- **Thresholds** — the normal / warning / critical bands, with the engineering reason.
- **False positives** — the ways this SLI can look bad for benign reasons, and how to filter them.
- **Peers** — SLIs that commonly move together, which Chapter 6 uses for correlation.

Primary references:

- IBTA, *InfiniBand Architecture Specification, Volume 1, Release 1.5*, Chapter 16 "Performance Management" — [infinibandta.org/ibta-specifications-download](https://www.infinibandta.org/ibta-specifications-download/). The canonical IB performance-counter definitions.
- NVIDIA, *UFM Enterprise Performance Counters* — [docs.nvidia.com/networking/display/ufmenterpriseumlatest](https://docs.nvidia.com/networking/display/ufmenterpriseumlatest/).
- IEEE 802.3-2022 Clause 30 (Ethernet management counters) — [standards.ieee.org/standard/802_3-2022](https://standards.ieee.org/standard/802_3-2022.html).
- IEEE 802.1Q-2022 Annex (DCB counters including PFC priority-pause and ETS queue occupancy) — [standards.ieee.org/standard/802_1Q-2022](https://standards.ieee.org/standard/802_1Q-2022.html).
- NVIDIA DCGM Field IDs — [docs.nvidia.com/datacenter/dcgm](https://docs.nvidia.com/datacenter/dcgm/latest/dcgm-api/dcgm-api-field-ids.html).
- NVIDIA/nccl repo `ext-net` and `profiler` interfaces — [github.com/NVIDIA/nccl](https://github.com/NVIDIA/nccl). The NCCL-side event surface.

The catalogue groups the SLIs into six families:

1. **Link-integrity SLIs** — the physical layer telling you a cable, SFP, or lane is failing.
2. **Lossless-fabric SLIs** — the PFC / ECN / CNP triad that tells you congestion control is in the goldilocks zone.
3. **Discard SLIs** — the counters that fire when a packet actually falls on the floor.
4. **Routing SLIs** — adaptive-routing and queue-occupancy signals.
5. **End-to-end collective SLIs** — NCCL-level tail latency and hang signatures.
6. **Host-side NIC/GPU SLIs** — NIC-firmware and DCGM counters that tell you the host endpoint is healthy.

## Family 1 — Link-integrity SLIs

### 1.1 Link flap count

**Definition.** Number of link-state transitions (`up → down → up`) per port per observation window.

**Source.**

- IB: `PortInfo.LinkDownedCounter` (SMA), exposed by UFM as `link_downed`.
- Ethernet: `IF-MIB::ifOperStatus` transitions; Linux `ethtool -S` `link_state_change`; OpenConfig `/interfaces/interface/state/counters/last-change` deltas; vendor-specific `show interface ... history`.

**Measurement rate.** 10 s polling for raw counter; 1-minute delta for the SLI.

**Aggregation.** Sum per leaf, sum per rail; sliding 5-minute window.

**Thresholds.**

| Band | Per-port value, 5-min window |
|---|---|
| Normal | 0 |
| Warning | 1 flap |
| Critical | ≥ 2 flaps |

The engineering reason: an AI fabric link does not flap in steady state. A single flap is almost always a marginal optic or transceiver; two or more in five minutes is a transceiver failure or a cable seat issue. The on-call action on two flaps is to migrate workload off the port and schedule replacement.

**False positives.** Scheduled firmware upgrades on one leaf port at a time; link renegotiation after an SFP hot-swap. Both must be filtered via a maintenance-window tag on the metric.

**Peers.** Symbol error rate (1.2) and CRC error rate (1.3) — flaps often follow sustained lane errors.

### 1.2 Symbol error rate

**Definition.** Rate of symbol / 64b66b alignment errors on the physical lane per second per port.

**Source.**

- IB: `PortRcvErrors` subcomponents, specifically `PortRcvErrorDetails.PortRcvSwitchRelayErrors` and NVIDIA's extended `symbol_error_counter` (UFM).
- Ethernet: `ethtool -S` `rx_symbol_errors`, `rx_err_lane_N` per-lane counters on ConnectX; OpenConfig `/interfaces/interface/ethernet/state/counters/in-errors` subcomponents.

**Measurement rate.** 1 s polling; 1-minute delta for the SLI.

**Aggregation.** Per port.

**Thresholds.**

| Band | Rate |
|---|---|
| Normal | < 10⁻¹² errors / bit transmitted |
| Warning | 10⁻¹² to 10⁻⁹ |
| Critical | > 10⁻⁹ |

The IEEE 802.3 BER target for 100/200/400/800 Gb/s Ethernet is 10⁻¹² post-FEC (`<= 10⁻⁵` pre-FEC); IB specifies similar. Sustained symbol-error rates above 10⁻¹² indicate a specific lane (not the whole port) is degraded; vendors expose per-lane counters for exactly this.

**False positives.** Fresh cable install before the DDM/DOM stabilises (minutes); extremely cold / hot optics before the TEC settles.

**Peers.** CRC rate (1.3), FEC corrected-blocks (1.4), link flap (1.1).

### 1.3 CRC / FCS error rate

**Definition.** Rate of frames / packets received with a failed CRC check per port per second.

**Source.**

- IB: `PortRcvErrors`, broken down via UFM counters.
- Ethernet: `ethtool -S` `rx_crc_errors`; OpenConfig `/interfaces/interface/ethernet/state/counters/in-crc-errors`.

**Measurement rate.** 1 s.

**Aggregation.** Per port.

**Thresholds.**

| Band | CRC errors per 10⁹ frames received |
|---|---|
| Normal | 0 |
| Warning | 1–10 |
| Critical | > 10 |

**False positives.** Fresh insertion of an optic; MTU mismatch on a misconfigured host (which looks like CRC at the receiver — filter by also checking `frames_too_long`).

**Peers.** Symbol errors (1.2) upstream; port discards (3.1) downstream when CRC packets are dropped.

### 1.4 FEC corrected-blocks and uncorrectable-blocks rate

**Definition.** Rate of Reed-Solomon FEC blocks that were corrected on receive (`RS-FEC_corrected`) and rate of blocks that FEC could not correct (`RS-FEC_uncorrected`).

**Source.**

- IB: `PortRcvErrors` plus NVIDIA `rs_fec` fields in UFM and `mlxlink --rs_fec`.
- Ethernet (RoCE): `ethtool -S` `rx_corrected_cnt`, `rx_uncorrectable_cnt`; `mlxlink` per-port diagnostic.

**Measurement rate.** 1 s.

**Aggregation.** Per port.

**Thresholds.** FEC-corrected is a *health indicator*; it is expected to be nonzero at 400/800 Gb/s (RS(544,514) is in the signal path for a reason). The SLI is the *trend*, not the absolute value, and the uncorrectable rate.

| Metric | Normal | Warning | Critical |
|---|---|---|---|
| Corrected-block rate | Stable | ±1 order of magnitude trend over 1 hour | ±2 orders of magnitude trend |
| Uncorrectable-block rate | 0 | 1–10 per 10⁹ blocks | > 10 per 10⁹ blocks |

An uncorrectable FEC block is a dropped frame; it is Family 3 (discards) in disguise and should also fire on the discard SLIs.

**False positives.** Link training phase at interface init.

**Peers.** Symbol error rate (1.2), CRC rate (1.3), port discards (3.1).

## Family 2 — Lossless-fabric SLIs

### 2.1 PFC pause duration per class

**Definition.** Total time (in seconds or 512-bit-time quanta per IEEE 802.1Qbb) a given priority spent in XOFF state per port, per observation window. Separate values per priority (priorities 3 for RoCE data and 7 for CNP are the production-relevant ones on a four-class AI fabric from `mod-107` Chapter 4).

**Source.**

- Ethernet: `ethtool -S` fields `prio{0..7}_pause_duration` on ConnectX; switch CLI `show priority-flow-control` plus `show platform asic fw buffer-pool`; OpenConfig `/qos/interfaces/interface/output/queues/queue/state/pfc-pause-duration` (vendor extension).
- IB: analogous VL arbitration / credit counters; UFM exposes `vl_pause_duration` per VL.

**Measurement rate.** 1 s polling (PFC timescales are 10–100 ms — faster-than-1s polling misses storms).

**Aggregation.** Per port per priority; and *also* "number of ports with nonzero pause duration > 10 ms in the last 1-second bin."

**Thresholds (per port, priority 3, per 1-minute window).**

| Band | Pause time |
|---|---|
| Normal | < 1 ms total |
| Warning | 1–10 ms total |
| Critical | > 10 ms total |

The engineering reason: PFC in a well-tuned DCQCN fabric (`mod-107` Chapter 2) fires in short bursts during incast; sustained pause means WRED is undersized or an upstream slow-drain exists.

**False positives.** Deliberate buffer-stress qualification tests on a staging port (filter by maintenance tag).

**Peers.** ECN mark rate (2.2), CNP generation rate (2.3), discard counters (3.x), PFC watchdog storm (2.4).

### 2.2 ECN mark rate

**Definition.** Fraction of transmitted frames per priority on which the switch WRED engine set the ECN `CE` codepoint. Measured per egress port per priority, or equivalently per TC queue.

**Source.**

- Ethernet: `ethtool -S` `tx_ecn_marked`; switch CLI `show qos ecn stats`; OpenConfig `/qos/interfaces/interface/output/queues/queue/state/wred-drop-counters`.
- IB: not applicable — IB uses BECN bits and the UFM `cc_marked_packets` counter on supported switch generations.

**Measurement rate.** 1 s.

**Aggregation.** Per port per priority; also the ratio `tx_ecn_marked[prio3] / tx_packets[prio3]`.

**Thresholds (ratio, under NCCL / RoCE load).**

| Band | Ratio |
|---|---|
| Correct ("ECN-hot, no PFC") | 0.1% – 5% |
| Underutilised | < 0.1% with no PFC (likely no incast) |
| Over-marked | > 5% |

The engineering reason: `mod-107` Chapter 2 names the goldilocks zone precisely — DCQCN with WRED marking in the low single-digit-percent range and PFC near zero. This SLI is the primary indicator of whether DCQCN is tuned correctly.

**False positives.** Short-lived bursts (<1 s) can push the ratio above 5%; aggregate over 10 s to filter.

**Peers.** PFC pause (2.1) — ECN high with PFC near zero is correct; both high is PFC-hot and needs DCQCN re-tune.

### 2.3 CNP (Congestion Notification Packet) generation rate

**Definition.** Rate at which the Notification Point (receiver NIC) generates CNPs back to a sender, per QP, aggregated per NIC.

**Source.**

- ConnectX / BlueField: `/sys/class/infiniband/mlx5_X/ports/1/hw_counters/np_cnp_sent` (verb, NIC-side); UFM / DOCA Telemetry Service exposes this as `np_cnp_sent`.
- The reverse-direction counter `rp_cnp_handled` on the sender side tells you how many CNPs that NIC actually received.

**Measurement rate.** 1 s.

**Aggregation.** Per NIC; per-tenant (per RoCE PFC domain) if multi-tenant.

**Thresholds.** The SLI is the ratio `np_cnp_sent / rx_packets[prio3]` at the receiver.

| Band | Ratio |
|---|---|
| Normal | 0.01% – 1% under load |
| Warning | 1% – 5% |
| Critical | > 5% |

Above 5% the Reaction Point is being hammered and the DCQCN rate controller is in catch-up mode; busbw has already dropped.

**False positives.** Deliberate `min_time_between_cnps` reduction during tuning (filter by configuration-change event).

**Peers.** ECN mark rate (2.2), PFC pause (2.1), NCCL tail (5.1).

### 2.4 PFC watchdog storm count

**Definition.** Number of PFC-watchdog `storm detected` events per port per priority per observation window. Any nonzero value is a page-worthy incident.

**Source.**

- Ethernet switches: `show pfcwdstats` (SONiC), `nv show interface <port> qos pfc-watchdog` (Cumulus), `show priority-flow-control watch-dog counters` (Arista); exposed via gNMI as vendor-extension paths.

**Measurement rate.** 1 s polling; immediate alert on any delta.

**Aggregation.** Sum across all ports in the fabric per 1-minute bin.

**Thresholds.**

| Band | Storm events per minute |
|---|---|
| Normal | 0 |
| Any nonzero | **Page immediately.** |

The engineering reason: PFC watchdog (`mod-107` Chapter 2 Step 5) fires at 100–200 ms threshold; it should never trip under healthy load. One trip means a port spent >100 ms in XOFF, which means an upstream slow-drain or a routing loop.

**False positives.** None in production. Deliberate test on a staging segment should be filtered by maintenance tag.

**Peers.** Pause duration (2.1); discard spikes (3.x) on the paired upstream port; adaptive-routing reroutes (4.1) as a workaround if available.

## Family 3 — Discard SLIs

### 3.1 PortRcvDiscards / PortXmitDiscards (per priority)

**Definition.**

- **PortRcvDiscards** — packets received by the port and discarded before forwarding (queue full, buffer-admission reject). IB-origin terminology; mirrored on Ethernet as `rx_prio{N}_discards` or `in-discards` per queue.
- **PortXmitDiscards** — packets discarded at egress queue (congestion drop, head-of-line blocking, queue full on a lossy class). IB-origin; mirrored on Ethernet as `tx_prio{N}_discards` or `out-discards` per queue.

**Source.**

- IB: `PortCounters.PortRcvDiscards`, `PortCounters.PortXmitDiscards` plus extended counters per VL.
- Ethernet: `ethtool -S` `rx_prio{N}_discards`, `tx_prio{N}_discards`; OpenConfig `/interfaces/interface/state/counters/in-discards`, `/out-discards`; switch CLI `show counters queue`.

**Measurement rate.** 1 s.

**Aggregation.** Per port per priority; and "count of ports with nonzero discards in the last 1-minute bin."

**Thresholds (per port per priority, per 1-minute window).**

| Band | Discard count |
|---|---|
| Normal (lossless class, e.g. prio 3) | 0 |
| Warning | 1–100 |
| Critical | > 100 |

On a lossless priority, **any** discard is diagnostic — PFC should have prevented it. The warning band exists only to tolerate single rare events from link-flap flushes; the critical band means the lossless guarantee is broken.

For lossy priorities (prio 0, prio 7) nonzero discards are expected under load; the SLI is the rate relative to `tx_packets` on the same priority (target < 10⁻⁶).

**False positives.** Link-up events flush any in-flight buffer; the discard count can bump by one during a normal flap. Filter via link-flap SLI (1.1).

**Peers.** PFC pause (2.1), CRC rate (1.3).

### 3.2 NIC-level drop counters

**Definition.** Packets dropped at the NIC ingress before handing to the OS / verbs stack. Reasons include steering miss, buffer-pool exhaustion on the NIC, QP in bad state.

**Source.**

- ConnectX / BlueField: `ethtool -S` `rx_packets_phy − rx_packets`; `rx_vport_rdma_steering_drops`; `rx_discards_phy`.
- Linux kernel: `/sys/class/infiniband/*/ports/*/counters/*` for per-QP state transitions.

**Measurement rate.** 1 s.

**Aggregation.** Per NIC.

**Thresholds.** Per 1-minute window, any nonzero is a warning on a production NIC; investigate.

**Peers.** CRC (1.3), link flap (1.1), NCCL hang signature (5.2).

## Family 4 — Routing SLIs

### 4.1 Adaptive-routing reroute events

**Definition.** Count of forwarding decisions on an adaptive-routing-enabled switch where the switch chose a non-primary output port because the primary was congested, over a 1-minute window per switch (or per pair of ingress/egress ports).

**Source.**

- IB: UFM `AR_rerouting_counter` on Quantum switches that implement adaptive routing.
- Spectrum-X: NetQ exposes the Spectrum AR counters as `ar_decisions`, `ar_reroutes`.
- Classical ECMP switches: no equivalent (ECMP does not reroute on congestion).

**Measurement rate.** 10 s.

**Aggregation.** Per switch.

**Thresholds.** The SLI is a *trend*. Under incast, reroute counts are expected to be nonzero and healthy; under no load they should be near zero. The engineering question is "did the reroute rate rise suddenly," not "is it high in absolute terms."

| Pattern | Interpretation |
|---|---|
| Steady, moderate | AR is working |
| Sudden sustained spike | A specific link pair is persistently congested; identify |
| Zero under NCCL load | AR may not be configured correctly; verify |

**False positives.** Topology changes; AR profile reload.

**Peers.** Congested-queue events (4.2), PFC pause (2.1), NCCL tail (5.1).

### 4.2 Congested-queue / queue-occupancy events

**Definition.** Count of 1 s bins in which an egress queue exceeded a watermark (typically 50% or `Kmin`) per port per priority.

**Source.**

- Ethernet switches: `show buffers queue` instantaneous snapshots; gNMI `/qos/interfaces/interface/output/queues/queue/state/transmit-pkts`, `avg-queue-len` (OpenConfig QoS model).
- IB: UFM `congestion_events_vl{N}`.

**Measurement rate.** 100 ms polling on the raw watermark; 1 s aggregation for the SLI.

**Aggregation.** Per port per priority.

**Thresholds (per port per priority, 1-minute window).**

| Band | Bins over watermark |
|---|---|
| Normal | < 5 |
| Warning | 5–30 |
| Critical | > 30 |

**False positives.** Known-incast microbenchmarks that are expected to saturate queues (e.g. NCCL `all_to_all_perf`).

**Peers.** PFC pause (2.1), ECN marks (2.2), reroute events (4.1).

## Family 5 — End-to-end collective SLIs

### 5.1 NCCL collective-tail latency

**Definition.** p99 (and optionally p99.9) wall-clock completion time of a collective (AllReduce, AllGather, ReduceScatter, Broadcast, Send/Recv) across a specified comm, per message size, over a 5-minute window.

**Source.**

- **NCCL internal timing.** NCCL versions 2.19+ expose a profiler plugin API (`NCCL_PROFILER_PLUGIN`) and a tuner plugin API that let you emit per-collective timings. The `NCCL_DEBUG_SUBSYS=COLL` log captures per-operation duration.
- **Workload-side wrappers.** PyTorch `torch.cuda.record_event` around `dist.all_reduce` or NCCL-tests runs; NeMo / Megatron expose per-step collective histograms.
- **SHARP telemetry.** On SHARP-accelerated AllReduce, UFM exposes per-tree completion times.

**Measurement rate.** Per-collective — every operation emits an event; the rate therefore matches the workload's collective rate (~100 Hz on a steady training step).

**Aggregation.** Per (comm, collective, message-size bucket). Buckets are usually power-of-2 ranges.

**Thresholds.** The SLI is a *baseline + deviation*; thresholds are per-workload-shape, not absolute.

| Band | p99 latency vs rolling-30-day median |
|---|---|
| Normal | < 1.2× |
| Warning | 1.2× – 2× |
| Critical | > 2× |

For a 1024-GPU AllReduce on a 400 Gb/s fabric at 1 GB message size, a representative median busbw is roughly 300 Gb/s per GPU; a 2× tail there corresponds to half the busbw for the tail operation.

**False positives.** Changes in the workload shape itself (rank count, message size) shift the baseline; the SLI must bucket by (comm size, message size) or tracking is meaningless.

**Peers.** Every fabric SLI above. Chapter 6 is the correlation walk.

### 5.2 NCCL hang signature

**Definition.** A boolean per rank: "has the NCCL proxy thread made no progress for more than `NCCL_IB_TIMEOUT` or the configured watchdog period?" Plus the metadata of the stuck collective: comm, op, message size, rank, peer, PGRank, and the fabric path (source NIC, destination NIC, RoCE QP number or IB GUID).

**Source.**

- NCCL 2.17+ exposes `NCCL_ASYNC_ERROR_HANDLING=1` and, with `NCCL_DEBUG=INFO`, a hang-detector log line when the proxy stalls.
- PyTorch 2.x's `TORCH_NCCL_DUMP_ON_TIMEOUT=1` writes a flight-recorder JSON with the stuck-rank metadata.
- `ibdump`, `mlnx_perf`, or `rdma monitor` can confirm the stuck QP.

**Measurement rate.** Event-driven (rare) + 10 s periodic liveness check per comm.

**Aggregation.** Any hang event is a page.

**Thresholds.** Zero tolerance in steady state. Any event triggers incident response.

**False positives.** Deliberate workload shutdown; graceful cancellation.

**Peers.** PFC watchdog storm (2.4), discards (3.x), link flap (1.1).

## Family 6 — Host-side NIC/GPU SLIs

### 6.1 DCGM GPU-side SLIs tied to fabric

**Definition.** The GPU-telemetry fields that reflect fabric health, specifically:

- `DCGM_FI_DEV_NVLINK_REPLAY_ERROR_COUNT_TOTAL` — NVLink replay errors on scale-up fabric (`mod-102`).
- `DCGM_FI_DEV_NVLINK_RECOVERY_ERROR_COUNT_TOTAL`, `DCGM_FI_DEV_NVLINK_FLIT_CRC_ERROR_COUNT_TOTAL`.
- `DCGM_FI_DEV_PCIE_REPLAY_COUNTER` — PCIe-side replays (GPU ↔ NIC path).
- `DCGM_FI_PROF_PCIE_RX_BYTES`, `DCGM_FI_PROF_PCIE_TX_BYTES` — PCIe BW use (verifies fabric is actually feeding the GPU).

**Source.** `dcgm-exporter` scrape to Prometheus.

**Measurement rate.** 1 s.

**Aggregation.** Per GPU.

**Thresholds.** Any nonzero NVLink error counter is a warning on H100 / H200 / B100; use the exact per-generation guidance from NVIDIA's DGX Manuals.

**Peers.** `mod-102` NVLink SLIs; NCCL tail (5.1) when GPU-side path is the bottleneck.

### 6.2 NIC firmware / link-state SLIs

**Definition.**

- Firmware version, NIC temperature, PCIe link width / speed (should be the expected generation, not auto-downgraded).
- NIC-exposed `hw_counters` for RoCE: `rx_atomic_requests`, `req_cqe_error`, `resp_cqe_error`, `req_remote_access_errors`.

**Source.** `/sys/class/infiniband/mlx5_X/*`, `mlxlink`, `mlxconfig`, `mlxreg`, `node_exporter` text-collector running `mlxlink` periodically.

**Measurement rate.** 1 minute.

**Aggregation.** Per NIC.

**Thresholds.** Firmware version must match the fleet target; any mismatch is a warning. PCIe should be at the maximum generation the slot supports (e.g. PCIe Gen5 on H100). Any `cqe_error` counter rising is a page.

**Peers.** Family 1 (link integrity), Family 5 (NCCL tail if the NIC is slow).

## The catalogue as a table

Compressed, for the handoff document that goes to `ai-infra-sre`:

| # | SLI | Source | Rate | Threshold (normal / warn / crit) |
|---|---|---|---|---|
| 1.1 | Link flap count | UFM / ethtool / OpenConfig | 10 s | 0 / 1 / ≥2 per 5 min |
| 1.2 | Symbol error rate | UFM / mlxlink / ethtool | 1 s | <10⁻¹² / 10⁻¹² to 10⁻⁹ / >10⁻⁹ |
| 1.3 | CRC error rate | UFM / ethtool / OpenConfig | 1 s | 0 / 1–10 / >10 per 10⁹ frames |
| 1.4 | FEC corrected / uncorrectable | UFM / mlxlink / ethtool | 1 s | Trend; uncorrect = 0 |
| 2.1 | PFC pause duration per class | ethtool / UFM / OpenConfig | 1 s | <1 ms / 1–10 ms / >10 ms per minute |
| 2.2 | ECN mark rate | ethtool / UFM / OpenConfig | 1 s | 0.1–5% ratio |
| 2.3 | CNP generation rate | NIC hw_counters / UFM / DTS | 1 s | 0.01–1% / 1–5% / >5% |
| 2.4 | PFC watchdog storm | Switch CLI / gNMI | 1 s | 0 / — / any (page) |
| 3.1 | PortRcvDiscards / PortXmitDiscards | UFM / ethtool / OpenConfig | 1 s | 0 / 1–100 / >100 on lossless |
| 3.2 | NIC-level drops | ethtool / mlxlink | 1 s | 0 on production |
| 4.1 | AR reroute events | UFM / NetQ | 10 s | Trend |
| 4.2 | Congested-queue events | gNMI / UFM | 100 ms raw | <5 / 5–30 / >30 per minute |
| 5.1 | NCCL collective-tail | NCCL profiler / NCCL-tests | Per-op | <1.2× / 1.2–2× / >2× baseline |
| 5.2 | NCCL hang signature | NCCL log / PyTorch dump | Event | 0 / — / any (page) |
| 6.1 | DCGM NVLink / PCIe | dcgm-exporter | 1 s | 0 / trend / any (per generation) |
| 6.2 | NIC firmware / link-state | node_exporter + mlxlink | 1 min | Matches target; PCIe at expected gen |

## Chapter-level engineering rules

1. **No SLI is "every port's raw value."** Every catalogue entry rolls up: per leaf, per rail, per priority, or "count of ports above threshold." The on-call rotation reads aggregates, not per-port floods.
2. **Thresholds are defensible, not round numbers.** Every band should be traceable to a physical layer spec (802.3 BER, PFC watchdog timing, IBTA PortCounters) or to measured goldilocks behaviour (ECN at 0.1–5%).
3. **Separate hard-fault SLIs from degradation SLIs.** PFC watchdog storm, NCCL hang, uncorrectable FEC — all zero-tolerance, page on any. Everything else is threshold-banded.
4. **Alias the counter across vendors.** PortRcvDiscards on IB equals `rx_prio3_discards` on Ethernet equals OpenConfig `/interfaces/interface/state/counters/in-discards`. Pick one name per SLI; Chapters 3 and 4 wire it.
5. **Every SLI points to its collector.** The catalogue entry must name the exact counter path. An SLI without a collector is a wish.

## What the catalogue does *not* cover

- **Topology-level SLIs** (link down map, spanning-tree instability, routing-protocol convergence). `mod-106` and the control-plane monitoring in `mod-111` own those.
- **Security-event SLIs** (unexpected tenant traffic, ACL hits). `mod-110` owns those.
- **Storage-fabric SLIs** (GDS bandwidth per NIC, parallel-FS client errors). Those are the TC1 subset; `mod-108` Chapter 1 lists them and this module is where they are *collected* but `mod-108` owns the thresholds.
- **SLO targets.** `ai-infra-sre` peer decides which SLIs here get promoted to SLOs and at what percentile. Chapter 7 is the handoff.

## Summary

- Six families: link integrity, lossless fabric, discards, routing, end-to-end collective, host NIC/GPU. Each family has 1–4 SLIs; the whole catalogue is ~15 SLIs.
- Every SLI has: definition, source (with vendor-neutral and vendor-native names), rate, aggregation, thresholds, false-positive filters, peer SLIs for correlation.
- Three families are fabric-native (1, 2, 3, 4); one is end-to-end (5); one is host (6). Together they let an on-call engineer walk from "training is slow" to "port 17 on leaf-07" (Chapter 6).
- The catalogue is the artefact handed to `ai-infra-sre`. The SRE peer then selects, targets, and gates on a subset as SLOs.

Chapter 3 turns the catalogue into a pipeline — platform-native telemetry from UFM, NetQ, and DOCA.
