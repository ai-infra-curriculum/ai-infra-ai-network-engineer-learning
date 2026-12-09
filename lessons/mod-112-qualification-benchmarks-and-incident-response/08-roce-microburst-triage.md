# RoCE Microburst Triage — Tail Latency, PFC Pause, and the Fixed-vs-Flapping Decision

Chapter 7 covered hangs; this chapter covers the more common cousin — the production incident where the training loop still runs but step time has crept up and the NCCL p99 has doubled. Nothing is broken enough to stop; everything is degraded enough to matter. On RoCE fabrics the dominant cause is the microburst: a brief, intense flow that fills a switch buffer, triggers PFC pause, and ripples backwards through the ECMP mesh. The symptom is tail latency; the source is a specific port; the fix is one of two — tuning change (the port is fine, the policy is wrong) or physical remediation (the port is flapping).

This chapter is about reading the tail latency, mapping it to ECN marks and PFC pause durations, and producing the fixed-vs-flapping decision with evidence that will survive the SRE post-mortem review.

Primary references:

- IEEE 802.1Qbb — *Priority-based Flow Control (PFC)* — [standards.ieee.org/standard/802_1Qbb-2011](https://standards.ieee.org/standard/802_1Qbb-2011.html).
- IEEE 802.1Qau — *Congestion Notification (QCN)* — [standards.ieee.org/standard/802_1Qau-2010](https://standards.ieee.org/standard/802_1Qau-2010.html).
- RFC 3168, *The Addition of Explicit Congestion Notification (ECN) to IP* — [datatracker.ietf.org/doc/html/rfc3168](https://datatracker.ietf.org/doc/html/rfc3168).
- RFC 8257, *Data Center TCP (DCTCP): TCP Congestion Control for Data Centers* — [datatracker.ietf.org/doc/html/rfc8257](https://datatracker.ietf.org/doc/html/rfc8257). The DCQCN heritage.
- Zhu, Y. et al., *Congestion Control for Large-Scale RDMA Deployments*, SIGCOMM 2015 (DCQCN) — foundational DCQCN paper. DOI [10.1145/2785956.2787484](https://dl.acm.org/doi/10.1145/2785956.2787484).
- NVIDIA, *NetQ documentation* — [docs.nvidia.com/networking-ethernet-software/cumulus-netq](https://docs.nvidia.com/networking-ethernet-software/cumulus-netq/). Telemetry APIs.
- NVIDIA, *Spectrum-X Platform* — [nvidia.com/en-us/networking/spectrum-x](https://www.nvidia.com/en-us/networking/spectrum-x/). Adaptive routing, congestion control in modern RoCE fabrics.
- OpenConfig interface and QoS counters — [openconfig.net/projects/models](https://www.openconfig.net/projects/models/).
- Related module: `mod-107-congestion-control-and-routing` for the full DCQCN tuning story; this chapter assumes the vocabulary.

## The microburst, defined

A **microburst** is a brief (microseconds to low milliseconds) surge of traffic that exceeds a link's or switch buffer's capacity. On a lossless fabric the response is PFC pause: the overloaded port sends a `Pause` frame upstream, the upstream port stops transmitting, and the load disperses. A healthy fabric absorbs microbursts quickly; a marginal fabric amplifies them.

Three observable phenomena follow a microburst:

1. **Transient PFC pause duration** at the downstream port — microseconds to tens of microseconds on a healthy fabric; hundreds of microseconds to milliseconds on a marginal one.
2. **ECN mark rate** rises transiently — the switch's WRED engine marks packets; receivers send CNPs back; senders back off (DCQCN).
3. **Tail latency** at the collective layer — NCCL's p99 / p99.9 spike for the duration of the burst plus the recovery window.

The microburst is often invisible in minute-scale averages. A 10 ms PFC pause out of every minute is 0.016%; in a `fabric_pfc_pause_duration_ns` Prometheus series averaged over 60 seconds, that is noise. In the NCCL AllReduce pipeline, the same 10 ms is a step that was 2× its baseline. The triage framework is therefore based on **tail-latency binning aligned with port-telemetry windows** — not on averages.

## Who causes microbursts

A microburst is a *fabric-visible* event, but it is *caused by* a sender pattern. Three dominant causes on AI fabrics:

1. **Incast at ReduceScatter / AllGather** — N senders simultaneously target the same receiver (classic many-to-one). The receiver's ingress port fills; pause storms back.
2. **ECMP hash collision** — two heavy flows that the ECMP hash routes over the same path even though alternate paths are empty. Concentrated load on one spine port; the port fills; pause to upstream.
3. **Storage burst into compute TC** — a checkpoint write bursts; the storage NIC's egress rate is above steady state; the compute leaf's buffer is squeezed.

Each has a different fix. The triage's job is to attribute the microburst to one of the three.

## The triage, step by step

### Step 0 — Confirm the symptom in the NCCL tail

Before anything else, confirm the symptom is tail-driven. The signal from `mod-109`:

```promql
histogram_quantile(0.99,
  sum by (le) (
    rate(coll_allreduce_latency_seconds_bucket{
      comm="train-llama70b-a1", msg_bucket="1GB"
    }[5m])
  )
)
```

Compare p50, p95, p99, p99.9. A microburst-driven incident has a pattern:

- p50: up slightly (10–20%).
- p95: up more (30–60%).
- p99: up substantially (2–3×).
- p99.9: up dramatically (5–10×).

Monotonically worse at the tail is the signature. If instead every percentile moves roughly together, the fabric is not bursty — it is uniformly slow. That is Chapter 9's territory (link-level degradation), not this chapter's.

### Step 1 — Identify the slow rank(s) and the collective time window

The p99 tail is driven by a subset of ranks. Use the NCCL profiler plugin (if available) or `NCCL_DEBUG=INFO` log mining to find the ranks whose per-collective time matches the p99 outliers.

```
# Over the last 30 min, which ranks are in the top 5% for collective duration?
coll_allreduce_rank_latency_seconds{comm="..."} 
  > topk(50, coll_allreduce_rank_latency_seconds{...})
```

The output: a list of ranks. Map rank to host to NIC (the mapping is in the scheduler's job assignment + topology XML; `mod-109` Chapter 6 details).

**Result:** a list of ranks → hosts → HCAs, and a specific 30-minute time window.

### Step 2 — Correlate to fabric-side PFC pause duration

For each of the affected HCAs, identify the leaf port it is attached to (from the rail map in `mod-106`). Pull the PFC pause duration counter across that 30-minute window.

```promql
# On the leaf side, TC3 (NCCL's default priority on most clusters)
sum by (switch, port) (
  rate(fabric_pfc_pause_duration_ns{
    switch="leaf-rail0-r20", port=~"Ethernet.*", prio="3"
  }[1m])
)
```

The question: does any port show PFC pause bursts synchronised with the NCCL p99 spikes?

The expected signal shapes:

- **Pause storm on one port, periodic.** Every few minutes, one port spikes to hundreds of thousands of nanoseconds of pause per minute. This is a microburst recurring; the trigger is probably an incast from a specific collective.
- **Pause storm on one port, sustained.** PFC pause is elevated for extended stretches. Either the port has a persistent incast target, or DCQCN is not converging (chapter on tuning).
- **Pause spread across many ports.** Not an ECMP hash collision; something upstream is pushing every port into congestion. Suspect fabric-wide policy change or a spine-level bottleneck.

### Step 3 — Correlate to ECN mark rate

PFC pause tells you the port overflowed. ECN tells you *before* that — the WRED engine started marking packets when the queue crossed its threshold. Read the ECN mark counter on the same port.

```promql
sum by (switch, port) (
  rate(fabric_ecn_marked_packets_total{
    switch="leaf-rail0-r20", port=~"Ethernet.*", prio="3"
  }[1m])
) 
/ 
sum by (switch, port) (
  rate(fabric_tx_packets_total{
    switch="leaf-rail0-r20", port=~"Ethernet.*", prio="3"
  }[1m])
)
```

The ECN mark *ratio* is the useful number. Healthy fabric: < 2–5% mark ratio during collective-heavy periods. Marginal: 10–30%. Pathological: > 50%. A 50% mark ratio means the WRED curve is pushing hard to slow senders down; DCQCN should converge, but if the collective pattern is bursty enough, it does not.

### Step 4 — Decide: fixed or flapping?

The fixed-vs-flapping decision is the hinge of this chapter. The port is "fixed" if its degradation is consistent and policy-driven; it is "flapping" if its degradation is physical and sporadic.

```
                          Does the port show PFC pause synchronised with NCCL p99 spikes?
                                                     │
                      ┌──────────────── Yes ────────────────┐
                      │                                     │
          Is the pause pattern PERIODIC             Is the pause CONTINUOUS
          (burst every N minutes, otherwise         (persistent, not period-locked
          quiet)?                                   to the collective schedule)?
                      │                                     │
                      ↓                                     ↓
          PERIODIC — probably collective-driven   CONTINUOUS — probably routing-driven
          incast at a specific step.              or ECMP-hash-driven.
                      │                                     │
          Subdivide further: do the pause         Subdivide further: is the pause
          events align with ReduceScatter         consistent across all time windows
          or AllGather boundaries?                or does it come and go?

                      ↓                                     ↓
          FIX: policy — tune DCQCN,              CONSISTENT → routing / ECMP issue
          increase buffer, change AR behaviour,   (policy fix).
          or shift collective algorithm.          INTERMITTENT → suspect physical
                                                  (link flap or marginal optic);
                                                  go to step 5.

                      ┌──────────────── No ─────────────────┐
                      │
          Is the port's link stable (no retrain, no symbol errors, FEC clean)?
                      │
                      ↓
          Not a RoCE microburst problem at this port; look elsewhere
          (storage burst, different rail, software).
```

### Step 5 — Physical-layer cross-check (flapping suspected)

If the pattern suggests a flapping link, read the physical-layer counters on both ends for the same window.

Switch side:
```
# Via NetQ or gNMI, retrain / flap events
gnmic -a leaf-rail0-r20:57400 get \
  --path "/interfaces/interface[name=Ethernet17]/state/counters/in-errors"
# FEC uncorrectable blocks
gnmic -a leaf-rail0-r20:57400 get \
  --path "/interfaces/interface[name=Ethernet17]/ethernet/state/counters/fec-uncorrectable-blocks"
```

HCA side:
```
mlxlink -d /dev/mst/mt4125_pciconf0 -c
mlxlink -d /dev/mst/mt4125_pciconf0 --rx_fec_histogram
```

A flapping link shows:

- Non-zero FEC uncorrectable block delta during the burst window.
- Non-zero symbol error counter accumulation on either end.
- Occasional retrain events (even one per day is a strong signal in production).
- A degraded FEC histogram tail — more codewords with higher error counts than baseline.

A port with flapping evidence requires physical remediation: reseat the cable, clean the optics, replace the transceiver if needed, RMA the HCA if the problem is on the host side.

A port with clean physical evidence but with periodic PFC bursts is a policy problem: the WRED curve is misconfigured, the DCQCN parameters are too aggressive or too conservative, buffer sizing is too tight, or the collective schedule is colliding on one ECMP path.

### Step 6 — If policy is the cause, which policy?

With flapping ruled out, the fix narrows to one of:

- **DCQCN tuning.** The classic DCQCN parameters: Kmin / Kmax / Pmax (WRED), Rc_min (minimum rate), Rate_decrease, Rate_increase, timeouts. See `mod-107` Chapter 2. Symptom-to-parameter mapping: "pause storm starts fast, recovers slowly" → Rate_decrease too aggressive or Rc_min too low; "pause storm never clears" → Kmax too high, mark ratio insufficient.
- **Buffer sizing.** Shared or dedicated port buffer too small for the collective's burst size. Vendor-specific switch configuration.
- **Adaptive routing / ECMP.** Flows pinned on same hash bucket. On Spectrum-X, enable AR (if not); on other vendors, experiment with hash function or add path diversity.
- **Collective algorithm.** Force `NCCL_ALGO=Tree` in place of `Ring` for the problematic size; the tree's traffic pattern is less microburst-prone at small-to-medium messages.
- **Collective schedule.** Serialize overlapping collectives from different jobs on the same leaf; this is a scheduler-level fix (`mod-111`).

For each candidate, document the *predicted* effect and the metric you will re-measure after the fix.

## Reading the UFM / NetQ / gNMI view

Different platforms surface the same information through different tools; the signals are the same.

### UFM (InfiniBand with RoCE gateway, less common; or just the Mellanox toolset running on an IB fabric)

UFM Telemetry exposes `pfc_pause_duration`, `ecn_marks`, and related counters per port. Query via the UFM REST API or UFM telemetry's Prometheus exporter.

### NetQ (Spectrum / Cumulus)

```
# Per-port PFC pause events in the last 10 min
netq show events type pfc_pause since 10m

# Per-port TC pause duration over time
netq show interface stats eth0/17 since 1h detail
```

NetQ aggregates across the fleet, which is useful for "which leaves have the most pause?" queries.

### gNMI (OpenConfig-compliant switches)

The OpenConfig model defines `/interfaces/interface/state/counters/*` and `/interfaces/interface/qos/interface-queues/*`. Subscribe via `gnmic` or similar:

```
gnmic -a leaf-rail0-r20:57400 subscribe \
  --path "/interfaces/interface[name=Ethernet17]/qos/interface-queues/queue[queue-id=3]/state/pfc-input-duration"
```

Streaming subscription vs on-demand `get` — for incident triage, do both: on-demand for history-review, streaming for the ongoing situation.

### Prometheus-side correlation query

The SLI catalogue from `mod-109` labels fabric counters with `switch`, `port`, `prio`. A canonical correlation query:

```promql
# Top 5 ports by pause duration, aligned with NCCL p99 spike window
topk(5,
  sum by (switch, port) (
    rate(fabric_pfc_pause_duration_ns{prio="3"}[1m])
  )
)
```

Combined with the NCCL per-rank series, this is the one-dashboard view of the incident.

## The specific decision verdict

The triage output is one of five verdicts:

1. **Flapping link** — specific port, replace or reseat. Chapter 9 picks up the RMA path.
2. **DCQCN misconfiguration** — specific parameter change. Rolling re-deploy with the new config; re-measure.
3. **Buffer sizing issue** — vendor-specific switch config change. Often requires a reload.
4. **ECMP collision** — adaptive routing enable / hash function change / topology addition.
5. **Policy misconfiguration (scheduler, collective schedule)** — fix in the scheduler layer.

Each verdict carries a specific test that must pass before the incident is closed:

- Flapping link → after remediation, 24 hours of counter stability (no new symbol errors or FEC uncorrectable blocks).
- DCQCN change → re-run the collective workload; NCCL p99 returns to baseline; PFC pause and ECN mark rates return to baseline.
- Buffer change → same; also verify no new pause-related drops under a burst-test.
- ECMP / AR change → verify flow distribution is now balanced across paths (per-path counter review).
- Policy change → the specific job's step time returns to baseline; verify by snapshot the next run.

A verdict that cannot be verified is a verdict that will be revisited in the post-mortem review. Do not close incidents until the test has passed.

## The incident evidence packet

For the post-mortem (Chapter 10), the microburst incident contributes:

```
Incident:              fabric-2026-12-02-0147
Symptom:               NCCL p99 up 2.5× for comm train-llama70b-a1, 32 min duration
Affected hosts:        24 ranks on dgx-022 → dgx-029 (rail 0)
Affected link(s):      leaf-rail0-r20 port Ethernet17 ↔ spine-rail0-01 port Ethernet9

Evidence:
  NCCL per-rank latency distribution:      [snapshot URL]
  PFC pause duration, leaf port Ethernet17: [snapshot URL]
  ECN mark ratio, leaf port Ethernet17:     [snapshot URL]
  FEC uncorrectable blocks, same port:      0 delta over window ✓ (not flapping)
  Retrain events, same port:                0 ✓
  mlxlink FEC histogram (sender, receiver): [attached]

Verdict:               microburst-driven congestion; port is NOT flapping.
Root cause class:      DCQCN misconfiguration (Kmax=500, should be 300 for 400G).
Remediation:           Rolled Kmax to 300 across rail 0 leaves at 03:42 UTC.
Verification:          NCCL p99 returned to baseline 55 ms by 03:54 UTC.
Proposed burn-in gate: Chapter 10 task — add a microburst-stress test that forces
                       incast on a target port and verifies Kmax-tuned behaviour.

Fabric contact:        <name>
Co-signed by:          <SRE peer>
Timestamp:             2026-12-02T04:11:00Z
```

Chapter 10 is where this packet becomes a permanent gate in the next burn-in cycle.

## Common failure modes

- **Looking at aggregated averages.** Microbursts are microsecond-scale; minute-scale averages show nothing. Query at the smallest rate window the pipeline supports (often 1 s).
- **Correlating PFC pause to NCCL p99 across different time zones.** The dashboards must share a time cursor; a 1-minute skew ruins the correlation.
- **Blaming the flapping link without physical evidence.** Half of "the cable is bad" verdicts are actually DCQCN tuning problems. Read the physical counters before pulling a cable.
- **Fixing DCQCN without a verification plan.** A parameter change that "feels right" but is never verified is a parameter change that may make things worse next week.
- **Treating one port as the whole problem.** A leaf-wide pattern (many ports showing pauses) suggests a spine-level or policy-wide issue, not a port issue.
- **Missing the storage-into-compute case.** A checkpoint write burst can PFC-pause the compute leaf; without a storage-side timeline, the diagnosis points at compute.
- **Not updating the burn-in gate after resolution.** The incident reoccurs on the next pod. Chapter 10 is the forcing function; apply it.

## The scope boundary with `mod-107` and `mod-109`

- `mod-107` owns the DCQCN parameter *design* — the goldilocks tuning for Kmin / Kmax / Pmax, the WRED curve shape, the adaptive routing policy.
- `mod-109` owns the *observation* — the SLI catalogue, the pipeline, the correlation protocol.
- This module owns the *incident triage* — using those two to produce a verdict under pager pressure, and feeding the resolution back into the burn-in.

If the triage finds a DCQCN change is needed, the change itself is co-authored with `mod-107`'s owner and tested with `mod-109`'s tooling. The triage output names the required change; the implementation is a peer handoff.

## Summary

- A RoCE microburst is a brief traffic surge that overruns switch buffer, triggers PFC pause, and shows at the collective tail as p99 / p99.9 outliers. Averages hide it; tail percentiles reveal it.
- Three dominant causes on AI fabrics: incast at ReduceScatter / AllGather, ECMP hash collision, and storage burst into compute TC.
- Step 0: confirm the symptom is tail-driven (monotonically worse at the tail).
- Step 1: identify the slow ranks via NCCL per-rank timing.
- Steps 2–3: correlate to leaf-side PFC pause duration and ECN mark ratio.
- Step 4: the fixed-vs-flapping decision — the pattern is periodic + collective-aligned (fix policy) or sporadic + physical-counter-visible (fix link).
- Step 5: physical-layer cross-check with `mlxlink` / FEC counters on both ends.
- Step 6: if policy, identify which — DCQCN, buffer, ECMP, collective algorithm, or scheduler.
- Verdict is one of five classes; each carries a specific verification test.
- The incident packet names the port, the verdict, the remediation, and the proposed burn-in gate. Chapter 10 promotes gates.

Chapter 9 picks up the other large incident class — silent data corruption and link-level errors — where DCGM XIDs, HCA counters, and FEC uncorrectable blocks drive the quarantine / RMA decision.
