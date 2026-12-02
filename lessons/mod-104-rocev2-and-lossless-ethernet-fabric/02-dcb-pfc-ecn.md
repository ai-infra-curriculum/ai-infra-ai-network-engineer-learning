# Engineering the Lossless Property: DCB, PFC, and ECN

InfiniBand is lossless by construction — the link layer runs credit-based flow control, so a port never sends a frame it does not have buffer credits for (Volume 1 Chapter 7 of the IBTA spec; `mod-103` Chapter 1). Ethernet is not. Loss on Ethernet is normal: TCP compensates, UDP tolerates. **RoCE cannot tolerate loss.** A single dropped RDMA packet under reliable-connected semantics triggers a go-back-N retransmit; a storm of drops collapses the DCQCN rate controller and the collective stalls.

Making an Ethernet fabric "lossless enough for RoCE" is the job of **Data Center Bridging (DCB)**, a suite of IEEE 802.1 extensions. The core trio an AI-network engineer must own at fluency:

1. **IEEE 802.1Qbb — Priority-based Flow Control (PFC)**. A per-priority PAUSE frame. The link-layer tool that *stops loss from happening*.
2. **IEEE 802.1Qaz — Enhanced Transmission Selection (ETS) + DCB Exchange (DCBX)**. Bandwidth guarantees per traffic class and the control-plane protocol that lets NICs and switches agree on the policy.
3. **RFC 3168 ECN + RED/WRED**. The network-layer tool that *slows the sender down so PFC does not have to fire*.

This chapter is the engineering recipe. Chapter 3 is the per-NOS implementation; this chapter is why those configs are the way they are.

## The two-layer loop, in one diagram

```
       SENDER HCA                            SWITCHES                           RECEIVER HCA
   +---------------+                 +---------------------+                 +---------------+
   |  DCQCN rate   | ---- data ---> |  TC3 egress queue  | ---- data ---> |  decode CE,   |
   |  controller   |                |   WRED: mark CE    |                |  send CNP     |
   +---------------+                |   PFC: send XOFF   |                +---------------+
          ^                         +---------------------+                        |
          |                                    |                                   |
          +---- CNP (TC7) <--------------------+----- XOFF (PFC frame, link) ------+
                                     (hop-by-hop, fast)                    (end-to-end, slow)
```

Two feedback loops operate together. **ECN → CNP** is the end-to-end loop: slow, lossy to react to (one RTT minimum), but gentle on the fabric. **PFC** is the link-local loop: fast (microseconds), heavy-handed (pauses *all* traffic on that priority on that link), and the last line of defence against buffer overflow. A healthy RoCE fabric runs ECN hot — WRED marks often — and PFC quietly, with the PFC counters low and never hitting watchdog.

The design rule: **ECN first, PFC as a safety net.** A build that runs mostly on PFC is a build that is one bad cable away from a fabric-wide stall.

## IEEE 802.1Qbb — Priority Flow Control

### What PFC is

802.3x PAUSE (the original full-duplex PAUSE frame) pauses *all* traffic on a link. It is unusable in a multi-class fabric because a single congested storage flow would stop all your RoCE flows. 802.1Qbb — **Priority Flow Control** — is the fix: PAUSE **per 802.1p priority (0–7)**. A PFC frame carries a bitmask of 8 priorities plus a 16-bit `quanta` value per priority (each quanta = 512 bit-times = ~1.28 ns at 400 Gb/s).

When port X's ingress buffer for priority 3 crosses its **XOFF threshold**, the switch (or NIC) emits a PFC frame to its peer with bit 3 set and a quanta. The peer stops transmitting on priority 3 for that quanta (up to ~84 ms per quanta full at 400 Gb/s) or until a resume (quanta=0) is received. When the buffer drains below the **XON threshold**, the switch emits PFC with bit 3 cleared.

Engineering consequences:

- **PFC is link-local.** It pauses only the directly connected peer. Congestion that is not relieved by that peer stopping will propagate: the upstream switch's buffer fills next, and *it* pauses its peer, and so on. This is **PFC backpressure** — it is both the mechanism that saves you from loss and the mechanism that can **deadlock** the fabric.
- **PFC is per-priority.** You enable it only on the priorities that carry lossless traffic (3 for RoCE in the Microsoft/NVIDIA reference). You deliberately *do not* enable it on the default priority 0, on CNP's priority 7, or on tenant best-effort classes.
- **PFC frames themselves are special.** They have EtherType 0x8808 and MAC DA 01-80-C2-00-00-01. They are consumed by the MAC layer and never forwarded.

### The headroom math

For PFC to be lossless, when the receiver sends an XOFF the sender must stop *before* the receiver's buffer overflows. That requires the receiver to leave **headroom** between the XOFF threshold and the full buffer — enough to absorb what is already in flight on the wire and what the sender transmits while the XOFF is in flight.

Headroom budget (per link, per priority):

```
headroom ≥  2 × link_propagation_time × link_rate      (in-flight bytes on the cable)
         +  MTU                                         (one frame already on the wire)
         +  MAC pipeline depth                          (sender serdes, PFC frame)
         +  response_delay                              (vendor-specific, usually ~1 μs)
```

For a 400 Gb/s port on a 5 m DAC cable (propagation ~25 ns) with 9000 B MTU:

- In-flight bytes: 2 × 25 ns × 400 Gb/s ≈ 2500 B
- MTU: 9000 B
- Pipeline + response: ~50 μs equivalent on a slow switch (~2.5 MB!) or ~1 μs on a modern one (~50 kB)

Modern switches (Spectrum-4, Jericho, Tomahawk-5) do this correctly out of the box when you enable PFC — the NOS allocates headroom pools automatically based on port speed and cable length (from LLDP or static config). The pitfall is **long-reach optics** (coherent, 2 km+) where propagation delay dominates. On those links the headroom allocation can run into tens of MB and must be budgeted explicitly. AI-training fabrics inside a single DC avoid this entirely by using DAC / AOC under 50 m.

The headroom lives in a **dedicated pool** in the switch ASIC. The buffer architecture generalises as:

- **Dynamic / shared pool** — all ports share, elastic.
- **Dedicated per-port / per-PG pools** — reserved for guaranteed headroom + minimum guaranteed traffic.
- **Lossless pool** — the one used by PFC-enabled priorities; headroom is drawn from here.
- **Lossy pool** — best-effort traffic; drops on overflow.

The specifics are NOS-plus-ASIC specific (Chapter 3 covers SONiC `buffer_profiles`, Cumulus `traffic.conf`, Arista buffer profiles, Cisco `qos buffer`). What is portable: **you have to know your ASIC's buffer, divide it into those pools, and verify under load that the lossless pool is not exhausted.**

### PFC deadlock

The most feared RoCE pathology. The setup: a routing loop or a slow drain at one receiver causes PFC to assert continuously on one priority. The paused sender's own ingress queue on that priority then fills and *it* starts sending PFC to *its* upstream. The PFC frontier propagates outward until it wraps around to the original victim. Now every switch on the cycle is pausing its peer, no priority-3 traffic moves anywhere, and the fabric is dead on that TC.

The literature on this: Hu et al., *"Deadlocks in Datacenter Networks: Why Do They Form and How to Avoid Them,"* HotNets 2016. A follow-on from the same group is cited in the Microsoft case study (Chapter 5): PFC storms were the single most disruptive failure mode in Azure's early RoCE deployment.

Defences:

1. **Routing loop prevention — strong BGP hygiene, no backup L2 paths.** Chapter 3's leaf-spine with BGP-unnumbered has no L2 loops by construction; this is why we use it.
2. **PFC watchdog.** A switch feature: if a given egress queue has been continuously paused by its peer for longer than a threshold (typically 100–200 ms), the switch *locally flushes* that queue and disables PFC on the port until the storm clears. The pathology is contained. **Enable PFC watchdog on every port, every build.** It is the single most important safety feature on an Ethernet AI fabric.
3. **Dead-man counters.** A monitor that alerts when `pfc_watchdog_storm_detected` ticks, when `pfc_rx` on any port stays nonzero for >1 s, or when `rx_prio3_discards` rises. Chapter 3 shows the NOS-specific counter names; `mod-109` is the observability deep-dive.

A design that depends on PFC never storming is brittle. A design that assumes PFC *will* storm occasionally and contains the blast radius is robust.

### NIC-side PFC

PFC on the server matters as much as PFC on the switch. The ConnectX-side configuration:

- `mlnx_qos -i <iface> --pfc 0,0,0,1,0,0,0,0` — enable PFC on priority 3 only.
- `mlnx_qos -i <iface> --trust dscp` — map DSCP→TC inside the NIC; the alternative is PCP trust.
- `mlnx_qos -i <iface> --dscp2prio set,26,3` — DSCP 26 → priority 3. This is the knob that lets the OS set DSCP 26 on egress and the NIC fill in PCP 3 + lands in TC3.
- `echo 48 > /sys/class/net/<iface>/qos/pcp2tos` — map PCP→DSCP on receive so the ingress pipeline can set the skb priority for `tc` filters.

Turning on PFC without the DSCP→priority mapping is a classic silent-failure mode: the switch marks TC3, enables PFC on class 3, but the NIC emits RoCE traffic on priority 0 and never actually sees XOFF on 3 — everything "works" until the fabric starts dropping. Verify with `mlnx_qos -i <iface>` that `priority` for the dscp-to-prio mapping is 3.

On Linux, the kernel-side configuration adds:

- `tc qdisc add dev <iface> root mqprio num_tc 8 map ...` — tell the kernel about 8 TCs on this NIC.
- `ethtool --show-priv-flags <iface>` — look for `pfc_watchdog`, `roce_accl` flags.
- `ethtool -a <iface>` — confirm the autonegotiated Ethernet flow control is **OFF**. Having 802.3x PAUSE and 802.1Qbb PFC both active causes head-of-line blocking; the modern pattern is PFC on, PAUSE off.

The NIC also needs to **generate** PFC — which happens automatically on the ConnectX when the receive buffer per priority fills. The firmware auto-sizes the receive headroom based on link speed; the only knob you touch in production is `--pfc_prio` (which priorities to enable).

## IEEE 802.1Qaz — ETS and DCBX

### ETS

**Enhanced Transmission Selection** is the bandwidth-scheduling half of DCB. After PFC decides *what gets paused*, ETS decides *how the unpaused classes share egress bandwidth*. Each 802.1p priority is placed into a **Traffic Class Group (TCG)**, and each group is given one of:

- A **bandwidth percentage** of the port's capacity (deficit weighted round robin, DWRR). Groups with percentages compete for the port when more than one has traffic.
- **Strict priority** — the group is serviced before any percentage-based group has a chance.

Canonical RoCE ETS mapping on an AI leaf uplink:

| TC | 802.1p priority | Class | ETS treatment |
|---|---|---|---|
| TC0 | 0 | Best-effort | DWRR 10 % |
| TC3 | 3 | RoCE data | DWRR 85 % |
| TC7 | 7 (or 6) | CNP + control | Strict priority |

CNP being on strict priority is the critical choice. CNP is small and rare; starvation is impossible in practice. RoCE data on DWRR ensures a tenant with huge best-effort traffic cannot starve a tenant doing a collective.

ETS is applied at the switch and at the NIC. The NIC-side is usually implicit (the kernel's mqprio scheduler) and matches the switch policy via DCBX.

### DCBX

**DCB Capability Exchange Protocol**: two LLDP TLVs that let a NIC and switch advertise their PFC and ETS settings to each other and converge. On an AI fabric this mostly matters for *consistency checking*:

- The switch advertises `priority-flow-control enabled on prio 3`.
- The NIC advertises the same.
- If they disagree, LLDP logs a mismatch; the switch (in "willing" mode) may accept the NIC's configuration, or (in "non-willing") just log the discrepancy.

Operational pattern: run DCBX in **non-willing** mode on the switch and configure PFC/ETS *statically* on both sides. Willing-mode auto-apply has historically produced surprises (one NIC misconfiguration propagates to the leaf); static config with DCBX used for monitoring is the production habit. SONiC and Cumulus both support non-willing config. See Chapter 3.

## RFC 3168 ECN and the WRED algorithm

### Why ECN

PFC stops loss at the link, but it does so by backpressuring every sender on a priority. That is a sledgehammer: congestion caused by one flow on one switch port suddenly pauses everyone on that priority on that link, which upstream may pause everyone on the uplink, and so on. The system is lossless but *fragile*.

**ECN** replaces that with a precise signal: when the fabric starts to fill, mark one bit on *the packet of the flow causing congestion*. The destination forwards that signal back to the source; the source throttles only that flow. Done well, ECN keeps queue depths low enough that PFC never fires. Done badly, ECN markings are too aggressive and the fabric is underused; or too timid and PFC kicks in constantly.

The algorithm every modern switch uses to decide "mark or not mark" is **WRED (Weighted Random Early Detection)**. The curve is defined by three numbers per TC:

| Parameter | What it means | Starting value for RoCE on 400 Gb/s |
|---|---|---|
| `min_threshold` | Queue depth below which marking probability = 0 | 150 KB |
| `max_threshold` | Queue depth at which marking probability = `max_prob` | 1.5 MB |
| `max_prob` | Probability at `max_threshold`; linearly interpolated below | 5% |

Above `max_threshold`, some NOSes mark 100%, some stay at `max_prob`, some *drop* (the "W" in WRED comes from different behaviours for different drop profiles). On a lossless RoCE class, the correct behaviour is **mark 100% above `max_threshold` and never drop** — PFC will have taken over long before then.

The numbers above are **starting points**, not gospel. They come from Microsoft's DCQCN reference (Zhu et al., SIGCOMM 2015) and are tuned for 100 Gb/s links; at 400 Gb/s a proportional scaling is a reasonable first cut. The real tuning is empirical: run NCCL `all_reduce_perf` across many QPs, read `wred_marked` and `pfc_tx` and `local_ack_timeout_err`. Adjust min/max until PFC counters are low and ECN-marking is high — the "goldilocks zone" per Microsoft's experience is **PFC rarely fires, ECN marks 5–20% of packets during congestion, DCQCN controllers never saturate the floor rate**.

### DCQCN — the sender-side response

**Data Center QCN** is the RoCE-specific tuning of the IEEE 802.1Qau QCN algorithm, adapted for the fact that the ECN signal is end-to-end (rather than hop-local QCN). The authoritative source is Zhu et al., *"Congestion Control for Large-Scale RDMA Deployments,"* SIGCOMM 2015, and follow-on Microsoft work *HPCC* (SIGCOMM 2019), *PCC-Vivace*, and *Swift* on Google's side. For engineering purposes you need to know the ConnectX firmware parameters:

- `rp_cnp_time_reset` — timer; if no CNP arrives in this window, the rate recovers. Typical 300 μs.
- `rp_byte_reset` — if more than this many bytes have been sent since last rate-recovery check, recover. Typical 10 MB.
- `rp_rate_reduce_mult` — multiplicative factor on CNP; typical 0.98 (2% reduction per CNP).
- `rp_initial_rate` — rate for a new QP; typically line-rate.
- `np_cnp_dscp` — DSCP the receiver uses on emitted CNPs. Set to 48.
- `np_min_time_between_cnps` — rate-limit on CNP emission per QP. Typical 4 μs.

These knobs live under `/sys/class/net/<iface>/ecn/roce_np/` and `/sys/class/net/<iface>/ecn/roce_rp/`. Tuning them is a NIC-firmware responsibility; the first several years of RoCEv2 deployment were effectively a search for these values at scale, and ConnectX firmware ships with defaults close to the Microsoft reference.

**Do not touch these knobs without a controlled A/B** on a baseline cluster. Default values are good. The thing to tune, if anything, is the switch-side WRED thresholds, not the NIC-side DCQCN parameters.

## Marking, pausing, and dropping — the operational mental model

A single packet's fate at a congested switch port goes through this ladder:

```
          +---------------------+
   pkt -->|  ingress buffer     |
          |  per-prio watermark |
          +----+----------------+
               |
     below min_threshold          --> forward; no ECN mark
               |
     between min and max          --> forward; probabilistically mark CE
               |
     above max_threshold          --> forward; mark CE on every packet
               |
     ingress buffer near XOFF     --> emit PFC XOFF to peer
               |
     ingress buffer overflow      --> DROP (if this happens, PFC lossless broke)
```

Reading this ladder tells you the triage order:

- `wred_marked` increasing → good; ECN is doing its job.
- `pfc_tx` increasing → PFC is firing, system is backpressured; investigate why ECN alone is not sufficient.
- `rx_prio3_discards` or similar lossless-pool drops → **your fabric is not lossless**, and RoCE has just entered go-back-N retransmit; this is incident-grade.

## The PFC storm — the rare but catastrophic event

Even with watchdog on, PFC storms can and do happen. The three common triggers in production RoCE AI fabrics (synthesised from public Meta and Microsoft disclosures discussed in Chapter 5):

1. **Receive-side slow drain.** A GPU host is thrashing (OOM, stuck process, PCIe link renegotiation) and cannot post RECVs fast enough. The NIC's receive queue fills, PFC asserts to the ToR, ToR's queue fills, ToR pauses its uplink to the spine. Blast radius: one rack, maybe one pod.
2. **Routing loop.** Rare on BGP-unnumbered leaf-spine, but a faulty route redistribution or an EVPN mis-stitching can create one. PFC asserts on a cycle and holds. Blast radius: potentially fabric-wide. Watchdog kicks in, drops the loop traffic, unwedges. The underlying route is still broken; monitor for the signature.
3. **DSCP misclassification.** A tenant's workload is accidentally emitting 100 Gb/s of RoCE traffic on priority 0 instead of 3, or (worse) *best-effort* traffic on priority 3 because a NIC was misconfigured. The lossless pool overflows with traffic that is not actually RoCE; PFC fires defensively. Blast radius: the misbehaving host's ToR. Verifiable with a per-priority byte counter.

All three are preventable with good hygiene. All three have occurred in the open literature. The **monitoring posture** is:

- Watch `pfc_tx` per port, per priority, as a rate. A sustained nonzero rate for more than 1 second on any port is an alert.
- Watch `pfc_watchdog_storm_detected` as an event. One occurrence is a page.
- Watch `rx_prio3_discards` or the equivalent. One is a page.

Chapter 3 shows the NOS-specific configuration for each of these monitors; `mod-109` builds the full SLI set.

## Buffer profiles — the one-knob tuning

Modern ASICs (Spectrum-4, Tomahawk-5, Jericho-3 AI) ship with a **buffer profile** concept: a named configuration that assigns a slice of the shared buffer to each priority, plus headroom allocation per port speed. SONiC calls them `buffer_profiles`, Cumulus `traffic.conf` pools, Arista a `buffer-profile`, Cisco `qos-group policies`. Chapter 3 shows the syntax.

The engineering move is to **pick a vendor-blessed AI-training buffer profile and treat it as a solved problem** — then tune only the three WRED numbers (`min`, `max`, `max_prob`) and the one PFC watchdog threshold. Trying to invent a buffer allocation from scratch is a long, lossy path; every ASIC vendor now ships a RoCE-optimised profile that works out of the box.

The lab exercise associated with this chapter (exercise-02) walks through enabling that profile on a simulated SONiC leaf and observing the counters change.

## What belongs here vs. what belongs elsewhere

- **This chapter**: protocol-level mechanics of DCB — PFC, ETS, DCBX, ECN, WRED, DCQCN.
- **Chapter 3**: how each of the five production NOSes exposes those mechanics as CLI / YAML.
- **Chapter 4**: how Spectrum-X augments this stack with *in-fabric* congestion control (adaptive routing + hardware CC) that bypasses the DCQCN end-to-end loop.
- **Chapter 5**: what Meta and Microsoft learned running this at 32k- and 24k-GPU scale.
- **Chapter 7**: the UEC's argument that this stack is fundamentally miscast — ECN-plus-PFC is a 2015 answer to a 2026 workload — and what replaces it.

## Summary

- **PFC** is 802.1Qbb per-priority PAUSE. Enable it on priority 3 (RoCE data), *not* on 7 (CNP). It is the link-local, hop-by-hop safety net.
- **Headroom** must be allocated per port speed and cable length so PFC asserts before the buffer overflows. Modern ASICs do this automatically; verify, don't invent.
- **PFC deadlock** is real. Mitigate with no-L2-loops (BGP-unnumbered leaf-spine), PFC watchdog on every port, and alerting on continuous PFC assertion.
- **ETS** (802.1Qaz) gives DWRR bandwidth to TC0 (best-effort, 10%) and TC3 (RoCE, 85%); **strict priority** to TC7 (CNP + control).
- **DCBX** is for mutual advertisement + consistency checks. Run it in non-willing mode with static per-side config.
- **ECN** (RFC 3168) on the IP header plus **WRED** on the switch egress queue is the end-to-end feedback loop. Start from Microsoft's reference (`min=150 KB`, `max=1.5 MB`, `max_prob=5 %` for 400 Gb/s) and tune empirically.
- **DCQCN** at the NIC responds to CNPs with multiplicative rate decrease / additive rate increase. Firmware defaults are good; don't tune without A/B evidence.
- **Monitor** `pfc_tx`, `pfc_watchdog_storm_detected`, `rx_prio3_discards`, `wred_marked`. A healthy RoCE fabric has lots of WRED marks, little PFC, zero lossless-pool drops.

Chapter 3 is the per-NOS implementation of every knob above.
