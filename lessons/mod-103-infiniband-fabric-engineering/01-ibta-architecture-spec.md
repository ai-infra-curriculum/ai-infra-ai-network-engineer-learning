# Reading the IBTA InfiniBand Architecture Specification as an Engineer

InfiniBand is not a vendor protocol. It is an [IBTA](https://www.infinibandta.org/) standard — the *InfiniBand Architecture Specification*, currently published as Volume 1 (core architecture) and Volume 2 (physical layer), with an [RDMA Protocol Verbs Specification](https://www.infinibandta.org/ibta-specifications-download/) sitting alongside. Mellanox-now-NVIDIA builds the dominant implementation (Quantum switches, ConnectX HCAs, UFM, SHARP), but the wire protocol, queue-pair model, and verbs API live in the spec. The whole module is downstream of that document.

You will not read 1,800 pages cover to cover. You will read it the way a network engineer reads an IEEE 802.1 PDF: skim the TOC, go deep on the handful of chapters that touch the next design decision in front of you, and come back when a packet-capture or a counter name does not make sense. This chapter is a map so you know *where* to dig.

## Motivation: why the spec is the right anchor

Every decision downstream — which QP type NCCL picks, how a pKey is enforced, how SHARP maps a reduction into a tree, why a `PortRcvDiscards` counter ticked — ultimately resolves to a paragraph in Volume 1. If you anchor your mental model in a vendor datasheet instead, you will be confused the first time you see a non-NVIDIA HCA, a non-Mellanox switch (Intel Omni-Path's lineage, Cornelis Networks CN5000, Rockport's NDR silicon), or an open-source stack behaviour that diverges from NVIDIA's firmware.

Three habits to cultivate:

1. **When a tool's output surprises you, find the chapter in Volume 1 that defines the field.** `ibv_devinfo` printing `port_lid: 0xF001` means the subnet manager assigned a *LID* to this port. "LID" is defined in Volume 1 Chapter 4 (Addressing). Reading the chapter is a 20-minute cure for 20 months of confusion.
2. **Treat `rdma-core` as a *reference implementation* of the verbs spec, not as the specification.** The verbs API source is the [IBTA RDMA Verbs Specification](https://www.infinibandta.org/ibta-specifications-download/); `libibverbs` is one implementation.
3. **Memorise the layering.** Physical → link → network (for routed subnets) → transport → verbs. Each counter you read in `perfquery` lives at exactly one of those layers.

## The layer cake, briefly

InfiniBand's layering is explicit and roughly mirrors the OSI model:

| IB layer | Role | Where it appears in tooling |
|---|---|---|
| Physical (Volume 2) | Lanes, serdes, FEC, link training. NRZ for FDR/EDR; PAM4 for HDR/NDR/XDR. | `mlxlink`, `iblinkinfo`, SFP/QSFP DDMI readings |
| Link (Volume 1 Ch. 7) | Framing, Local IDs (LIDs), Virtual Lanes (VLs), credit-based flow control, 8/10b or 64/66b/encoding, CRC. | `ibstat`, `iblinkinfo`, PortCounters (`SymbolErrors`, `LinkDowned`, `PortRcvErrors`) |
| Network (Volume 1 Ch. 4, 5) | Global Routing Header (GRH) with Global IDs (GIDs), for routing across subnets. In single-subnet AI clusters this layer is present but mostly unused. | GRH-related fields in `ibv_devinfo`; multi-subnet routers (rare in AI, common in HPC backbones) |
| Transport (Volume 1 Ch. 9, 10) | Queue Pairs (QPs), service types (RC, UC, UD, XRC), end-to-end semantics, PSNs, ACKs, RNR NAKs. | `ibv_create_qp`, `ibstat`, perfquery `PortRcvData`, NCCL/MPI RDMA ops |
| Upper layers | SMP/GMP (management), SA (subnet administration), CM (connection manager), verbs. | OpenSM/UFM, `rdma-core`, `ibv_*` APIs |

The AI-cluster engineer spends most time at the link and transport layers. The physical layer matters when you are debugging a bad cable; the upper layers matter when you touch OpenSM or SHARP.

## The link layer — what every IB engineer carries in their head

### Link rates, by generation

The IBTA names link rates by their effective data rate over a 4x cable, after encoding overhead. The table below is what you memorise. Primary source: the IBTA roadmap on the [InfiniBand Trade Association roadmap page](https://www.infinibandta.org/infiniband-roadmap/).

| Generation | Per-lane signaling | Encoding | Effective per-lane data rate | 4x link data rate | Typical appearance |
|---|---|---|---|---|---|
| SDR | 2.5 GBd NRZ | 8b/10b | 2 Gb/s | 8 Gb/s | Legacy |
| DDR | 5 GBd NRZ | 8b/10b | 4 Gb/s | 16 Gb/s | Legacy |
| QDR | 10 GBd NRZ | 8b/10b | 8 Gb/s | 32 Gb/s | Legacy |
| FDR | 14 GBd NRZ | 64b/66b | ~13.6 Gb/s | ~54.5 Gb/s | Mellanox SX6xxx |
| EDR | 25 GBd NRZ | 64b/66b | ~24.2 Gb/s | ~96.9 Gb/s (100 Gb/s class) | Mellanox SB7xxx, ConnectX-4 |
| HDR | 50 GBd PAM4 | 64b/66b + RS-FEC | ~48.4 Gb/s | ~193.8 Gb/s (200 Gb/s class) | Quantum QM87xx, ConnectX-6 |
| NDR | 100 GBd PAM4 | 64b/66b + RS-FEC | ~96.9 Gb/s | ~387.5 Gb/s (400 Gb/s class) | Quantum-2 QM9700, ConnectX-7 |
| XDR | 200 GBd PAM4 | 64b/66b + RS-FEC | ~193.8 Gb/s | ~775.1 Gb/s (800 Gb/s class) | Quantum-X800, ConnectX-8 |

Two engineering consequences:

- **The "class" number (100G, 200G, 400G, 800G) is a round label.** Your `ib_write_bw` will never exceed the *effective* rate after FEC and framing. On NDR, a 400 Gb/s nominal link delivers ~388 Gb/s on the wire; with headers and ACKs the application-level ceiling is ~50 GB/s *per direction*. Cite the IBTA numbers, not the marketing ones, when you write budgets.
- **Cabling is PAM4 from HDR onward.** PAM4 is loss-sensitive. Cable-reach limits and the choice of DAC vs. AOC vs. single-mode fibre become strict. See `mlxlink` output (Chapter 6) — the FEC error histogram is how you know a PAM4 link is marginal before it goes down.

### LIDs — the subnet-local addresses

Inside a single InfiniBand *subnet*, every port has a **Local Identifier (LID)**, a 16-bit value (expanded to 24 bits in the "Extended LID" proposals; most deployments still use the 16-bit form). LIDs are assigned by the subnet manager (Chapter 3). Switch forwarding is LID-based — there is no longest-prefix match, no BGP, no OSPF. The SM builds a per-switch forwarding table (the Linear Forwarding Table, LFT) from the routing algorithm it was configured with (see Chapter 3), and pushes it to every switch.

Three LID concepts to keep:

- **Unicast LID range** 0x0001 – 0xBFFF.
- **Multicast LID range** 0xC000 – 0xFFFE.
- **LMC (LID Mask Control)** lets a port own `2^LMC` consecutive LIDs, enabling LID-based multipath for certain routing engines. Hopper-era fabrics typically run LMC=0 and rely on adaptive routing instead.

When `ibstat` prints `Port 1 ... LID: 0x1234`, that is a subnet-manager-assigned address. If it prints `LID: 0`, the SM has not assigned one — the port is not in the subnet.

### Virtual Lanes and Service Levels

An InfiniBand port runs **up to 15 data Virtual Lanes (VL0–VL14) plus VL15 for management**. Each VL has its own credit-based flow-control state; the standard supports a Base VL count of 1, 2, 4, 8, or 15. Credit-based flow control is what makes InfiniBand natively *lossless* at the link layer — a transmitter only sends a packet if it has credits for a receive buffer on the far end.

**Service Level (SL)** is a four-bit field in the IB packet header (Volume 1 Section 7.6.5). The SM configures a per-port **SL-to-VL mapping table** that maps the 16 possible SL values to one of the up to 15 VLs. This is the mechanism underneath all IB QoS: you choose an SL at QP creation (or let the application pick 0), the switch maps it to a VL, and the VL's credits and arbitration determine how it coexists with other VLs on the same physical link.

The AI-cluster rule of thumb: most compute traffic rides SL0 → VL0; storage traffic (Chapter 8 of `mod-108`) commonly rides SL1 → VL1; management rides VL15; SHARP traffic may be mapped to its own SL/VL pair to avoid HOL-blocking collectives behind bulk flows. The SM's SL-to-VL table is where that policy lives (Chapter 3).

### MTU classes

InfiniBand defines a discrete set of **path MTU** values: 256, 512, 1024, 2048, 4096 bytes. This is the *payload* size at the IB transport layer, not the Ethernet MTU. The SM negotiates per-path MTU during connection establishment via the Communication Manager. AI clusters default to the maximum both endpoints support — on NDR/XDR with ConnectX-7/-8 and Quantum-2/-X800 that is 4096 bytes. The MTU appears in `ibv_query_port` output and in `ibstat` as `Active MTU`.

MTU affects collective tuning: small MTUs force more packet overhead per message and interact with NCCL's chunk sizes. If you see an `Active MTU` of less than 4096 on a path between two ConnectX-7 ports, the SM or a middle switch is misconfigured.

## The transport layer — queue pairs and service types

Everything an application does with RDMA goes through a **Queue Pair** (QP). A QP is a pair of work queues — a Send Queue (SQ) and a Receive Queue (RQ) — plus a Completion Queue (CQ) that both reference. The application posts Work Requests (WRs) to the SQ/RQ; the HCA executes them; the CQ receives Work Completions (WCs).

The IBTA defines four QP **transport service types**:

| Service type | Reliable? | Connected? | Semantics | Typical AI use |
|---|---|---|---|---|
| **RC** (Reliable Connected) | Yes (HW-level ACK/retransmit) | Yes — one QP talks to exactly one remote QP | All RDMA verbs (SEND, RECV, WRITE, READ, ATOMIC) supported. End-to-end flow control. | **This is the one.** NCCL, UCX, MPI, every AI workload. |
| **UC** (Unreliable Connected) | No (no ACK/retransmit) | Yes | RDMA WRITE supported; READ/ATOMIC not. | Rare in AI. Used where the application tolerates loss (unlikely on a lossless fabric but possible). |
| **UD** (Unreliable Datagram) | No | No — each WR carries a destination address | Only SEND/RECV, max one MTU per message. | Connection setup (the IB Communication Manager rides UD), UD multicast. |
| **XRC** (eXtended Reliable Connected) | Yes | Shared receive context across processes on a host | RC-like semantics but one send QP per *host* instead of one per peer process — reduces QP count in all-to-all patterns. | High-process-count MPI jobs, large all-to-all collectives; NCCL does not use XRC today. |

Three engineering consequences:

- **RC is the only service that matters for NCCL.** All of NCCL's transport is RC; SHARP's control plane uses UD. If a verbs call fails with `IBV_WC_RNR_RETRY_EXC_ERR`, you are debugging an RC flow — see Chapter 6's triage.
- **QP state has a precise machine.** `RESET → INIT → RTR (Ready-To-Receive) → RTS (Ready-To-Send)`, then optionally `SQE → ERR → RESET`. The RDMA-CM handles this for you most of the time (via `librdmacm`); when something breaks, `ibv_query_qp` tells you which state the QP is stuck in.
- **Memory Regions (MRs) are mandatory.** Any buffer an HCA reads or writes must be registered as an MR — `ibv_reg_mr` — which pins the physical pages and installs an IOMMU mapping. A WR references an MR by `lkey` (local) / `rkey` (remote). Registration is expensive; NCCL and UCX amortise it by registering once and reusing. On the GPU side, `nvidia_peermem` provides the equivalent pinning for GPU memory (see `mod-102` Chapter 4).

### A minimal verbs call graph

The sequence a user-space RDMA library (libfabric, UCX, NCCL's `net_ib`, your own RC client) follows is:

```
ibv_get_device_list()            # enumerate HCAs
ibv_open_device(dev)             # open the ConnectX
ibv_alloc_pd(ctx)                # protection domain
ibv_reg_mr(pd, buf, len, flags)  # pin + install IOMMU mapping
ibv_create_cq(ctx, …)            # completion queue
ibv_create_qp(pd, …, qp_init)    # RC queue pair, references the CQ
ibv_modify_qp(qp, INIT)
# exchange QP numbers + LIDs + GIDs with the peer (out-of-band or via rdma_cm)
ibv_modify_qp(qp, RTR)
ibv_modify_qp(qp, RTS)
ibv_post_send(qp, wr_list, &bad_wr)
ibv_poll_cq(cq, n, &wc)
```

Chapter 2 walks this in real code with perftest and shows where to break out `ibv_devinfo`, `ibstat`, and `rdma link` to confirm each step is healthy. The point of showing the full call graph here is that *every error* you will read in NCCL/UCX/MPI logs references one of these calls by name. `ibv_post_send error 12` is not mysterious if you remember what WR was queued.

### XRC, in one paragraph

XRC (Volume 1 Chapter 10.9) solves a scaling problem: with RC, every process-to-process pair needs its own QP. At 10,000-GPU scale the QP count on an HCA can hit 100k+, straining HCA cache. XRC lets a single send-side QP reach many receive-side XRC Target QPs (XRCTs) sharing a Shared Receive Queue (SRQ) per host. Open MPI uses XRC (`btl_openib_xrc_enable`) for large all-to-all jobs. **NCCL does not use XRC**; if a peer tells you "we should turn on XRC for NCCL," correct them — the knob doesn't exist. XRC becomes relevant when you co-tenant MPI jobs on the same fabric (see `mod-105`).

## Addressing, briefly

Three addresses coexist on an IB packet:

- **DLID / SLID** — destination and source LIDs. Subnet-local. 16 bits. SM-assigned.
- **GID (Global ID)** — 128-bit, equivalent to an IPv6 address. Used in the Global Routing Header for cross-subnet traffic. Every port has at least one GID (`ff fe` pattern: subnet-prefix + EUI-64-derived low 64 bits). Visible in `ibstat` and `show_gids`.
- **QPN (Queue Pair Number)** — 24 bits. Identifies the QP on the destination HCA. Exchanged out-of-band or via `rdma_cm` when setting up a connection.

The engineering rule: in a single-subnet AI cluster the GRH is unused for most traffic (LRH only). Multi-subnet fabrics do exist in very large labs — HPC backbones that bridge research pods — and when they do, GIDs and IB routers (not switches) come into play. The AI-cluster norm is one subnet per fabric.

## pKeys — the first mention

**Partition Keys (pKeys)** are a 16-bit value in the IB packet header's Base Transport Header. The SM maintains a per-port pKey table; the HCA enforces that a sent packet's pKey is in the port's table (membership check), and the switch (on NVIDIA Quantum, with enforcement enabled) checks the same at ingress. Chapter 5 is the deep treatment — flagged here because the pKey field lives in the transport-layer header and the spec defines its enforcement model in Volume 1 Section 3.9.

For now, the one-line version: pKeys are InfiniBand's native multi-tenant isolation primitive. Every QP at creation time is bound to a pKey index; traffic between a tenant's QPs carries that pKey; the HCA refuses traffic whose pKey is not in its table.

## How to use the spec in practice

The spec is a reference book, not a textbook. Three high-value workflows:

1. **"What does this field mean?"** — grep Volume 1's section index for the field name (`PortRcvDiscards`, `SymbolErrors`, `InvariantCRC`, etc.). Every counter definition is exactly one paragraph.
2. **"Is my understanding of this protocol step correct?"** — read the state diagrams in Chapter 10 (Transport). QP state transitions, retry behaviour, and the CM handshake all have diagrams.
3. **"Is this vendor behaviour standards-conformant or a quirk?"** — cross-check the vendor manual (NVIDIA ConnectX programming reference, ConnectX firmware release notes) against Volume 1. If the quirk is an *extension* (e.g., Mellanox's Dynamically Connected Transport, DCT), it will be documented as such; if it is a divergence, that is worth a ticket.

## What belongs here vs. what belongs in later chapters

This chapter is the standards map. Specifics:

- **Chapter 2** — how you drive the data plane in code (OFED, rdma-core, perftest).
- **Chapter 3** — OpenSM / UFM, routing algorithms, LID assignment at operational depth.
- **Chapter 4** — SHARP, which is a *protocol extension* on top of the IBTA spec.
- **Chapter 5** — pKey enforcement model at HCA + switch.
- **Chapter 6** — diagnostics commands and their mapping back to spec-defined counters and states.
- **Chapter 7** — the SRE handoff boundary.

If a question in the middle of the module does not resolve from a vendor doc, it resolves from Volume 1. Keep the PDF open in a tab.

## Summary

- InfiniBand is an IBTA standard; Volume 1 (architecture) and Volume 2 (physical) plus the RDMA Verbs Specification are the primary sources.
- Memorise the layer cake: physical → link → network → transport → verbs. Every tool and counter maps to exactly one layer.
- Memorise the link rates: EDR/HDR/NDR/XDR correspond to 100/200/400/800 Gb/s *classes*; after FEC and framing, application-level ceilings are ~10-15 % below the class number.
- Transport means QPs; QPs come in four flavours (RC, UC, UD, XRC); **RC is what NCCL uses, always**.
- Memory regions are mandatory; verbs calls have a precise state machine; every RDMA error message in NCCL/UCX/MPI logs names a verbs call by name.
- Service Levels, Virtual Lanes, and MTU classes are the IB-native QoS and framing knobs; the SM owns their configuration (Chapter 3).
- pKeys are the native multi-tenant isolation primitive (Chapter 5).

Keep Volume 1 open. The rest of the module is you learning to *operate* what it defines.
