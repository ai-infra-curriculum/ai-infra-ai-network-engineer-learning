# Intra-Node Burn-In — `nvbandwidth` and `p2pBandwidthLatencyTest`

The intra-node burn-in is the floor the rest of the protocol stands on. If an NVLink lane is degraded or an NVSwitch port is misrouted, no amount of fabric correctness downstream will save you — the eight-GPU AllReduce the researchers want will serialise through the slow link, and the failure will look like a mysterious performance regression when it is really a chassis-level defect that should have been caught at acceptance. This chapter is about catching those defects deterministically.

Two tools dominate the modern DGX / HGX intra-node landscape: NVIDIA's `nvbandwidth` (the current-generation microbenchmark that supersedes several ad-hoc test tools) and the `p2pBandwidthLatencyTest` sample from `cuda-samples`. Both measure the GPU-to-GPU bandwidth matrix inside a host; they differ in what they emphasise. Use both.

Primary references:

- NVIDIA, *nvbandwidth* — [github.com/NVIDIA/nvbandwidth](https://github.com/NVIDIA/nvbandwidth). README, test list, example invocations.
- NVIDIA, *cuda-samples* `p2pBandwidthLatencyTest` — [github.com/NVIDIA/cuda-samples](https://github.com/NVIDIA/cuda-samples). Source lives under `Samples/5_Domain_Specific/p2pBandwidthLatencyTest` in the current tree. <!-- needs-research: confirm the Samples sub-path in the release available at authoring time; NVIDIA reorganised the tree in 2024. -->
- NVIDIA, *NVLink and NVSwitch* — [nvidia.com/en-us/data-center/nvlink](https://www.nvidia.com/en-us/data-center/nvlink/). Architecture; generation bandwidth claims.
- NVIDIA, *NVIDIA Collective Communications Library (NCCL) Topology* — [docs.nvidia.com/deeplearning/nccl/user-guide](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html). `NCCL_TOPO_DUMP_FILE`, how NCCL reads the intra-node topology.
- NVIDIA, *nvidia-smi topo -m* man page — [docs.nvidia.com/deploy/nvidia-smi](https://docs.nvidia.com/deploy/nvidia-smi/). The command that prints the host-side NVLink connectivity matrix.
- NVIDIA, *fabricmanager service* — [docs.nvidia.com/datacenter/tesla/fabric-manager-user-guide](https://docs.nvidia.com/datacenter/tesla/fabric-manager-user-guide/). The service that initialises NVSwitch on multi-GPU platforms.

## What the intra-node fabric actually looks like

An H100 or H200 DGX / HGX host has eight GPUs, four NVSwitch chips, and a fully-connected NVLink mesh between GPUs and NVSwitches. On GB200 / NVL72 the topology reaches further — NVLink exits the chassis and crosses a rack-level NVLink Switch. Chapter 2 of `mod-102` has the physics; the number this chapter uses is: a single H100 NVLink port is 25 GB/s unidirectional, there are 18 ports per H100, aggregate per-GPU bandwidth to the switch fabric is nominally 450 GB/s unidirectional (900 GB/s bidirectional). <!-- needs-research: cross-check the per-port and aggregate numbers against the current NVIDIA H100 / H200 / B200 specs at authoring time. -->

A correctly-wired H100 host has, between every GPU pair:

- Four separate NVLink lanes (each via a different NVSwitch chip).
- Bidirectional bandwidth **near** 900 GB/s. (The achieved number is below the theoretical line rate — expect ~700–750 GB/s in practice for `nvbandwidth`'s `device_to_device_memcpy_write_sm` test; the exact threshold depends on the platform.) <!-- needs-research: confirm the achievable measurement at the platform generation under test. -->

That matrix — eight by eight, bidirectional — is the Tier-1 artefact.

## `nvbandwidth` — modern, deterministic, scriptable

`nvbandwidth` is a C++ microbenchmark from NVIDIA that measures:

- Host-to-device and device-to-host bandwidth (pinned and pageable memory).
- Device-to-device **copy** bandwidth across NVLink / NVSwitch.
- Device-to-device **read**, **write**, and **copy** variants, SM-driven vs copy-engine-driven.
- Multi-way simultaneous transfers (all-to-all shape).

The CLI lists every test with `--list`. The two most common tests for burn-in:

```
# All GPU pairs, SM-driven write, pre- and post-pair matrix
nvbandwidth -t device_to_device_memcpy_write_sm

# Multi-way simultaneous all-to-all under copy engine
nvbandwidth -t all_to_all_write_ce
```

A typical burn-in invocation runs the full catalogue and dumps per-test results to a JSON file:

```
nvbandwidth \
  -t device_to_device_memcpy_write_sm \
  -t device_to_device_memcpy_read_sm \
  -t device_to_device_memcpy_write_ce \
  -t device_to_device_memcpy_read_ce \
  -t all_to_all_write_ce \
  -t all_to_all_read_ce \
  --json -o nvbandwidth-$(hostname)-$(date +%s).json
```

Three properties matter for burn-in.

1. **Deterministic.** The tool runs the same measurement each time, with no built-in randomness. Two runs on a healthy host should agree to within a few percent.
2. **Per-pair signal.** The matrix is per-pair, not aggregate; a single bad NVLink shows as a single row / column in the matrix rather than a lowered mean.
3. **SM-vs-CE separation.** The SM-driven and copy-engine-driven paths exercise different firmware stacks and can fail independently. A burn-in that runs only CE-driven tests will miss SM-side issues that NCCL's SM-based kernel then trips over.

### What a healthy matrix looks like

For a DGX H100 running `device_to_device_memcpy_write_sm`, abridged:

```
    GPU0    GPU1    GPU2    GPU3    GPU4    GPU5    GPU6    GPU7
GPU0   -   720.3   719.8   720.5   720.1   719.9   720.4   719.7
GPU1 721.1    -   720.6   720.9   720.2   720.8   720.0   720.3
GPU2 720.4 721.2    -   720.7   720.5   720.1   720.3   720.6
...
```

(Numbers are illustrative; your platform's reference book will state the vendor's expected floor.) The diagonal is always `-` (self-copy is meaningless). The off-diagonal is tight: every entry within a few GB/s of every other.

### What a degraded matrix looks like

```
    GPU0    GPU1    GPU2    GPU3    GPU4    GPU5    GPU6    GPU7
GPU0   -   720.3    98.7   720.5   720.1   719.9   720.4   719.7
GPU1 721.1    -    99.4   720.9   720.2   720.8   720.0   720.3
GPU2  98.1   98.9    -    99.2    98.5    98.7    98.3    98.4
GPU3 720.4 721.2    99.0    -   720.5   720.1   720.3   720.6
GPU4 720.2 720.5    98.3   720.9    -   720.1   720.4   720.7
...
```

Every pair involving **GPU2** is slow. The row and column for GPU2 drop by ~7× while the rest of the matrix is normal. This is the textbook "one GPU's NVLink interface is degraded" signature — a single NVLink lane out of four has failed, and the remaining lanes carry the load. Another classic shape:

```
    GPU0    GPU1    GPU2    GPU3    GPU4    GPU5    GPU6    GPU7
GPU0   -   720.3   720.1   720.5   180.0   180.2   180.3   180.4
GPU1 721.1    -   720.6   720.9   180.1   180.3   180.0   180.2
GPU2 720.4 721.2    -   720.7   180.2   180.4   180.1   180.3
GPU3 720.3 720.5   720.4    -   180.3   180.0   180.2   180.4
GPU4 180.0 180.1   180.2   180.3    -   720.5   720.7   720.6
GPU5 180.2 180.3   180.4   180.0   720.3    -   720.4   720.8
GPU6 180.3 180.0   180.1   180.2   720.5   720.1    -   720.7
GPU7 180.4 180.2   180.3   180.4   720.6   720.4   720.3    -
```

Four-GPU groups are internally fast, cross-group bandwidth is 4× slower. This is "one NVSwitch chip or NVSwitch port is down"; the four GPUs attached to the dead NVSwitch can still reach each other through the other three NVSwitch chips (hence 180 GB/s = 3/4 × 240 or similar). The shape is distinctive; the number does not have to be exact.

## `p2pBandwidthLatencyTest` — the complementary latency signal

`nvbandwidth`'s focus is bandwidth. `p2pBandwidthLatencyTest` from `cuda-samples` additionally measures **latency** per pair, both with and without P2P enabled. Latency is diagnostic in a way that bandwidth is not: a GPU pair whose P2P-disabled latency is normal (routed through host memory) but whose P2P-enabled latency is anomalous indicates an NVLink / NVSwitch path issue specifically, isolating it from DMA-engine or BAR-space problems.

```
make -C cuda-samples/Samples/5_Domain_Specific/p2pBandwidthLatencyTest
./p2pBandwidthLatencyTest > p2pbl-$(hostname)-$(date +%s).log
```

Representative output includes a Unidirectional Bandwidth Matrix, Bidirectional Bandwidth Matrix, and Latency Matrix. The Latency Matrix is the signal:

```
P2P=Disabled Latency Matrix (us)
   GPU 0   1   2   3   4   5   6   7
   0  2.71 9.21 9.33 9.19 9.25 9.21 9.24 9.22
   1  9.22 2.69 9.34 9.20 9.28 9.23 9.26 9.19
   ...
P2P=Enabled Latency Matrix (us)
   GPU 0   1   2   3   4   5   6   7
   0  2.70 2.07 2.09 2.08 2.11 2.10 2.09 2.08
   1  2.08 2.69 2.10 2.09 2.09 2.08 2.11 2.07
   ...
```

A healthy matrix has P2P-enabled latency ~2 µs; anything much higher (say ≥ 5 µs for a pair) suggests the P2P path is not actually crossing NVLink but is falling back through host memory. The `nvbandwidth` matrix might still look OK if the fall-back path happens to achieve similar bandwidth, so the latency matrix sometimes catches an issue the bandwidth matrix would miss.

## The companion-tool checklist

The three tools above sit inside a four-step host-level sanity check that must pass *before* the burn-in's intra-node sweep runs. This is the check-your-tools-before-you-measure step.

1. **`nvidia-smi topo -m`** — the host's reported topology matrix. Every pair should report `NV` or `NV#` (where `#` is the NVLink count); never `SYS`, `PHB`, or `PIX` for an intra-DGX pair.

   ```
   # nvidia-smi topo -m
         GPU0 GPU1 GPU2 ... GPU7
   GPU0   X   NV18 NV18 ... NV18
   GPU1  NV18  X   NV18 ... NV18
   ...
   ```

   If `nvidia-smi` reports `SYS` for a pair that should be `NV`, the NVSwitch fabric is not initialised and `nvbandwidth` will show the "wrong matrix" — fix the underlying issue before interpreting bandwidth numbers.

2. **`nvidia-smi nvlink --status`** — per-GPU NVLink status. All lanes active. No lane "Inactive" or "Disabled."

3. **`systemctl status nvidia-fabricmanager`** — on HGX / DGX systems, the fabric manager initialises NVSwitch. If this service is not running, half of the bandwidth tests will pass (CPU-routed fallbacks) but the matrix will not match the expected shape.

4. **`dmesg | grep -i nvlink`** — look for recent correctable-error or down-event log entries. One correctable error is noise; a pattern across the last few hours is a pre-fault signal.

Skipping this checklist is the most common cause of burn-in reruns: the measurement was right, the tools reported correctly, but the host was mis-initialised in a way that was fixable in minutes if caught at step 0.

## Where the thresholds come from

Thresholds for Tier 1 come from three sources, in order of authority:

1. **The vendor's acceptance report for the specific chassis.** For DGX systems this is the HCW (hardware certification worksheet) or equivalent delivered with the system. Numbers there are the floor.
2. **The published platform spec.** NVIDIA's H100 / H200 / B200 data sheets state the per-GPU NVLink bandwidth. Theoretical, but sets an upper bound and a "within N% of theoretical" criterion.
3. **The operator's prior-pod baseline.** Every pod that passed its own burn-in contributed a per-test distribution. Downward drift against the prior-pod median is a signal even if the current run technically passes the vendor floor.

The gate expression is deliberately layered:

- Hard fail: any pair below 80% of vendor-spec floor.
- Soft fail: any pair below 90% of vendor-spec floor (investigate before accepting).
- Regression: any pair below the prior-pod 10th percentile for that pair position (report; not automatic fail).

Chapter 6 formalises this — this chapter's job is to make clear the floor is not negotiable.

## Soak at the intra-node layer

Intra-node soak is cheaper than fabric soak and often skipped. Do not skip it. The failure mode it catches: an NVSwitch port that correctly runs for five minutes and then throttles under sustained thermal load. The protocol:

```
# 2-hour soak, all-to-all write under copy engine, loop
while true; do
  nvbandwidth -t all_to_all_write_ce --json -o nvsoak-$(date +%s).json
done
```

Loop for two hours. Then post-process: across the collected JSON files, compute per-pair bandwidth mean and standard deviation. Any pair whose bandwidth standard deviation exceeds 5% of its mean, or whose last 20 minutes mean drops by more than 5% from its first 20 minutes, is a thermal / stability concern worth flagging to the vendor before accepting the host. A host that drifts in the soak loop is a host that will produce intermittent collective-tail outliers at 4 a.m. three months from now.

## The intra-node topology file — NCCL's view

NCCL reads its intra-node topology from the OS and the NVIDIA runtime, and dumps a representation to disk when asked:

```
NCCL_TOPO_DUMP_FILE=/tmp/nccl-topo-$(hostname).xml \
NCCL_DEBUG=INFO \
./nccl-tests/all_reduce_perf -b 8 -e 64M -f 2 -g 8
```

The XML has `<gpu>` nodes, `<nvlink>` edges, `<nic>` nodes, and `<pci>` paths. Three correctness checks in burn-in:

- **Every GPU is listed with the expected number of NVLink peers.** (H100: 7 NVLink peers per GPU inside the chassis, via NVSwitch.)
- **Every NIC is attached to its expected PCIe root complex** and is paired with the expected GPU in the rail map.
- **`<nvlink>` counts match `nvidia-smi nvlink --status`**. If NCCL sees a different NVLink topology than `nvidia-smi` reports, there is a runtime / driver skew problem.

A broken NCCL topology file is a correctness bug that does not fail the bandwidth test; it fails the `nccl-tests` Tier-3 run with hard-to-read "Rail X not available for communicator Y" errors that waste days. Catch it at Tier 1.

## Hand-back criteria specific to intra-node

If any of the following is true, the host does not ship:

- `nvbandwidth device_to_device_memcpy_write_sm` matrix shows a row or column at < 80% of vendor floor.
- `nvbandwidth all_to_all_write_ce` shows the four-way split pattern (one NVSwitch dead).
- `p2pBandwidthLatencyTest` P2P-enabled latency exceeds vendor floor by > 20% for any pair.
- `nvidia-smi nvlink --status` reports any lane Inactive or Disabled after a fresh boot + fabric-manager restart.
- 2-hour soak drift exceeds 5% mean bandwidth loss on any pair.

The vendor engagement that follows these failures is Chapter 6's content; the signal that creates the engagement is this chapter's.

## Common failure modes

- **Fabric manager not running.** `nvbandwidth` reports bandwidth that is plausibly "fine" but 5–10× below spec. Check `systemctl status nvidia-fabricmanager` before anything else.
- **Driver version skew.** CUDA driver on the host does not match the one `nvbandwidth` was built against, and the SM-driven test fails to launch. Build `nvbandwidth` on the host from the driver's CUDA toolkit.
- **Reading an aggregate number.** Someone reports "the bandwidth test passed; the host averaged 650 GB/s" — the average is meaningless. Reading the per-pair matrix is mandatory.
- **Forgetting the direction.** `nvbandwidth`'s `write` and `read` tests measure different things. A unidirectional slow link shows up in one but not the other. Run both.
- **Confusing `device_to_device_memcpy_write_ce` with `device_to_device_memcpy_write_sm`.** CE (copy engine) and SM (shader multiprocessor) paths exercise different hardware. Run both; NCCL uses SM-driven paths for its reductions.
- **Trusting `nvidia-smi` for the full matrix.** `nvidia-smi topo -m` reports topology; it does not measure bandwidth. The matrix of `NV18` cells means "there are 18 NVLinks between these GPUs," not "they achieve full bandwidth." You still have to run `nvbandwidth`.
- **Ignoring the latency matrix.** A fast-but-high-latency pair is a path-routing issue, often through host memory fallback.

## Summary

- Tier 1 validates the NVLink / NVSwitch fabric and the GPU-to-CPU PCIe path on each host; nothing else in the protocol is reliable if Tier 1 is broken.
- `nvbandwidth` is the current-generation deterministic bandwidth microbenchmark; run SM-driven and CE-driven, write and read, pairwise and all-to-all; dump JSON.
- `p2pBandwidthLatencyTest` from `cuda-samples` adds a latency matrix that catches P2P-path issues the bandwidth tests can miss.
- `nvidia-smi topo -m`, `nvidia-smi nvlink --status`, fabric-manager status, and `dmesg` are the mandatory pre-measurement checks.
- Thresholds derive from vendor spec; prior-pod baseline drift is a secondary signal.
- A 2-hour intra-node soak catches thermal-driven NVSwitch regressions that a short run misses.
- Validate the NCCL topology XML at Tier 1 — a broken topology file fails Tier 3 later for reasons that look like fabric bugs but are host-local.
- Hand-back triggers at Tier 1 are explicit: matrix row or column below floor, 4-way split, latency floor exceeded, lane disabled, soak drift.

Chapter 3 picks up with the inter-node layer: `perftest`, the message-size / QP-count sweep, and the HCA-level signals that sit under `nccl-tests`.
