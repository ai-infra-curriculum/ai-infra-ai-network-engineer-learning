# NFS-over-RDMA and RPC-over-RDMA v1 — the Standards Walk

Half the AI storage fabrics you'll encounter use NFS as the client API, even when the storage product is not what you'd call "a classic NFS server." VAST is NFS-over-RDMA. NetApp AFF A-Series supports NFS-oRDMA. FlashBlade speaks NFS-oRDMA. Even Lustre and WEKA can present an NFS-oRDMA export for compatibility with tools that only speak NFS.

NFS-over-RDMA is not a protocol in its own right. It's **NFSv4.x on top of RPC-over-RDMA v1** — the ONC-RPC transport binding that lets RPC messages travel over RDMA (RFC 8166). RFC 5661 defines NFSv4.1 / pNFS; RFC 8881 updates NFSv4.2. RFC 8167 extends RPC-RDMA with a bidirectional (callback) channel.

This chapter walks one `READ` through the Linux client (`xprtrdma`) and server (`svcrdma`) end-to-end. If you understand that trace, you understand every NFS-oRDMA system on the planet — because they all speak the same protocol.

Primary references:

- **IETF RFC 8166**, *Remote Direct Memory Access Transport for Remote Procedure Call v1*, June 2017 — [rfc-editor.org/rfc/rfc8166](https://www.rfc-editor.org/rfc/rfc8166).
- **IETF RFC 8167**, *Bidirectional RPC-over-RDMA*, June 2017 — [rfc-editor.org/rfc/rfc8167](https://www.rfc-editor.org/rfc/rfc8167).
- **IETF RFC 8267**, *NFS Upper-Layer Binding to RPC-over-RDMA v1*, October 2017 — [rfc-editor.org/rfc/rfc8267](https://www.rfc-editor.org/rfc/rfc8267). How NFSv4 is carried.
- **IETF RFC 5661**, *NFSv4.1 Protocol*, January 2010 — [rfc-editor.org/rfc/rfc5661](https://www.rfc-editor.org/rfc/rfc5661).
- **IETF RFC 8881**, *NFSv4.2 Protocol*, August 2020 — [rfc-editor.org/rfc/rfc8881](https://www.rfc-editor.org/rfc/rfc8881).
- **IETF RFC 5531**, *Remote Procedure Call Protocol Version 2*, May 2009 — [rfc-editor.org/rfc/rfc5531](https://www.rfc-editor.org/rfc/rfc5531). The RPC layer under RPC-RDMA.
- Linux kernel Documentation, *`xprtrdma` client and `svcrdma` server* — [kernel.org/doc/html/latest/filesystems/nfs](https://www.kernel.org/doc/html/latest/filesystems/nfs/index.html).
- Chuck Lever et al., *"NFS and RDMA — Using RPC-over-RDMA"* — Linux Plumbers talks and the `nfsd` kernel source [github.com/torvalds/linux](https://github.com/torvalds/linux/tree/master/net/sunrpc/xprtrdma).

## The protocol stack

```
   Application: open() / pread() / write()
   ────────────────────────────────────────
   NFSv4.1 / NFSv4.2        RFC 5661 / 8881
   ────────────────────────────────────────
   RPC v2 (ONC-RPC)         RFC 5531
   ────────────────────────────────────────
   RPC-over-RDMA v1         RFC 8166
     (+ Bidirectional)      RFC 8167
   ────────────────────────────────────────
   IB verbs / RoCEv2 / iWARP
   ────────────────────────────────────────
   InfiniBand / Ethernet lossless (PFC+ECN)
```

RPC-RDMA v1 layers an **RDMA transport binding** underneath ONC-RPC. Instead of sending the whole RPC message via TCP, it uses three RDMA primitives:

- **SEND** — small, inline RPC headers + arguments.
- **RDMA_READ** — server pulls large argument payloads from client-registered memory.
- **RDMA_WRITE** — server pushes large reply payloads into client-registered memory.

The last two are the point of RDMA. For an NFS `READ`, the server does an `RDMA_WRITE` of the file data directly into the client's registered buffer, then `SEND`s the RPC reply header — totally one PCIe-to-DMA copy instead of TCP's N copies.

This is the mechanism that makes NFS-oRDMA **the actual GDS transport** for VAST + any NFS-oRDMA system: the RDMA_WRITE can target GPU BAR1 just as easily as DRAM.

## The RPC-RDMA v1 message format

Every RPC-RDMA request carries an **RDMA header** before the RPC message body. The header's job is to say "where the chunks go." From RFC 8166 § 4.1:

```
+--------------+---------------+-------------+--------+
| XID          | VERS          | CREDIT      | TYPE   |
| (4 B)        | (4 B, = 1)    | (4 B)       | (4 B)  |
+--------------+---------------+-------------+--------+
|            Chunk Lists (variable)                   |
+-----------------------------------------------------+
|  RPC message payload (SEND inline, may be empty if  |
|  the RPC body itself is in an RDMA chunk)           |
+-----------------------------------------------------+
```

The four fields:

- **XID** — RPC transaction ID.
- **VERS** — RPC-RDMA version; v1 = 1.
- **CREDIT** — flow-control credits (how many requests the sender has slots for).
- **TYPE** — one of `RDMA_MSG`, `RDMA_NOMSG`, `RDMA_MSGP` (padded, deprecated), `RDMA_DONE`, `RDMA_ERROR`.

### Chunk lists

The chunk list is the key innovation. Three chunk types, each a list of RDMA segments:

| Chunk type | Who registers | Direction | Purpose |
|---|---|---|---|
| **Read list** | Client | Server reads from client | Carries RPC call arguments too large for inline (e.g. the write payload of `NFS WRITE`) |
| **Write list** | Client | Server writes to client | Carries RPC reply payloads too large for inline (e.g. the read data of `NFS READ`) |
| **Reply chunk** | Client | Server writes to client | A single, large reply chunk — used when the whole reply is too big for inline + write list |

Each chunk is a list of `(length, rkey, address)` triples describing a registered memory region on the client. An `rkey` is the RDMA key the server must present when accessing that region; it is a capability.

### A concrete READ trace

Pseudocode for what the Linux client builds and sends:

```
Client sends an RDMA SEND carrying:

  rdma_header {
    xid:     0x12345678
    version: 1
    credit:  128
    type:    RDMA_MSG
    read_list:  []                     // empty, this is a READ
    write_list: [ {                    // where to write the file data
      length: 1048576,                 // 1 MB
      segments: [ {
        handle:  0x1234abcd,           // rkey the server must present
        length:  1048576,
        offset:  0x7f8800000000        // client virtual addr, pre-registered
      } ]
    } ]
    reply_chunk: null
  }
  rpc_call {                            // the inline RPC call
    xid:        0x12345678
    call: {
      prog: 100003 (NFS), vers: 4, proc: 1 (COMPOUND)
    }
    args: NFS4_COMPOUND {
      PUTFH(file_handle), READ(stateid, offset=0, count=1048576)
    }
  }
```

The server receives this via one `RDMA_RECV` completion. It:

1. Parses the RDMA header, sees a 1 MB write chunk, remembers (`handle`, `addr`, 1 MB).
2. Parses the inline RPC, sees the `READ` COMPOUND op.
3. Issues the read against its local storage (NFS / local FS / vendor backend).
4. When the data is ready, issues an `RDMA_WRITE` with the 1 MB payload targeting the client's registered buffer, keyed by `0x1234abcd`.
5. After the `RDMA_WRITE` completes, sends an `RDMA_SEND` containing the RPC reply header (status, verifier, read_count), with chunk lists empty because the data is already at the client.

Client receives the final `RDMA_RECV`, matches the XID, and the `pread()` returns.

From the client's view: one buffer pre-registration, one SEND out, one RDMA_WRITE in (from the server's perspective; the client sees nothing until it completes), one RECV in. Four verbs operations total.

Compare to NFS over TCP: the server would stream the 1 MB payload in TCP segments through the kernel's TCP stack, page cache, socket buffer, and the client would `memcpy` from the socket buffer. Dozens of copies and kernel traversals.

## Linux `xprtrdma` client walkthrough

`xprtrdma` is the kernel module implementing the client side. The flow:

1. User process calls `pread(fd, buf, n, off)`.
2. NFS layer builds a `READ` COMPOUND and hands to the RPC layer.
3. RPC layer calls `xprt->ops->send_request()`, which is `xprt_rdma_send_request()`.
4. `xprt_rdma_marshal_req()`:
   - Allocates a Memory Region (MR) via `frwr_alloc()` for the user's `buf` (or uses a pre-cached MR pool).
   - Registers `buf` with the HCA via `ib_post_send(wr=FAST_REG)` to get an rkey.
   - Builds the RDMA header with a `write_list` containing one segment: `(length=n, rkey, addr=buf)`.
5. Posts an `IB_WR_SEND` containing the RDMA header + inline RPC call.
6. Waits for the matching `IB_WC_RECV` with the RPC reply.
7. On completion, invalidates the MR (`IB_WR_LOCAL_INV`) to retire the rkey.
8. Returns `n` bytes read to the user process.

The `frwr_alloc` + `LOCAL_INV` dance is the **Fast Register Work Request + Local Invalidate** pattern. It is the mechanism by which Linux bounds how long each buffer is exposed — the window from `FAST_REG` to `LOCAL_INV` is the capability lifetime for the rkey. If the server misbehaves, the client limits the damage.

### Client stats

```bash
# Per-mount / per-transport RPC-RDMA statistics
cat /sys/kernel/debug/rpc_xprt/xprt-rdma-*/sock_info
mountstats /mnt/vast                     # user-space rpc summary

# Per-NIC RDMA counters
cat /sys/class/infiniband/mlx5_0/ports/1/counters/*
```

Useful counters:

- `tx_rdma_write_bytes` / `rx_rdma_write_bytes` — one-sided bytes moved.
- `tx_rdma_read_bytes` / `rx_rdma_read_bytes` — one-sided reads.
- `ack_timeout` — if nonzero, retransmits are firing.

## Linux `svcrdma` server walkthrough

The Linux NFS server (`nfsd`) talks RPC-RDMA via `svcrdma`. The flow:

1. `svcrdma_recvfrom()` returns one received RPC on an RDMA_RECV completion.
2. Server parses the RDMA header; if there's a non-empty read_list, the server issues an `ib_post_send(wr=RDMA_READ)` to pull the arg payload before it can execute the RPC. (For a `NFS WRITE`, this is where the write data comes from the client.)
3. For a `NFS READ`, the server dispatches to the VFS to get the file data.
4. When the data is ready, `svcrdma_sendto()`:
   - Iterates the client's write_list.
   - For each segment, posts an `ib_post_send(wr=RDMA_WRITE)` with the server's source data and the client's `(rkey, addr)` as destination.
5. After all `RDMA_WRITE`s complete, posts an `IB_WR_SEND` carrying the RPC reply header.

### Server configuration

```bash
# /etc/sysctl.d/90-nfsd-rdma.conf
sunrpc.svc_rdma.max_qp_wr = 4096
sunrpc.svc_rdma.rq_depth = 256
sunrpc.svc_rdma.sq_depth = 512

# Enable NFS-RDMA on port 20049
echo "rdma 20049" > /proc/fs/nfsd/portlist
```

`sunrpc.svc_rdma.max_qp_wr` is the per-QP outstanding work request cap. Too low = server starves itself on parallel reads; too high = HCA resource exhaustion. 2048–4096 is the production range.

## Client mount options

Everything the AI network engineer tunes is a mount option on the client. The canonical mount:

```bash
sudo mount -t nfs -o \
    vers=4.1,                          \
    proto=rdma,                        \
    port=20049,                        \
    nconnect=16,                       \
    rsize=1048576,                     \
    wsize=1048576,                     \
    async,                             \
    actimeo=600,                       \
    nocto,                             \
    noatime                            \
    storage-01:/export/ai /mnt/ai
```

Option-by-option:

- **`vers=4.1`** — NFSv4.1. NFSv4.2 (`vers=4.2`) is also RDMA-capable.
- **`proto=rdma`** — bind to the `xprtrdma` transport. The client will pick an RDMA device via the routing table; it uses the IP that routes to the server.
- **`port=20049`** — the IANA-assigned NFS-RDMA port (NFSv4 TCP is 2049; the RDMA port is 20049 by convention and RFC 5667 / 8166 § 7).
- **`nconnect=N`** — this is the big one. The Linux client creates `N` parallel TCP-RPC or RDMA-RPC transports to the server, round-robins RPC requests across them. For RDMA that means `N` QPs in parallel. A single QP's single-stream RDMA_WRITE BW is bounded by RTT × in-flight; multiple QPs sum. For a single-NIC client, `nconnect=4..16` is the useful range; beyond 16 the gains tail off. For multi-NIC clients, scale with NIC count.
- **`rsize=1048576` / `wsize=1048576`** — RPC payload size for READ / WRITE. 1 MB is the common default; some servers support 4 MB. Must align with the server's `svcrdma` buffer size.
- **`async`** — kernel may ack writes before they hit stable storage. Common for ckpt workloads where throughput wins.
- **`actimeo` + `nocto`** — attribute cache + close-to-open semantics; AI read workloads don't need strict CTO, both speed up metadata.
- **`noatime`** — don't update atime on read; saves a MDS-side write per file. Non-negotiable for streaming datasets.

### What `nconnect` does on the wire

A single RDMA transport is one QP. One QP has a `send_queue` and `recv_queue`; the QP's achievable BW is bounded by in-flight `RDMA_WRITE` × message size × 1/RTT. For a 1 MB write at 5 μs RTT, that's one QP's work-queue-depth of 32 × 1 MB × (1 / 5 μs) ≈ 6.4 GB/s theoretical, in practice 3–5 GB/s.

`nconnect=16` gives 16 QPs between the client host and the server's RDMA endpoint. Linear scale up to the NIC's or the server's bottleneck: 16 × 3–5 GB/s ≈ 48–80 GB/s. At that point you're bounded by the NIC port speed (400 Gb/s = 50 GB/s) — which is the whole point.

Caveat: `nconnect` is a **client-local** concept. Each mount creates its own set of RPC transports. Two mounts of the same server = 2× `nconnect` QPs. Memory and endpoint counts accumulate; the server has to handle them all.

## pNFS — the orthogonal scaling trick

RFC 5661 § 13 and § 17 define pNFS, the "client talks to a separate data server for data operations" extension. With pNFS, the client:

1. Opens the file via the MDS (metadata server).
2. Requests a layout (GETDEVICEINFO / LAYOUTGET).
3. Server returns a layout: "data is on DS1 and DS2, stripe width 1 MB."
4. Client reads directly from DS1 / DS2 — parallel, scales with DS count.

For RDMA, pNFS is layered on top: each DS is an NFS-RDMA server, and the client builds separate RDMA transports to each DS. **VAST implements pNFS over RDMA by default.** NetApp AFF supports pNFS over RDMA for parallel-writeback workloads. Open-source NFS-Ganesha has pNFS support but is less commonly deployed for AI.

For AI, `nconnect` is the dominant scaling knob; pNFS layers independently. Both can be on.

## Observing one READ end-to-end

The lab exercise in `exercise-03` walks this. Preview:

```bash
# On the client host — pre-mount
sudo rpcdebug -m rpc -s rdma,xprt,call
sudo rpcdebug -m nfs -s vfs,read

# Mount with the options above, then:
sudo dd if=/mnt/ai/blob.bin of=/dev/null bs=1M count=1 iflag=direct

# Observe
sudo dmesg -w | grep -E "xprt|rdma"
# The frwr_alloc / fast_reg / rdma_write / local_inv trace is visible.

# Server side — per-op timing
cat /proc/net/rpc/nfsd                 # op counters

# NIC counters pre/post
awk 'NR==1 || /tx_rdma_write/' /sys/class/infiniband/mlx5_0/ports/1/counters/*
```

## Fabric-side config for NFS-oRDMA

The TC1 class contract from Chapter 1 + Chapter 2's GDS plumbing + what NFS-oRDMA adds:

1. **Routing.** The client's chosen NIC for `proto=rdma` is picked by the standard routing table — the one that resolves the server's IP. If you have 8 NICs, ensure the server's subnet has 8 routes (one per client NIC) or use ECMP via `ip route add equalize`. Otherwise all 8 NICs' mounts will route out one NIC.
2. **Port 20049 on firewalls.** NFS-oRDMA uses a different port than classical NFS. Check `iptables -L` + any kernel-level filter.
3. **RoCE GID index.** RoCEv2 uses a specific GID index per NIC (`cat /sys/class/infiniband/mlx5_0/ports/1/gid_attrs/types/0`). The `xprtrdma` client uses the GID matching the routed source IP. If GID selection is wrong, connections hang on `rdma_connect`.
4. **NIC MR cache size.** The Memory Region cache the client uses (`sunrpc.xprt_rdma_memreg_strategy`). Default is `frwr` (Fast Registration). Don't change without reason.
5. **Jumbo frames.** MTU 9000 B. NFS 1 MB READ at 1500 B MTU shreds throughput.

## Common anti-patterns

1. **`nconnect=1` or `nconnect` unset.** A single-QP mount caps at ~15 Gb/s. Always set `nconnect` to 8+ on RDMA mounts.
2. **Missing `port=20049`.** Without it, the mount defaults to port 2049 (NFS over TCP) and the "`proto=rdma`" option is ignored if the server doesn't bind to 2049 for RDMA. Always set both.
3. **Mismatched `rsize` / `wsize` with server `svcrdma` buffer.** Client says 4 MB, server supports 1 MB, server fragments and throughput halves. Keep both sides aligned.
4. **GID mismatch on RoCE.** `rdma_cm_listen` on one GID index, client resolves a different one. Fix the routing + GID selection.
5. **`actimeo=0` or `sync` on dataset reads.** Each file open triggers a MDS roundtrip. Set `actimeo=600` + `nocto` for datasets.
6. **No PFC on TC1 at the storage leaf.** NFS-oRDMA will run, but every ECN mark becomes a slow-motion restart; throughput degrades under congestion. PFC on TC1 is mandatory.
7. **Running NFSv3 and expecting pNFS.** pNFS needs NFSv4.1+. NFSv3 over RDMA exists (`vers=3,proto=rdma`) but misses pNFS and some of the newer tuning knobs.

## The RFC 8167 bidirectional note

RFC 8166 v1 as originally written was request-response only; the server could not initiate RPCs back to the client (needed for NFSv4.1 session recalls and layout recalls). RFC 8167 extends RPC-RDMA v1 with a **backchannel**: the server opens a reverse QP to the client for callbacks.

Linux `xprtrdma` + `svcrdma` implement RFC 8167 by default on NFSv4.1+. From the fabric engineer's seat: it means the storage server will initiate connections back to the client. Any stateful firewall rules need to allow bidirectional RDMA_CM traffic.

## Summary

- **NFS-over-RDMA** is NFSv4.x on top of **RPC-over-RDMA v1** (RFC 8166) with a bidirectional extension (RFC 8167). It is not a protocol in its own right.
- The RPC-RDMA header carries **chunk lists** — `(length, rkey, addr)` segments in client memory that the server reads from (read list) or writes to (write list / reply chunk). Large payloads travel as `RDMA_READ` / `RDMA_WRITE`; small payloads inline in a `SEND`.
- A `NFS READ` flow: client SEND with a write_list → server `RDMA_WRITE` of the file data to the client's registered buffer → server SEND of the RPC reply. Four verbs ops total.
- The Linux client is **`xprtrdma`** (`frwr_alloc` + `LOCAL_INV` for MR lifecycle); the server is **`svcrdma`**. Both are enabled by default on recent kernels.
- The dominant client-side tuning knob is **`nconnect`** — 1 QP per N; 8–16 is the sweet spot per NIC. `rsize=1M`, `wsize=1M`, `vers=4.1+`, `proto=rdma`, `port=20049`, `noatime` are the standard set.
- **pNFS** (RFC 5661 § 13) layers on top: multiple data servers, parallel reads. VAST + NetApp support it; NFS-Ganesha supports it; it's orthogonal to `nconnect`.
- Fabric-side: MTU 9000, PFC on TC1, DSCP 10, port 20049 open, correct RoCE GID, multi-NIC routing for `nconnect` scale-out.

Chapter 5 turns to the capacity side: the dataset + checkpoint bandwidth budget.
