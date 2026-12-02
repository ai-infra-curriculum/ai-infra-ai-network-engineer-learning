# Flow Telemetry — sFlow, IPFIX, and In-band Network Telemetry (INT / P4)

Chapters 3 and 4 are per-port: every SLI rolls up counters that are attributes of a *port* or a *priority* on a port. That is enough for 90% of AI-fabric operations. The remaining 10% — "which specific *flow* is driving PFC on this port?" — needs **flow telemetry**: measurements that attribute bytes / packets / drops / queue-depth-at-the-moment to the (5-tuple × collective × rank) that caused them.

This chapter is three families of flow telemetry — sFlow, IPFIX, and In-band Network Telemetry (INT / P4) — and the engineering question of when flow telemetry **replaces** per-port telemetry versus **supplements** it.

Primary references:

- IETF RFC 3176, *InMon's sFlow: A Method for Monitoring Traffic in Switched and Routed Networks* — [rfc-editor.org/rfc/rfc3176](https://www.rfc-editor.org/rfc/rfc3176).
- sFlow v5 specification — [sflow.org/sflow_version_5.txt](https://sflow.org/sflow_version_5.txt).
- IETF RFC 7011, *Specification of the IP Flow Information Export (IPFIX) Protocol* — [rfc-editor.org/rfc/rfc7011](https://www.rfc-editor.org/rfc/rfc7011).
- IETF RFC 7012, *Information Model for IP Flow Information Export (IPFIX)* — [rfc-editor.org/rfc/rfc7012](https://www.rfc-editor.org/rfc/rfc7012).
- IETF RFC 3954, *Cisco Systems NetFlow Services Export Version 9* — [rfc-editor.org/rfc/rfc3954](https://www.rfc-editor.org/rfc/rfc3954). The predecessor IPFIX obsoletes but which remains deployed.
- P4.org Applications Working Group, *In-band Network Telemetry (INT) Dataplane Specification, Version 2.1* — [p4.org/p4-spec](https://p4.org/p4-spec/docs/INT_v2_1.pdf).
- P4-16 language specification — [p4.org/p4-spec/docs/P4-16-v1.2.4-spec.html](https://p4.org/p4-spec/docs/P4-16-v1.2.4-spec.html).

## The three flow-telemetry families on one axis

| Family | Mechanism | Granularity | Position in the switch pipeline |
|---|---|---|---|
| **sFlow** | Random packet sampling + counter poll, exported as UDP | 1-in-N packets; aggregated flow records | Any switch supporting the sFlow agent |
| **IPFIX / NetFlow** | Per-flow counter aggregation in the switch, exported as templated UDP records | Per-flow, with configurable keyset and timeout | Any switch supporting the IPFIX agent |
| **INT / P4** | Switch *augments* in-flight packets with per-hop metadata (queue depth, timestamp, hop latency); collector extracts | Per-packet, every hop | Switches with INT-capable ASIC (Tofino, Spectrum-4 INT, Jericho-3 AI, Silicon One A100 INT) |

sFlow and IPFIX are mature, standards-track, and run on every major switch vendor including pure merchant-silicon SKUs. INT is newer, is tied to programmable (P4-capable) data planes or fixed-function INT implementations, and gives *far* more information per packet.

## sFlow — the sampled-packet workhorse

### What sFlow is, operationally

Every N-th packet (configurable; typical rates are 1-in-1024 or 1-in-8192 on AI fabrics) is copied to a sampling engine. The engine extracts headers (and optionally a payload prefix), tags with switch/ingress/egress metadata, and sends a **datagram** over UDP to a central **sFlow collector**.

Separately, the switch polls counters (interface counters, queue counters, buffer counters) and exports counter samples on a cadence.

An sFlow datagram is self-describing: a sequence of `<struct_type, length, payload>` blocks. The collector parses, rolls up, and queries. Common collectors in the open-source world:

- `sflow-rt` (InMon's real-time analyzer).
- `pmacct` (`pmacctd` / `sfacctd`, open-source, feeds InfluxDB / Kafka / Prometheus).
- `vFlow`, `goflow2`, `nfacctd` — all equivalent.

### What sFlow is good for on an AI fabric

- **Top-talker detection.** At 1-in-8192 sampling on a 400 Gb/s port, you see ~6000 packets/sec from a line-rate flow — plenty to identify the ten biggest talkers.
- **ECMP imbalance diagnosis.** Which flows are landing on which ECMP member? Correlate with per-port counter imbalance.
- **Tenant-attribution.** With the right header extraction (VXLAN / VLAN / DSCP), sFlow tells you which tenant is burning the fabric.

### What sFlow is **not** good for on an AI fabric

- **Rare events** — PFC storms, link-flap events, discard bursts. A 1-in-8192 sample at 1 ms burst duration misses everything.
- **Per-collective attribution.** NCCL rings on RoCE use ephemeral QPs with no stable 5-tuple identity; sampled headers on their own cannot distinguish AllReduce from AllGather without side-channel enrichment.
- **Path diagnosis.** sFlow samples at one or two hops; a packet's end-to-end path is not visible.

### A sanity sampling rate

Rule of thumb:

- **Line-rate flow identification:** 1 packet / ms is fine. At 400 Gb/s / 1 KB average = 50 Mpps; 50k sample / sec is 1-in-1000.
- **Pod-scale deployment:** 1-in-8192 per port keeps the datagram volume manageable (~5 Mbps per 400 Gb/s port), still catches top talkers.
- **Burst event capture:** sFlow is the wrong tool. Use INT or event-driven switch-CLI dumps.

### sFlow configuration example

On Cumulus:

```
nv set system sflow sample-rate 8192
nv set system sflow polling-interval 30
nv set system sflow collector 192.0.2.10 port 6343
nv config apply
```

On SONiC:

```
config sflow enable
config sflow sample-rate <interface> 8192
config sflow collector add primary 192.0.2.10
```

The collector then ingests UDP:6343 and feeds Prometheus or a time-series backend. `goflow2` is a common Prometheus path; `pmacctd` feeds InfluxDB.

## IPFIX — per-flow aggregation at the switch

### What IPFIX is

IPFIX (RFC 7011 / 7012) is a protocol for exporting per-flow records. A "flow" is a set of packets sharing a key (classically the IP 5-tuple; configurable to include DSCP, VLAN, MPLS labels, VXLAN VNI, source interface). The switch keeps a flow cache; when a flow idles or exceeds its active timeout, it flushes a record over UDP (or SCTP / TCP for reliable transport) to a collector, using a vendor-defined or RFC-standard template.

Each record carries fields like:

- Source/destination IP + port + protocol.
- Byte and packet counts.
- Start and end timestamps.
- DSCP, VLAN, input/output interface.
- Vendor-extended fields: queue ID, drop reason, RDMA-specific extensions.

### When IPFIX is the right choice over sFlow

- **Byte and packet accounting per flow is wanted.** sFlow samples; IPFIX counts. For billing, tenant accounting, long-term traffic-matrix building — IPFIX.
- **Per-flow rate in near-real-time.** Active flow expiry at 30–60 s gives you a flow-rate dashboard that updates on the active-timeout cadence.
- **Compliance / audit records.** IPFIX's records are authoritative per-flow. sFlow's records are statistical.

### When sFlow stays the choice

- **You care about packet headers for troubleshooting.** sFlow ships headers; IPFIX summarises.
- **You cannot afford the flow-cache state on the switch.** A high-cardinality fabric (hundreds of thousands of RoCE QPs across a pod) stresses switch TCAM / flow-cache. Sampling has no state.

### IPFIX collectors

- `nfacctd` / `pmacctd` from the pmacct suite — same binary as sFlow via `-f` flag.
- `ipfixtools` (silk collector from CERT).
- Vendor-collector: Arista CVP, Cisco Secure Network Analytics (formerly Stealthwatch), Juniper Mist.

### Configuration example (Arista)

```
flow tracking hardware
    tracker FABRIC-IPFIX
        record export on inactive timeout 30
        record export on interval 60
        exporter COLLECTOR-1
            collector 192.0.2.11 port 4739
            format ipfix version 10
            template interval 300
```

## INT — In-band Network Telemetry

### What INT is

INT, as specified by the P4.org Applications Working Group ("INT v2.1"), is a mechanism where the data plane **writes telemetry metadata onto packets as they traverse the fabric**. Each INT-capable switch inserts a metadata stack entry — hop latency, ingress/egress timestamp, queue depth at that hop, queue drop count — into a dedicated INT header. The last switch (the "sink") pops the stack and emits an INT report to a collector; the collector reconstructs per-packet, per-hop state.

Two deployment modes:

- **INT-XD (eXplicitly De-coupled)** — switch generates separate INT reports; original packets are untouched.
- **INT-MD (Metadata Delivered in-band)** — metadata rides the packet itself. More efficient, requires INT-aware endpoints or an INT sink.

Either way, the output a collector sees is: *"packet X at hop (leaf-07, Ethernet17, egress queue 3) had queue depth 1.2 MB, hop latency 4.3 μs, drop count 0 on this queue since boot."*

### Why INT is special on an AI fabric

Chapter 2's catalogue SLIs aggregate *at the port*. They cannot answer:

- "Which collective's packets saw the queue at 1.2 MB in that 1 s bin?"
- "What was the per-hop latency contribution for the tail-latency outlier?"
- "Which flows hit which queue in the 100 ms before a PFC storm?"

INT gives *per-packet, per-hop* answers. It is the only telemetry mechanism that can produce a per-collective latency breakdown for a straggler.

### Where INT runs in 2026

INT is tied to either programmable (P4-capable) or INT-capable ASICs. As of 2026:

- **Intel Tofino** (now Barefoot / Intel; Tofino 2, Tofino 3) — the original P4 target; full INT.
- **NVIDIA Spectrum-4 / Spectrum-X** — supports fixed-function INT via the "What Just Happened" (WJH) telemetry feature and in-fabric telemetry endpoints.
- **Broadcom Tomahawk / Jericho families** — vendor-specific INT-equivalent feature sets (Broadcom BRCM-INT, "mirror on drop" family).
- **Cisco Silicon One** — INT-equivalent via Nexus Dashboard / Insights pipeline.
- **BlueField DPUs** — can be INT sinks, offloading collector work from a central appliance.

The implementation differs; the *data* each gives the operator overlaps heavily. All expose some combination of hop latency, queue depth at the hop, and drop-reason when a packet is discarded.

### INT and "What Just Happened" (WJH)

NVIDIA's WJH is the INT-adjacent feature most commonly seen in this track's fleet. When a packet is dropped or experiences a notable event on a Spectrum / Spectrum-X switch, WJH emits a mirror of the packet (truncated to the headers) plus the reason: `TAIL_DROP`, `WRED_DROP`, `ACL_DROP`, `PFC_PAUSE_TOO_LONG`, etc. Per-event, the switch tells you the 5-tuple, ingress/egress port, queue, and reason.

WJH is streamed over gRPC or syslog to a collector. In the schema this module cares about, WJH is a *source of drop-attribution flow records*. It is the complement to Family 3 (discards) in the catalogue — the per-port counter says "n packets dropped," WJH says "*these are the headers, this is the reason*."

### A minimal P4-INT pipeline

If you own a programmable switch, the minimal INT path at the source switch (`p4-16`):

```p4
action add_int_header() {
    hdr.int_hdr.setValid();
    hdr.int_hdr.ingress_timestamp = standard_metadata.ingress_global_timestamp;
    hdr.int_hdr.ingress_port = standard_metadata.ingress_port;
    hdr.int_hdr.queue_depth = standard_metadata.enq_qdepth;
    hdr.int_hdr.egress_port = standard_metadata.egress_spec;
}
```

Transit switches append their own metadata stack entry; the sink switch (or the receiver host if INT-MD) de-stacks, reconstructs, emits.

The collector side is an INT-report decoder. The reference implementation — Linkedin's `int-host-reporter`, Barefoot's `int-platforms`, and the ONF's INT collector — converts the UDP reports into structured records. Pipe into Kafka or Prometheus as flow-shaped series with labels (`src_ip`, `dst_ip`, `hop`, `queue`, `pfc_class`).

### What INT costs

- **Header overhead.** Each hop adds 8–16 B of metadata. On a 5-hop pod with 1500 B payloads, that is ~5% framing overhead. On smaller payloads (NCCL AllReduce chunks can be sub-KB), the overhead is larger.
- **Switch pipeline slot.** INT consumes a parser / egress-table resource. On programmable switches, this trades against other P4 logic.
- **Collector scale.** A pod at line rate can emit INT reports at Mpps. Collection stacks need Mpps ingestion — typically a Kafka cluster with multi-partition ingest, or an INT-aware DPU-side sink.

### When INT is worth it

- **Diagnosing tail latency at the per-collective level.** This is the correlation Chapter 6 writes. INT is the only source that gives per-packet, per-hop timing.
- **Debugging a specific straggler rank.** INT answers "on the packets rank 173 sent during AllReduce step 4082, what was the max queue depth across the ring?"
- **Benchmarking a new CC algorithm.** INT + offline analysis is the production-side profiler for DCQCN / HPCC / Spectrum-X in-fabric CC.

### When INT is *not* worth it

- **You already know the answer.** If your per-port SLI from Chapter 4 clearly points to a broken optic, you do not need per-packet INT to confirm. Use INT where the per-port signal is insufficient.
- **The fabric does not support INT consistently.** Partial INT coverage is diagnostic (helps for the part that supports it) but not comprehensive. Running INT on 1 of 5 switch generations is the Chapter 3 "silent telemetry gap" problem again.

## The engineering decision — flow vs port

The question posed by the learning objective: "when does flow telemetry replace per-port telemetry, and when does it supplement?"

### Flow telemetry **replaces** per-port when:

- **Tenant isolation is the primary requirement.** Per-port counters are shared across tenants; per-flow records can be tenant-attributed.
- **You own a multi-tenant SaaS inference fabric** where traffic matrix evolves rapidly and the per-port view gives no insight into customer-specific health.
- **Security / anomaly detection is the use case** (spike detection, DDoS attribution, exfiltration trace) — flow telemetry is the right primitive.

### Flow telemetry **supplements** per-port when:

- **You are debugging a specific pathology.** Per-port says "PFC fired on port 17"; sFlow / INT then tells you "it was rank-173 AllReduce, 1 GB message, on QP 0x4f7".
- **You are post-mortem-ing an incident.** The per-port counters crossed the threshold; the flow records answer the "why" question.
- **You are validating a tuning change.** The per-port counters say "PFC dropped 30%"; the flow records tell you which tenant or workload benefited and whether it broke anything else.

### Flow telemetry is **not a substitute** for per-port when:

- **You need the full SLI catalogue** from Chapter 2. Link flap, FEC, PFC watchdog storm, NCCL hang — all per-port or end-to-end, not per-flow.
- **You need alarm-grade signal.** Per-port counter crossing a threshold is a deterministic event. Flow records are statistical (sFlow) or aggregated over seconds (IPFIX) or per-packet-expensive (INT). Alarms belong on per-port.

The production pattern is **per-port is primary, flow is drill-in.** Prometheus + the SLI catalogue alerts; sFlow / IPFIX / INT answers the subsequent question.

## Stitching flow telemetry into the Prometheus schema

Flow telemetry is naturally *not* a Prometheus series — it is high-cardinality per-flow data. Two options:

1. **Keep flow data in a parallel store.** Kafka → ClickHouse / Elastic / InfluxDB for flow records; Prometheus for SLIs. Correlate on timestamps and port / switch identity.
2. **Aggregate flow data into Prometheus series.** `fabric_sflow_top_talkers{tenant="t1"}` — carries the top-10 talkers per minute per switch. Loses the per-flow detail, but makes the dashboard clickable.

Most pods run both: flow data into ClickHouse for ad-hoc query (Grafana ClickHouse datasource for the "drill-in" panel), and a small summary series into Prometheus for "fabric top talker spiked" alerts.

## The three flow-telemetry anti-patterns

1. **Treat flow telemetry as the SLI source.** It is not — sampling is statistical, flow records are seconds-aggregated. The SLI catalogue stays on per-port counters.
2. **Enable INT everywhere, uniformly.** INT has real cost (overhead, pipeline resource). Enable INT on a per-segment basis — compute spine, where tail matters most — not on the whole fabric blindly.
3. **Choose the collector on day 1 without thinking about retention.** sFlow at 1-in-1024 on 4k ports is tens of millions of samples per hour. A collector that works for a day may collapse at a month; size the storage before committing.

## Summary

- **sFlow** — sampled packet headers + counter poll, exported as UDP. Good for top-talker and ECMP imbalance; cheap, standard, universal. Bad at rare events and per-collective attribution.
- **IPFIX** — switch-side per-flow aggregation, exported as templated records. Good for byte accounting, tenant attribution, traffic matrix. State-heavy on the switch.
- **INT (P4 or vendor equivalent, including WJH)** — per-packet, per-hop metadata. The only tool that gives per-packet queue-depth and hop-latency breakdown. Expensive (header overhead, pipeline resource); use selectively on the segments that matter.
- **Decision rule.** Flow telemetry **replaces** per-port only for tenant-attribution and multi-tenant use cases. For the AI fabric SLI catalogue, flow telemetry **supplements** per-port — drill-in and post-mortem, not primary alarm.
- **Stitch into the pipeline** via a parallel high-cardinality store (ClickHouse / Elastic / InfluxDB) for ad-hoc query, plus a small summary rollup in Prometheus for top-level dashboards.

Chapter 6 is the correlation layer — using the per-port SLIs *plus* flow telemetry to walk from NCCL tail latency to a specific port on a specific leaf.
