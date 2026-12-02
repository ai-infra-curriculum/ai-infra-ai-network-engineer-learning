# Cross-Layer Correlation — From "Training Is Slow" to "Port 17 on Leaf-07"

The SLI catalogue (Chapter 2) and the pipelines (Chapters 3–5) are necessary. They are not sufficient. The on-call engineer at 3 a.m. does not receive a signal that reads "port 17 on leaf-07 is bad"; the signal is "step time on job `llama-70b-pre-a1` is 1.9× baseline for the last 20 minutes." The remaining work — and the actual engineering payoff of the module — is **correlation**: following the signal through the layers until it points at a specific device.

This chapter is the walk. The deliverable is a repeatable, documentable correlation protocol that lives in the dashboard and in the runbook so the next on-call rotation, or a new engineer, can execute it without re-deriving the trail.

Primary references:

- Google SRE Book, Chapter 12 "Effective Troubleshooting" — [sre.google/sre-book/effective-troubleshooting](https://sre.google/sre-book/effective-troubleshooting/). The structured-reduction framework.
- NCCL profiling plugin README — [github.com/NVIDIA/nccl/tree/master/ext-profiler](https://github.com/NVIDIA/nccl/tree/master/ext-profiler).
- PyTorch Flight Recorder documentation (`TORCH_NCCL_DUMP_ON_TIMEOUT`) — [pytorch.org/docs/stable/distributed.html](https://pytorch.org/docs/stable/distributed.html).

## The correlation question, formally

Given:

- A **symptom** — usually a value of one or more end-to-end SLIs: NCCL collective-tail (5.1), step time, throughput.
- A **time window** — the symptom's start and current duration.
- The full catalogue from Chapter 2, labelled consistently across the pipelines from Chapters 3–5.

Produce:

- A **specific root-cause device + knob** — a port, a NIC, a switch, a tenant, or a workload rank.
- A **supporting chain** — the sequence of correlated SLIs that justifies the conclusion.
- An **evidence bundle** for post-mortem — snapshots, flow records, INT reports, trace logs.

The chapter is the method.

## The layered mental model

Correlation is a **layered reduction**: you start at the end-to-end layer where the symptom is visible, and narrow — layer by layer — until a single device is implicated. The layers:

```
┌──────────────────────────────────────────────────────────┐
│ L5 — Collective (NCCL)                                   │
│       • Which collective? Which rank? Which message size?│
│                                                          │
│       ├── L4 — Host (NIC + GPU + OS)                     │
│       │        • Which NIC? Which QP? Which GPU?         │
│       │                                                  │
│       │        ├── L3 — Transport / congestion control   │
│       │        │        • Which priority / TC? ECN / PFC?│
│       │        │                                         │
│       │        │        ├── L2 — Link integrity          │
│       │        │        │        • CRC / symbol / FEC    │
│       │        │        │        • Which cable / optic?  │
│       │        │        │                                │
│       │        │        │        └── L1 — Physical       │
│       │        │        │                 • Specific port│
│       │        │        │                   on specific  │
│       │        │        │                   leaf         │
└──────────────────────────────────────────────────────────┘
```

A skilled on-call engineer moves through the layers in roughly 10–15 queries. A trained correlation dashboard makes most of those queries a single click.

## The signal pivot table

The engineering artefact at the heart of the chapter is a **pivot table** that maps each symptom to the SLIs that most commonly explain it, with the dashboard pivot each requires. This is the dashboard-level view of "what to click next":

| Symptom (L5) | Most likely L4 cause | Most likely L3 cause | Most likely L2 cause | Most likely L1 cause |
|---|---|---|---|---|
| NCCL `allreduce_perf` tail-latency up on one rank | NIC CNP / discards on that rank's NIC | PFC pause on TC3 on that rank's rail | CRC / FEC on the host-to-leaf cable | Specific optic degraded |
| NCCL hang | Dropped completion on one NIC QP (`cqe_error`) | PFC watchdog storm on the path | Link flap (1.1) between two leaves | Cable seat / BER spike |
| Pod-wide step-time up by 10–20% | Elevated PFC on compute spine | WRED misconfigured after a config change | Rare (not a single-link symptom) | Rare |
| One rail slow, others fine | DCGM NVLink replay on hosts attached to that rail | PFC on leaves of that rail; AR reroutes | Faulty uplink cable between leaf and spine | Specific transceiver |
| Checkpoint restore 2× slow | Storage-NIC drops on the compute-side NICs | PFC pause on TC1 (storage class) | Marginal link to storage leaf | Storage-side cabling |
| Per-tenant slow | Not L4 | Tenant's TC mapping misconfigured | — | — |

Each row tells the on-call rotation **which panels to click in the dashboard** when the top-row SLI fires.

## The reference correlation walk

Specific scenario — the running example the rest of the chapter uses:

> **Symptom (3 a.m., Monday).** NCCL `allreduce` p99 across comm `train-llama70b-a1` has risen from a baseline median of 55 ms to 110 ms for the last 25 minutes on message size 1 GB. The symptom started at `03:11 UTC`. 1024 ranks, Spectrum-X RoCE compute fabric, rail-optimised, 8 rails × 128 leaves.

### Step 1 — Confirm the symptom in the end-to-end layer

Query the `coll_allreduce_latency_seconds` series for `comm="train-llama70b-a1"`, `msg_bucket="1GB"`, computed as the 99th percentile over 1-minute windows.

PromQL:

```
histogram_quantile(0.99,
  sum by (le) (
    rate(coll_allreduce_latency_seconds_bucket{
      comm="train-llama70b-a1", msg_bucket="1GB"
    }[5m])
  )
)
```

Confirm the step function at `03:11`. Note: `median` up 2×, `p99` up 2×, `p99.9` up 3×. This profile is *tail-driven*: the mean worsened, but the tail worsened more. Almost always means *one rank is slow* and the AllReduce ring is waiting for it.

### Step 2 — Identify the slow rank (L5 → L4)

NCCL's profiler plugin API exposes per-collective, per-rank completion timing. If not already in the pipeline, the simpler surface is the NCCL debug log (`NCCL_DEBUG=INFO`, with `NCCL_DEBUG_SUBSYS=COLL`) which emits lines like:

```
NCCL INFO <ts>  Rank 173 allreduce dur 101.2 ms  ring 0  step 4082
NCCL INFO <ts>  Rank 174 allreduce dur 54.8  ms  ring 0  step 4082
NCCL INFO <ts>  Rank 173 allreduce dur 98.7  ms  ring 0  step 4083
```

The pattern — rank 173 consistently 2× the ring mean, over hundreds of steps — identifies the straggler. On production fabrics, the NCCL profiler plugin emits this into a Prometheus series `coll_allreduce_rank_latency_seconds{rank=…}` directly.

**Result after Step 2:** rank 173.

### Step 3 — Map the rank to the host and NIC (L4)

Rank 173 → (host, GPU, NIC). This mapping comes from the scheduler (Slurm job assignment, Kubernetes pod placement, `MPI_HOST_FILE`). The mapping must be *in the schema*; a label like `host="dgx-22" gpu="5" nic="mlx5_3"` on `coll_allreduce_rank_latency_seconds` makes this step one query.

**Result after Step 3:** host `dgx-22`, GPU 5, NIC `mlx5_3`.

### Step 4 — Check the host-side SLIs (L4)

Scan Family 6 SLIs on `dgx-22` for the last 30 min:

- `gpu_nvlink_replay_errors_total{host="dgx-22", gpu="5"}` — nonzero? No.
- `gpu_pcie_replay_counter{host="dgx-22"}` — nonzero? No.
- `host_nic_cnp_sent_total{host="dgx-22", nic="mlx5_3"}` — nonzero? **Up 100× vs baseline.** (This is the NIC telling the sender to back off.)
- `host_nic_rp_cnp_handled_total{host="dgx-22", nic="mlx5_3"}` — this *receives* CNPs when *this NIC's QPs* are the sender being told to back off. **Up 50×.**

Observation: the NIC is both sending and receiving far more CNPs than baseline. The fabric is marking its traffic heavily. The GPU itself is healthy.

**Result after Step 4:** the fabric path to / from `mlx5_3` is in a heavy-congestion state. Rule out "GPU slow" and "NIC broken"; proceed to L3.

### Step 5 — Check the transport layer (L3)

The NIC `mlx5_3` has a specific NIC-to-leaf link. The rail mapping is a static artefact owned by `mod-106`. Assume `dgx-22 nic=mlx5_3` sits on `rail=3` and is attached to `leaf-rail3-07`, port `Ethernet17`.

Now drill into `leaf-rail3-07`:

- `fabric_pfc_pause_duration_ns{switch="leaf-rail3-07", port="Ethernet17", prio="3"}` — **1.2 s of pause per minute** (catalogue threshold: critical is > 10 ms / min). The port has been in PFC XOFF for a *fifth* of every minute.
- `fabric_ecn_marked_ratio{switch="leaf-rail3-07", port="Ethernet17", prio="3"}` — 20%. (Catalogue threshold: normal < 5%.) The WRED engine is marking aggressively.
- `fabric_in_discards_total{switch="leaf-rail3-07", port="Ethernet17", prio="3"}` — zero. (Lossless priority holds; good.)
- `fabric_pfc_watchdog_storm_total{switch="leaf-rail3-07", port="Ethernet17"}` — zero.

Observation: this port is in "PFC-hot" territory. Classical DCQCN would say the WRED curve is undersized (`mod-107` Chapter 2 Step 3). But — before we conclude "re-tune WRED" — check whether the load is anomalous. Is *every* port on `leaf-rail3-07` in this state, or just `Ethernet17`?

**Result after Step 5:** the port is pause-heavy, ECN-hot. Proceed to isolate: only this port or all ports.

### Step 6 — Blast-radius check — scoping the anomaly

Query across all ports on `leaf-rail3-07` for the same 30-min window:

```
topk(10, sum by (port) (
  rate(fabric_pfc_pause_duration_ns{
    switch="leaf-rail3-07", prio="3"
  }[5m])
))
```

Returned:

```
Ethernet17  1.2e9  (the one we found)
Ethernet3   3.5e7
Ethernet9   2.8e7
Ethernet1   2.1e7
... (all others <1e7)
```

`Ethernet17` is 30× the next-worst port on this leaf. Not a leaf-wide congestion; not a spine issue. One port.

**Result after Step 6:** the anomaly is localised to `leaf-rail3-07` `Ethernet17`.

### Step 7 — L2 / L1 — is the port physically degraded?

Pull Family 1 SLIs on the same port:

- `fabric_crc_error_rate_per_1e9{switch="leaf-rail3-07", port="Ethernet17"}` — **35**. (Threshold: critical > 10.)
- `fabric_symbol_error_rate{switch="leaf-rail3-07", port="Ethernet17"}` — ~10⁻⁸. (Threshold: critical > 10⁻⁹.)
- `fabric_rs_fec_corrected_rate{switch="leaf-rail3-07", port="Ethernet17"}` — **100× baseline.**
- `fabric_rs_fec_uncorrectable_total{switch="leaf-rail3-07", port="Ethernet17"}` — 5 events in the last 30 min.
- `fabric_link_down_total{switch="leaf-rail3-07", port="Ethernet17"}` — 0. No flap yet.

Observation: the port is **about to fail**. The optic or cable is degraded; the FEC is corrective-but-close-to-exhausted; the *symptom* is appearing as transport-level PFC because dropped-and-retransmitted packets at the NIC are producing incast at the port.

**Result after Step 7:** optic / cable on `leaf-rail3-07` `Ethernet17`. The on-call action: move traffic off the port (if the fabric supports graceful port drain — on Spectrum-X, `nv action turn off interface swp17`), schedule the optic replacement, document the incident.

### Step 8 — Verify after action

After moving traffic off the port:

- Rank 173's `coll_allreduce_rank_latency_seconds` returns to baseline within 2 minutes.
- Fabric-wide `allreduce p99` returns to 55 ms median within 5 minutes.
- Incident closed; port replacement scheduled.

Total elapsed on-call time with the correlation dashboard: 10–15 minutes. Without it: often 2–4 hours, and the path to the root cause is hunt-and-peck.

## The correlation protocol, generalised

The walk above is a specific instance of a general protocol. Formalise:

1. **Confirm symptom** — end-to-end SLI (5.1), bound the time window.
2. **Identify the straggler** — per-rank collective timing. Produces a specific rank.
3. **Map rank → host / NIC / GPU** — from the scheduler's placement artefact.
4. **Check host-side (Family 6)** — rule in or out GPU-side pathology.
5. **Check L3 transport** — PFC / ECN / CNP on the attached leaf port and its priority. Determine whether the fabric is in congestion.
6. **Scope blast radius** — is it one port, one leaf, one rail, the spine, the pod?
7. **Check L2 / L1 (Family 1)** — are there physical-layer causes on the implicated ports?
8. **Take action and verify** — remediate, confirm SLI return to baseline, document.

Each step has a specific dashboard panel in a well-built fabric observability stack. The chapter's engineering deliverable is wiring those eight steps into a dashboard family with shared time cursor and shared label pivot.

## Correlation with flow telemetry

The protocol above uses Chapter 2's SLIs only. If the symptom cannot be resolved there — the per-port counters look clean but the collective is still slow — the next tier of evidence is **flow telemetry** from Chapter 5:

- **INT reports** on the suspect rail. For the 5 minutes around the symptom window, extract packets whose source NIC matches the implicated host. Per-hop queue depth and hop latency will show whether a *specific hop* has elevated transit time. INT gives the per-hop breakdown that the per-port counters do not.
- **sFlow top talkers** on the suspect leaves. Is there a tenant or a background flow (a checkpoint, a garbage-collect, a dataset-pre-stage pass) that is competing?
- **WJH / mirror-on-drop** on the leaf. For a persistent discard, the mirrored header tells you the tuple that was dropped.

When flow telemetry supplements rather than replaces per-port, this is the use case.

## Correlation at the dashboard level

A production fabric observability dashboard has, at minimum, these panels linked by a shared time cursor:

1. **End-to-end**. Per-job `allreduce p99`, step time, token/s if it exists.
2. **Per-rank**. Straggler list — top-10 ranks by collective-latency outlier count.
3. **Per-rail**. Fabric SLI heatmap — `leaf × port` with PFC pause duration and ECN marks as color.
4. **Per-port drill**. On click of a port cell: all Family 1 + Family 2 + Family 3 SLIs over time.
5. **Per-host drill**. On click of a host row: DCGM + NIC hw_counters.
6. **Flow panel**. On click of a port / host: sFlow top talkers, WJH events, INT reports if available.

Grafana builds this with dashboard variables (`$job`, `$rail`, `$leaf`, `$port`). The key design discipline is that *every panel joins on the common labels* (`pod`, `rail`, `switch`, `port`, `priority`, `host`, `nic`) — which is why Chapter 4 insists on the common-label schema.

## Two commonly confused symptoms

### "Everything got slower" vs "one rank got slower"

A pod-wide step time rise usually looks like NCCL `p99` up on *every* comm, not one. The straggler-identification step (2) returns no clear outlier. This is a different class of incident — a WRED config regression, an upstream slow-drain on the storage overlay (TC1 crossing into TC3 if isolation failed, `mod-107` Chapter 4), a transient DCQCN mistune after a firmware push. The reduction follows a different path: skip to Step 5 directly, check PFC fabric-wide, correlate with recent configuration changes.

### "A collective hangs" vs "a collective is slow"

Different SLIs. SLI 5.1 is slow (tail up but not infinite); SLI 5.2 is hang (no progress for N seconds). A hang is usually L2 (link flap mid-collective) or L4 (NIC QP in error state, a `cqe_error` event). A slow is usually L3 (congestion) or L1 (marginal optic driving upstream incast as above). Your dashboard should alarm on hang separately — zero tolerance; immediate page — and keep the slow-collective investigation on the lower-severity track.

## The three correlation anti-patterns

1. **Pivot on IP address, not rank.** RoCE 5-tuples are ephemeral; ranks are stable. If your pipeline keys on IP, you lose rank identity on every job restart. Always carry `rank`, `comm`, and `job_id` labels.
2. **One dashboard per layer.** "Fabric dashboard" and "GPU dashboard" and "NCCL dashboard" with no shared time cursor and no shared label set is the Chapter 3 "silent telemetry gap" seen through the dashboard. The correlation walk should live on *one* dashboard.
3. **Correlation written as a long runbook but not as a dashboard.** If the dashboard does not automate steps 1–7 above, Step 8 ("verify") still works but every incident is a from-scratch SQL exercise. Automate.

## Summary

- **The correlation problem.** The signal arrives at the end-to-end layer (slow training, slow collective); the cause is often one port, one NIC, or one cable. The chapter's deliverable is a reproducible protocol that walks the layers.
- **The eight-step protocol.** Symptom → straggler → host/NIC → host-side SLIs → L3 transport → blast-radius scope → L2/L1 integrity → act + verify.
- **The dashboard binding.** Each step is a panel; the panels share labels and a time cursor. Grafana dashboard variables for `$job`, `$rail`, `$leaf`, `$port` wire the drill-down.
- **Flow telemetry supplements** when the per-port reduction cannot localise. INT for per-hop breakdown; sFlow for top-talker; WJH for drop-attribution.
- **Common confusions.** Pod-wide slow vs rank-local slow are different reductions. Slow vs hang are different SLIs and different reductions.
- **Anti-patterns.** IP as pivot (use rank); one dashboard per layer (one dashboard shared); runbook-only correlation (automate into the dashboard).

Chapter 7 closes the ownership boundary — the SLI catalogue this module produces is delivered to the `ai-infra-sre` peer, who promotes a subset to SLOs. This chapter's correlation protocol is one of the handoff-doc appendices.
