# exercise-02: `perftest` and `nccl-tests` Sweep Automation

**Estimated effort:** 2 hours

## Objective

Build the automation that drives the Tier 2 `perftest` sweep (message size × QP count × rail) and the Tier 3 `nccl-tests` sweep (collective × message size × node count) for the protocol you authored in Exercise 1. Emit machine-readable results in the schema Chapter 6's gate consumes, plus a reviewer-friendly report. The tooling is the single most-reused deliverable in the module: every pod accepted, every re-acceptance after an RMA, and every soak re-run executes this automation.

The automation is not a one-off script. It is production code. Keep it that way.

## Prerequisites

- Chapter `03-inter-node-burn-in-perftest-sweep.md` — `perftest` sweep axes, counter capture.
- Chapter `04-collective-burn-in-nccl-tests.md` — `nccl-tests` sweep axes, algbw / busbw, per-rank timing.
- Exercise 1 completed; `burn-in-protocol.yaml` and `thresholds-<platform>.yaml` exist.
- Access to **one** of:
  - A real 2-rail IB or RoCE cluster where you can run `perftest` and `nccl-tests`.
  - A 2–4 node simulator / mock-up — you can create synthetic `perftest` and `nccl-tests` output files and run the automation against them.
  - A single-node mock-up if that is all you have — fabricate the output files; the deliverable is the automation, not real numbers.

## Problem statement

### What the automation does

The automation takes:

1. The protocol file (Exercise 1).
2. The cluster inventory (hosts, HCAs per host, rails).
3. The thresholds file.
4. A sweep profile (short / standard / soak).

And produces:

1. A machine-readable `results.yaml` matching the schema in Chapters 3 and 4.
2. A per-host counter-delta file capturing HCA / switch counters before and after each run.
3. A reviewer report (`report.md`) summarising per-tier verdicts with charts (ASCII-art is fine for exercise purposes; HTML with Plotly is a stretch).
4. A log directory with full `NCCL_DEBUG=INFO` and `perftest` stdout / stderr for every run.

### Deliverables

Commit to `mod-112/exercise-02/` in your paired solutions repo:

- `sweep/run-perftest-sweep.py` (or equivalent) — Tier 2 driver.
- `sweep/run-nccl-tests-sweep.py` (or equivalent) — Tier 3 driver.
- `sweep/collect-counters.py` — the HCA and switch-side counter collection script.
- `sweep/report.py` — results → reviewer report.
- `sweep/schemas/` — the YAML / JSON schemas for results and counter files.
- `sweep/README.md` — how to run the sweeps, how to re-run on failure, how to extend for a new collective or counter.
- Sample output in `sample-runs/` for a 2-node mini-run (real or synthesised).

## Requirements

### 1. Tier 2 driver (`run-perftest-sweep.py`)

Given a host-pair list, a rail list, and the sweep axes from the protocol:

- Launch `perftest` server-side on host A for each (rail, verb) combination; then launch client-side on host B.
- Drive `-s`/`-a` for message size, `-q` for QP count, `-D` for duration. Pin `-d` and `-i` explicitly per rail.
- Run multi-rail runs in parallel (one process per rail), not sequential.
- Capture full stdout; parse the per-size bandwidth table (or JSON if `--out_json` is supported in the version pinned).
- Capture HCA counter snapshots before and after each run via `collect-counters.py`.
- Emit one row per `(host_a, host_b, rail, verb, msg_bytes, qp_count)` in the results YAML.

Edge cases the driver must handle:

- One side of the pair fails to start `perftest` (e.g., port already in use). Retry with a different port; after N retries, mark the pair as `run_failed` and continue.
- A run completes but counter capture failed. Mark the run as `counters_missing`; the gate will handle this.
- A rail's HCA is not present on both hosts. Skip that rail with a logged warning; do not crash.

### 2. Tier 3 driver (`run-nccl-tests-sweep.py`)

Given a node list, the sweep axes (collective, size, node count), and the launcher (Slurm `srun` + `pyxis` or Kubernetes MPIJob):

- For each node-count checkpoint (2, 4, 8, 16, 32, ..., N), select an appropriate subset of hosts (by rail-affinity where the protocol specifies).
- For each collective (AllReduce, AllGather, ReduceScatter, Broadcast, SendRecv) and each algorithm (auto, Ring, Tree, NVLS if available), run `nccl-tests` with full-sweep message sizes (`-b 8 -e 8G -f 2`).
- Pin `NCCL_IB_HCA`, `NCCL_SOCKET_IFNAME`, `NCCL_TOPO_FILE`, `NCCL_DEBUG=INFO`, `NCCL_DEBUG_SUBSYS=INIT,COLL,NET`. Pin all env variables that production uses.
- Capture full stdout; parse the `size count ... algbw busbw #wrong` table.
- Emit one row per `(collective, nodes, ranks, algo, msg_bytes)` in the results YAML.
- Emit a per-rank timing file by post-processing the `NCCL_DEBUG` log: rank, mean_ms, p99_ms, host, nic.

### 3. Counter collection (`collect-counters.py`)

Invoked before and after each sweep run. Reads:

- HCA sysfs counters: `/sys/class/infiniband/<hca>/ports/<port>/counters/*` and `.../hw_counters/*`.
- `ethtool -S <iface>` for RoCE.
- Switch-side counters via gNMI, UFM REST, or NetQ REST (choose per cluster).
- `mlxlink -c` and FEC histogram for every HCA port in use.

Writes JSON with a stable schema. The gate will compute deltas; the collector does not.

### 4. Reviewer report (`report.py`)

Reads `results.yaml`, renders a markdown report with:

- Tier 2: one table per (verb, host_pair, rail) showing (msg_size, bw_gbps, counter_deltas, verdict).
- Tier 3: one table per (collective, node_count) showing (msg_size, algbw, busbw, #wrong, straggler_candidates).
- Overall verdict per tier based on the thresholds file.
- ASCII-art plot of the Tier 3 busbw-vs-size curves per node count.

### 5. Schemas and version-pinning

The YAML schemas live under `sweep/schemas/`. Pin them to a schema version string; the gate (Exercise 3) will refuse unknown versions. Pin tool versions explicitly in the run outputs (`nvbandwidth @ 0.5`, `perftest @ 24.07.0`, `nccl-tests @ 2.14.1`, `NCCL @ 2.22.3`) so runs from different periods are comparable.

### 6. Reproducibility

Running the sweep twice with the same inputs must produce output that is byte-identical except for timestamps and bandwidth measurements. That means:

- No randomness in the host selection (deterministic ordering by inventory).
- No randomness in the sweep order (deterministic by schema).
- Log files named with deterministic patterns including inputs, not just timestamps.

## Starter guidance

- **Start with a single pair, single rail, single size.** Prove the automation can drive one `perftest` run end to end and parse its output. Scale up only after that works.
- **Parsing `perftest` output is annoying.** The table has consistent column headers; column widths vary across versions. Parse by header, not by fixed column positions. Keep the parser in a separate file with unit tests on sample output.
- **`nccl-tests` parses easier**; the format has been stable for years. Still unit-test the parser on sample output from your `nccl-tests` version.
- **Multi-rail parallelism is the common bug.** Running rails sequentially passes; running them in parallel exposes PCIe contention and ECMP collisions. Your driver must run in parallel to be a real Tier-2 driver.
- **Use the protocol's tool version pins.** If the protocol pins `perftest @ 24.07.0`, your sweeper refuses to run against `23.11.0`. Version drift is how burn-in regressions silently accumulate.
- **Treat "run failed" vs "run completed with fail verdict" as different states.** A failed run (tool crashed, SSH broke) is a re-run candidate; a completed run below threshold is evidence for the gate.
- **Log files are large.** `NCCL_DEBUG=INFO` on a 32-node run is tens of megabytes per rank. Compress at run end; keep a smaller `summary.log` that the reviewer report can embed.
- **Per-rank timing is a separate parse pass.** The NCCL log is noisy; filter for `NCCL INFO Rank N <collective> dur <ms>` lines (or the equivalent in your NCCL version), aggregate, and emit a clean `per-rank.jsonl` next to the main results.
- **Dry-run mode.** A `--dry-run` flag that prints what would be executed without running anything is invaluable for reviewer confidence. Add it from the start.

## Acceptance criteria

You pass if `mod-112/exercise-02/` contains:

- [ ] `sweep/run-perftest-sweep.py`: drives Tier 2 sweep end to end; parallel per rail; retry logic for transient failures.
- [ ] `sweep/run-nccl-tests-sweep.py`: drives Tier 3 sweep end to end across node counts and collectives.
- [ ] `sweep/collect-counters.py`: captures HCA sysfs, `mlxlink`, FEC, and switch-side counters before / after each run.
- [ ] `sweep/report.py`: produces a reviewer report from `results.yaml`.
- [ ] `sweep/schemas/`: committed schemas, versioned.
- [ ] `sample-runs/` containing output from at least one small run (real or synthesised) showing the full chain of result files.
- [ ] `sweep/README.md`: operator-facing — how to run, how to retry, how to extend.
- [ ] Deterministic behaviour under repeated invocation (bit-for-bit modulo timestamps and measured bandwidths).
- [ ] Any factual claim or threshold invoked that cannot be verified is marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Soak mode.** Add `--profile soak` that extends each run to the duration from the protocol's `soak` section and post-processes the result into a drift table.
- **Straggler-ID integration.** Emit a `straggler-candidates.yaml` from the per-rank timing, following the protocol's flagging rule (e.g., 1.3× fleet median across ≥ 100 steps). This output feeds the gate directly.
- **Isolation re-run automation.** Given a `straggler-candidates.yaml`, automatically re-run the Tier 3 sweep excluding the flagged hosts and compare fleet-median to baseline.
- **HTML report with Plotly.** Upgrade `report.py` to emit `report.html` with interactive busbw-vs-size curves.
- **Prometheus export.** Push the sweep results to Prometheus as point-in-time series so the `mod-109` SLI catalogue sees the burn-in's acceptance numbers as baseline samples.
- **CI integration.** Wrap the whole sweep in a `make burn-in` target that a CI runner can execute against a lab pod on a schedule.

## Submission format

Commit to your paired solutions repo as `mod-112/exercise-02/`:

- `sweep/run-perftest-sweep.py`
- `sweep/run-nccl-tests-sweep.py`
- `sweep/collect-counters.py`
- `sweep/report.py`
- `sweep/schemas/`
- `sample-runs/<pod-identifier>/` with results, logs, counter files, per-rank timing, report
- `sweep/README.md`
- Optional stretch files under `stretch/`
