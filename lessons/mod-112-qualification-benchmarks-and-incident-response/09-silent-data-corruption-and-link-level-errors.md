# Silent Data Corruption and Link-Level Errors — DCGM XIDs, HCA Counters, FEC

Hangs and microbursts are loud: training stops, the pager fires, operators have a clear symptom. Silent data corruption (SDC) is the opposite. Training keeps running. The loss curve looks almost normal, except the "almost" is a slow divergence that only becomes obvious after enough wall-clock to burn weeks of compute. SDC is the failure mode this role most has to prevent — and the hardest one to attribute, because by the time the symptom is clear, the fault may have been active for days.

This chapter is the triage protocol for SDC and the link-level errors that often accompany it. The three signal sources: DCGM XIDs for GPU-side faults, HCA / NIC counters for fabric-side faults, and FEC counters for physical-layer faults. The output is a joint SRE + vendor engagement — this is the incident class where the vendor almost always has to be in the loop, because the remediation is an RMA, a firmware update, or a hardware replacement.

Primary references:

- NVIDIA, *NVIDIA Data Center GPU Manager (DCGM)* — [developer.nvidia.com/dcgm](https://developer.nvidia.com/dcgm). DCGM user guide and the XID catalogue.
- NVIDIA, *XID Errors* — [docs.nvidia.com/deploy/xid-errors/latest](https://docs.nvidia.com/deploy/xid-errors/latest/analyzing-xid-catalog.html). The authoritative XID-to-fault mapping (also published as the "Xid Catalog").
- NVIDIA, *NVIDIA System Management Interface* — [docs.nvidia.com/deploy/nvidia-smi](https://docs.nvidia.com/deploy/nvidia-smi/). `nvidia-smi dmon`, `--query-retired-pages`.
- NVIDIA, *DCGM Diagnostics* — [docs.nvidia.com/datacenter/dcgm/latest/dcgm-user-guide/dcgm-diagnostics.html](https://docs.nvidia.com/datacenter/dcgm/latest/dcgm-user-guide/dcgm-diagnostics.html). `dcgmi diag -r 3`, the deep validation suite.
- NVIDIA, *mlxlink* — [docs.nvidia.com/networking/display/mlnxofedv](https://docs.nvidia.com/networking/display/mlnxofedv/). HCA physical-layer diagnostic.
- IBTA, *PortCounters / PortRcvErrorDetails / PortXmitDiscardDetails* — IBA Volume 1. [infinibandta.org/ibta-specification](https://www.infinibandta.org/ibta-specification/).
- IEEE 802.3bs — 200G/400G FEC specifications (RS(528,514) FEC definition). [standards.ieee.org/standard/802_3bs-2017](https://standards.ieee.org/standard/802_3bs-2017.html).
- Hochschild, P. H. et al. (Google), *Cores that don't count*, HotOS 2021 — foundational industry paper on silent corrupt-execution events in hyperscale fleets. [sigops.org/s/conferences/hotos/2021/papers/hotos21-s01-hochschild.pdf](https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s01-hochschild.pdf).
- Meta Research, *Silent Data Corruptions at Scale* (Dixit et al., 2021) — complementary industry paper. [arxiv.org/abs/2102.11245](https://arxiv.org/abs/2102.11245).

## What SDC looks like at training time

Silent data corruption on a training pod manifests as one or more of:

1. **Loss curve divergence.** The loss stops decreasing, or ticks up at random intervals, or diverges after thousands of steps of stable training. One rank's gradient was wrong; the parameter update that followed was wrong; the next forward pass was slightly wrong; eventually the model loses coherence.
2. **NaN or Inf in gradients.** A specific rank reports a NaN gradient. PyTorch / training frameworks catch this and typically halt the job, but on a sensitive pod the NaN may originate elsewhere and propagate silently.
3. **Checkpoint-to-checkpoint divergence.** Two runs from the same initial checkpoint on nominally identical pods diverge — one makes progress, the other does not. If the fabric is the same and the data is the same, something between the two pods is corrupting results.
4. **`nccl-tests` `#wrong` non-zero.** A collective's correctness check (Chapter 4) fails. This is SDC detected by the tool directly.
5. **DCGM XID event.** The GPU driver reports an XID; depending on the number, the fault is correctable, uncorrectable, or compute-affecting.

Of the five, only (5) is loud — the others require vigilance. The role depends on monitoring that surfaces (1)–(4) *before* they compound.

## DCGM XIDs — the GPU-side catalogue

DCGM (NVIDIA Data Center GPU Manager) is the production monitoring surface for NVIDIA GPUs. It exposes device telemetry (utilisation, memory ECC, temperature, power, NVLink errors) and event telemetry (XIDs) through a stable API. The XID — eXchange of Information Device-event — is the kernel-reported fault code for a GPU event. The catalogue is maintained by NVIDIA; the key classes relevant to SDC:

| XID | Name (approximate) | Class |
|---|---|---|
| 13 | GR Exception | Compute kernel fault; sometimes uncorrectable. |
| 31 | GPU Memory Page Fault | Memory access violation; often user code, sometimes hardware. |
| 43 | Reset Channel Verify Fault | Channel reset; indicative of hardware issue. |
| 48 | Double Bit ECC Error | Uncorrectable memory ECC. SDC adjacent. |
| 63 | ECC page retirement scheduling complete | ECC page retired; correctable, but the page is now gone. |
| 64 | ECC page retirement scheduling fail | ECC page could not be retired; worse than 63. |
| 74 | NVLink Error | NVLink-level issue; may be correctable or uncorrectable. |
| 79 | GPU has fallen off the bus | Catastrophic; GPU is unreachable. |
| 92 | High single-bit ECC error rate | Warning — many correctable errors; likely precursor to 48. |
| 94 | Contained ECC error | Uncorrectable error contained; GPU remains functional for other work. |
| 95 | Uncontained ECC error | Uncorrectable error uncontained; GPU unreliable. |

This is a selection; the authoritative catalogue is NVIDIA's Xid Errors document on `docs.nvidia.com/deploy/xid-errors`, which is the source of record because specific XID numbers and their containment / severity classifications evolve across driver releases.

### Reading XIDs

DCGM-exporter emits XIDs as events in a time series:

```promql
dcgm_xid_errors_total{gpu="5", host="dgx-022"} offset 30m
```

Also readable from `dmesg`:

```
# dmesg | grep -i xid
[123456.789] NVRM: Xid (PCI:0000:3b:00): 48, pid=12345, Row Remap Failed
```

For burn-in and incident triage the signal is **any non-zero XID in the time window of concern**. XIDs are not noise — they are hardware events. Even "correctable" XIDs matter because they are precursors.

### XID response matrix

| XID class | Action |
|---|---|
| 13, 31, 43 (software-adjacent) | Review user code; re-run; XID may be driver / framework. If reproducible and user code is innocent, escalate. |
| 48, 63, 64, 92, 94, 95 (ECC) | ECC uncorrectable or high correctable rate. Drain host; run `dcgmi diag -r 3`; if diag confirms, RMA GPU. |
| 74 (NVLink) | Drain host; run `nvbandwidth` on affected pair; `mlxlink` on NVSwitch; may require reseat or RMA. |
| 79 (fallen off bus) | Immediate drain; power-cycle host; if persists, chassis RMA. |

Every XID is also a signal that the pod's burn-in protocol missed something — at acceptance, `dcgmi diag -r 3` should have cleared the GPU. If a 48 appears a month after acceptance, the fault developed in operation; Chapter 10's gate-promotion step may need a soak extension.

### `dcgmi diag -r 3` — the deep diagnostic

```
dcgmi diag -r 3
```

Runs the deepest DCGM diagnostic suite (hours per GPU; the `-r 3` level is "long-form"). Catches:

- GPU memory bit-flip patterns.
- ECC error density.
- NVLink lane health.
- GPU memory bandwidth floor.
- Compute correctness (matrix-multiply checks).

Used in two contexts:

- **At acceptance** — part of Tier 1 if your protocol includes it (many do).
- **At SDC triage** — the diagnostic used to confirm a suspected GPU-side fault before RMA.

The output is pass / fail per test with a timing and error summary. A failed `dcgmi diag -r 3` is strong evidence; vendor engagements are much faster with this result attached.

## HCA / NIC counters — the fabric-side signal

Fabric-side SDC is less common than GPU-side, but real: a corrupted packet that made it past CRC (rare but non-zero probability under failed FEC or under multi-bit errors), a QP in a subtly wrong state, a DMA into the wrong buffer. The signals:

### The IB counter catalogue relevant to SDC and link errors

| Counter | What it is | SDC signal |
|---|---|---|
| `symbol_error_counter` | PHY-layer symbol error pre-FEC | Non-zero over hours → cable / optic degrading. |
| `port_rcv_errors` | Generic receive error, post-FEC | Non-zero → packet failed decode after FEC; packet dropped or (if it made it through) potentially corrupt. |
| `port_rcv_remote_physical_errors` | Remote physical errors | Non-zero → the other end is seeing symbol errors. |
| `local_link_integrity_errors` | LLI events | Non-zero → marginal link; precursor to a flap. |
| `link_downed` | Count of link-down events | Should be 0 outside maintenance windows. |
| `port_rcv_discards` / `port_xmit_discards` | Packets discarded | Non-zero → buffer full or pause violation. |
| `port_rcv_switch_relay_errors` | Relay errors | Routing / SM issue. |
| `vl15_dropped` | Management-plane drops | SM traffic lost; indirect fault. |

### The RoCE counter catalogue relevant

In addition to the IB counters above (many apply equivalently on RoCE), per the mlx5 driver:

- `rx_crc_errors` — CRC error at the HCA; the packet is dropped. Zero expected.
- `rx_discards_phy` / `tx_discards_phy` — physical-layer discards.
- `fec_uncorrectable_phy_blocks` — FEC uncorrectable; packet is discarded at the receiver.
- `fec_correctable_phy_blocks` — FEC-corrected; non-zero is normal but rising rate is a signal.
- `req_cqe_error`, `resp_cqe_error` — completion queue error events.
- `np_cnp_sent`, `rp_cnp_handled` — congestion notification counters (not SDC-specific).

### Reading them

```
# Full snapshot of a port's counters
cat /sys/class/infiniband/mlx5_3/ports/1/counters/*       > ibc.txt
cat /sys/class/infiniband/mlx5_3/ports/1/hw_counters/*    > hwc.txt
ethtool -S enp177s0f0np0                                  > eth.txt
```

The incident-level question: has any counter accumulated during the window of concern?

A specific pattern that *is* SDC-adjacent on the fabric side:

```
symbol_error_counter:        delta 15,432 over 24 hours
port_rcv_errors:              delta 1,247 over 24 hours
fec_uncorrectable_phy_blocks: delta 18 over 24 hours
```

The 18 FEC uncorrectable blocks mean 18 packets were discarded after FEC. Those packets were also potentially *slightly corrupted* if the error pattern was close to but outside the FEC's correction capability — typically in modern RS FEC this is caught, but it is not zero probability. More relevant: the link is marginal and about to get worse. Any FEC uncorrectable is a reason to open a vendor engagement.

### FEC uncorrectable blocks — the hard floor

For 400G Ethernet (IEEE 802.3bs) and modern IB, Reed-Solomon FEC (typically RS(544, 514) on 400G EDR / NDR, or RS(528, 514) on earlier generations) corrects most bit errors. Uncorrectable blocks indicate the BER has risen beyond the FEC's correction capability. The IEEE 802.3bs target is a post-FEC BER of 1e-13 or better; uncorrectable blocks are the direct observable.

Reading the FEC counter on the HCA:

```
# Query over the port
mlxlink -d /dev/mst/mt4125_pciconf0.1 -c
# Or raw through sysfs:
cat /sys/class/infiniband/mlx5_3/ports/1/hw_counters/fec_uncorrectable_phy_blocks
```

On the switch (gNMI OpenConfig):

```
gnmic -a leaf-rail0-r20:57400 get \
  --path "/interfaces/interface[name=Ethernet17]/ethernet/state/counters/fec-uncorrectable-blocks"
```

The matched HCA + switch reading is the strongest SDC-adjacent signal. If both sides see uncorrectables on the same link, the link is physically bad.

## Link retrain events — the precursor

A link that retrains is a link that momentarily dropped carrier and re-negotiated. Modern optics and cables retrain occasionally without any observable issue; a pod seeing dozens of retrains per day is a pod with a marginal link.

Where retrain events surface:

- Switch log — IOS / NOS / Cumulus syslog: "Interface Ethernet17: link state down → up (retrain)".
- `dmesg` on the host — mlx5 driver logs retrain and link-up events.
- `mlxlink -c` physical layer status.

Thresholds:

- 0 retrains per day — healthy.
- 1 retrain per day — notice; investigate at the next change window.
- ≥ 2 per day — open a ticket; this link will fail soon.
- Repeated retrain pattern per hour — halt traffic; replace cable / optic.

## The triage sequence

### Step 0 — Confirm SDC vs other hypothesis

The symptom entering triage can be any of:

- A DCGM XID appeared in the fleet.
- A `nccl-tests` `#wrong` fired during a sweep.
- A training job's loss diverged (SRE peer's signal).
- An HCA / NIC counter regression surfaced in monitoring.

First, confirm the hypothesis: do you have multiple independent signals, or just one? One XID on one GPU is a stop-ship; one non-zero FEC uncorrectable block is also a stop-ship; a loss divergence without any hardware signal is a different triage (framework, data, user code).

### Step 1 — Capture a frozen snapshot

Before anything changes state, snapshot:

- Full `dcgm_xid_errors_total` time series for the time window.
- Full HCA counter sysfs dump across all HCAs on affected hosts.
- Full switch counter dump for affected ports.
- `dmesg` tails from affected hosts.
- NCCL logs from the affected training job.
- Loss / step-time series from the training job.

The snapshot is the evidence packet for the vendor. Without it, the vendor engagement opens with "we noticed something, please help"; with it, the vendor engagement opens with "here is the signal, here is the window, here is the suspect host — triage within your escalation SLA."

### Step 2 — Attribute to a specific device

Walk the evidence to one or more specific devices:

- XID → specific GPU on specific host.
- FEC uncorrectable blocks → specific port on specific link.
- `#wrong` → specific collective, specific rank set; map to NIC via rank-to-NIC map.
- Loss divergence → specific rank's gradient history; map to GPU.

If the attribution is not one specific device, keep walking. SDC with no device attribution is SDC that will re-occur.

### Step 3 — Quarantine

Immediately drain the suspect host from the scheduler:

```
# Slurm
scontrol update NodeName=dgx-022 State=DRAIN Reason="SDC suspect; see ticket INC-2026-1202-0147"

# Kubernetes
kubectl cordon dgx-022 && kubectl drain dgx-022 --ignore-daemonsets
```

The host is in quarantine until the triage completes. Do not leave it running "to collect more data" unless the fault is intermittent and reproduction is the goal — more SDC on a live host means corrupting more training work.

### Step 4 — Deep diagnostic

Run `dcgmi diag -r 3` on the quarantined host. Expect it to take 20 minutes to 2 hours per GPU. On completion:

- **Diag passes, no failures** — the fault was transient or external (fabric / software). Return to evidence; the problem may not be host-local.
- **Diag fails specific GPU** — GPU is confirmed faulty; RMA path.
- **Diag fails memory tests** — ECC or DRAM; RMA path; possibly recoverable via page retirement, depending on severity.
- **Diag fails NVLink tests** — chassis-level NVSwitch issue; may be fixable by firmware; may require chassis replacement.

For fabric-side faults, the `mlxlink` + FEC histogram is the equivalent "deep diagnostic." A healthy FEC histogram has a sharp peak at low error counts; a degraded one has a heavy tail. Capture the histogram at triage time and after any remediation.

### Step 5 — Vendor engagement

The ticket to the vendor includes:

- Evidence packet from Step 1.
- Device attribution from Step 2.
- Diagnostic results from Step 4.
- The specific ask: RMA, firmware investigation, root-cause analysis.
- Timeline: when the host was accepted, when the first signal surfaced, what the pod has run between.

Vendor engagements on SDC are slower than microburst engagements (microburst → tune and verify; SDC → replace hardware). Expect days, not hours.

### Step 6 — Re-acceptance

A host that was quarantined and received a hardware remediation (RMA, cable replacement, firmware update) does not automatically return to the fleet. It runs the burn-in protocol again — intra-node, inter-node, collective — before re-joining. The re-acceptance is the gate against "the vendor said it's fixed; it isn't."

For a RAM replacement or GPU replacement, run at minimum:

- Full Tier 1 sweep on the replaced device.
- `dcgmi diag -r 3` clean.
- 2-hour soak under full load.
- One full collective run with the pod.

Then and only then is the host returned to the scheduler.

## Loss-curve divergence without a hardware signal

Sometimes the loss curve diverges and no hardware signal is visible. Possible causes:

- **Framework / training stack bug.** Reproduce with the vendor's reference implementation; if the reference does not diverge, the user stack is suspect.
- **Data corruption upstream.** The dataset has a bad shard; checksum the shards.
- **Numerical precision edge case.** Mixed-precision overflow on one rank; verify with FP32 fallback.
- **Cross-rank correlation in random seed.** Statistical artefact.
- **Genuine SDC the hardware signal missed.** This is the scary case; `#wrong` on `nccl-tests` is the best check.

If the hardware signal is completely clean, document the investigation and hand back to the ML team — the fabric-side owner has exhausted its leverage. Chapter 10's post-mortem captures the "no fabric signal found" finding so the next similar incident does not re-run the same investigation.

## The joint ownership boundary

SDC incidents are the most multi-party incident class.

- **Fabric engineer (this module)** — HCA counters, FEC, link retrain, physical layer.
- **SRE peer** — declares the incident, owns the post-mortem calendar, tracks error-budget consumption.
- **ML platform peer** — owns the user-facing training stack; checks framework, user code.
- **Vendor** — RMA, firmware, root-cause analysis on silicon-level faults.
- **Data / storage peer** — if dataset corruption is suspected.

The joint-ownership risk: the triage circulates between parties without converging. Mitigation: one named incident commander (usually the SRE peer), a shared ticket, timebox per handoff, and a "no data = no decision" discipline. Each handoff has to include the evidence snapshot.

## Common failure modes

- **Treating one XID as noise.** XIDs are hardware events. One is a signal; waiting for ten is losing time.
- **Not snapshotting before remediation.** Someone reboots the host; the counter state is lost; the vendor cannot help.
- **Attributing SDC to the fabric without `nccl-tests #wrong`.** The fabric-side CRC and FEC are strong; genuine fabric-induced SDC is rare. Blame the GPU first unless the evidence points elsewhere.
- **Trusting `dcgmi diag -r 3` of less than `-r 3`.** The shorter runs do not stress-test correctness; the fault re-surfaces in training.
- **Returning a quarantined host without re-acceptance.** The fault re-appears; re-triage is more expensive than the original.
- **Opening the vendor engagement without the evidence packet.** The ticket goes to the back of the queue; the triage stalls.
- **Not updating the burn-in gate after a confirmed SDC fault.** The same fault ships on the next pod. Chapter 10.

## Specific hand-back-to-vendor criteria (SDC)

A host triggers hand-back if any of:

- Any uncontained ECC error (XID 48, 95).
- Any contained ECC error (XID 94) with a second contained ECC on the same GPU within 7 days.
- High single-bit ECC error rate (XID 92) sustained > 24 hours.
- `nccl-tests #wrong` reproducible on the host.
- Multiple NVLink errors (XID 74) on the same lane within 48 hours.
- Any `fec_uncorrectable_phy_blocks` > 0 in a port's baseline operation.
- Repeated link retrain events on the same port (> 2 per day, > 2 days).

Chapter 6 formalises the hand-back packet shape; here the criteria are specific to the SDC / link-error class.

## Summary

- SDC is the stealthiest failure class: training continues while results degrade. Vigilance rather than response.
- Three signal sources: DCGM XIDs (GPU), HCA / NIC counters (fabric), FEC counters (physical).
- DCGM XIDs are not noise; every XID is an event. 48, 94, 95 are stop-ship; 92 is a precursor; 74, 79 are chassis-impacting.
- `dcgmi diag -r 3` is the deep diagnostic: confirm faults before RMA.
- FEC uncorrectable blocks matched at both ends of a link are the strongest fabric-side physical fault signal.
- Link retrain events are precursors; > 2 per day on the same link requires intervention.
- Triage sequence: confirm, snapshot, attribute, quarantine, diagnose, engage vendor, re-accept.
- Loss divergence without any hardware signal shifts the investigation to framework / data / user code. Fabric engineer is not the sole owner.
- Hand-back criteria are explicit and specific to the SDC class; re-acceptance requires re-running Tier 1.
- Joint ownership (fabric + SRE + ML platform + vendor) requires an incident commander and a shared evidence packet; without those, triage circulates without converging.

Chapter 10 closes the module with the joint post-mortem template, how the fabric contribution survives external review, and the gate-promotion step that turns every confirmed regression into a permanent burn-in check.
