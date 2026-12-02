# exercise-03: NFS-over-RDMA and RPC-over-RDMA v1 Walk

**Estimated effort:** 2 hours

## Objective

Walk a single NFS `READ` through the full RPC-over-RDMA v1 protocol — from the client mount through `xprtrdma`, onto the wire, into `svcrdma`, back to the client — and produce a trace-annotated protocol walk-through document.

This is the artefact Chapter 4 called "the thing that distinguishes operators who run NFS-oRDMA from operators who understand what's on the wire."

End state: a walk-through someone could use as a reference when debugging their first NFS-oRDMA incident.

## Prerequisites

- Chapter `04-nfs-rdma-and-rpc-rdma-v1.md` (the protocol).
- RFC 8166 (RPC-over-RDMA v1) — you will cite sections.
- RFC 5661 (NFSv4.1) — reference for the `READ` COMPOUND op.
- Access to:
  - A Linux NFS-RDMA server (Linux `nfsd` with `rdma 20049` in `/proc/fs/nfsd/portlist`, or a VAST / NetApp box exposing NFS-oRDMA).
  - A Linux client with `xprtrdma` loaded.
  - Two RDMA-capable NICs (bare metal or SR-IOV).
  - `rpcdebug`, `tcpdump`, `rdma-core` tools.

Simulated / lab alternative: on a single Linux box, run `nfsd` and loopback-mount with `proto=rdma` via `rxe` (software RDMA). `modprobe rdma_rxe; rdma link add rxe_0 type rxe netdev eth0`. The protocol walk is identical.

## Problem statement

You are the AI network engineer for a new pod that will use VAST (NFS-over-RDMA) for data + checkpoints. Before the pipeline integration begins, write a walk-through that:

1. Walks one NFS `READ` through the protocol, step by step, on the wire.
2. Annotates each step with the relevant RFC 8166 and RFC 5661 citation.
3. Produces a minimal reproducible trace on your lab box.
4. Shows how the trace changes with `nconnect=1` vs. `nconnect=16`.

The point is not just the write-up — it is the hands-on. Running the trace is the exercise.

## Requirements

Deliver `exercise-03/nfs-rdma-walk.md` structured as the following six sections.

### Section 1 — Setup

- Server identity: Linux `nfsd` on `rxe` or a vendor box.
- Client identity: Linux `xprtrdma` version, kernel, OFED.
- NIC identity on both sides; link speed, GID index for RoCE (if applicable).
- The mount command, with all options.
- The test file: how created, size, path.

### Section 2 — Protocol walk

Walk through a single `pread(fd, buf, 1_048_576, 0)` on the client:

1. User-space call enters the kernel at `sys_pread64`.
2. NFSv4.1 layer builds a COMPOUND procedure: `SEQUENCE + PUTFH + READ(stateid, offset=0, count=1M)`.
3. RPC layer invokes `xprt_rdma_send_request()`.
4. `xprt_rdma_marshal_req()`:
   - Allocates a FRWR MR for the user buffer.
   - Builds the RDMA header: `xid`, `vers=1`, `credit`, `type=RDMA_MSG`, `write_list=[(length=1M, rkey=X, addr=Y)]`.
   - Posts `IB_WR_SEND` with the RDMA header + inline COMPOUND payload.
5. Server: `svcrdma_recvfrom()` completion.
   - Parses RDMA header, extracts write_list.
   - Dispatches COMPOUND to `nfsd_proc_v4_compound()`.
   - For `READ`, calls `nfsd_read()` which reads from local backing storage.
6. Server: `svcrdma_sendto()`:
   - Posts `IB_WR_RDMA_WRITE` with source=file data, destination=`(rkey, addr)` from client.
   - On completion, posts `IB_WR_SEND` with the RPC reply header.
7. Client: `IB_WC_RECV` completion with reply header.
   - RPC layer matches XID.
   - Issues `IB_WR_LOCAL_INV` to invalidate the MR.
   - Returns 1 MB to user space.

For each numbered step, cite:

- The source file in the Linux kernel (`net/sunrpc/xprtrdma/*.c`, `fs/nfsd/*.c`, `net/sunrpc/svc_rdma.c`).
- The RFC section — e.g. RFC 8166 § 4.1 for the RDMA header format, § 4.2 for chunk lists, § 4.3.2 for RDMA_MSG; RFC 5661 § 18.22 for `READ`.

### Section 3 — Trace capture

Capture a trace of exactly one `READ` on your lab box:

```bash
# On the client
sudo rpcdebug -m rpc -s rdma,xprt,call
sudo rpcdebug -m nfs -s vfs,read

# Pre-trace NIC counters
sudo cat /sys/class/infiniband/<dev>/ports/1/counters/tx_rdma_write_bytes
sudo cat /sys/class/infiniband/<dev>/ports/1/counters/rx_rdma_write_bytes

# The one-shot READ
sudo dd if=/mnt/nfs-rdma/testfile of=/dev/null bs=1M count=1 iflag=direct

# Post-trace NIC counters (compute delta)
# Capture kernel log
sudo dmesg -t -w | tee /tmp/nfs-rdma-trace.log &
sleep 1 && kill %1

# Disable
sudo rpcdebug -m rpc -c
sudo rpcdebug -m nfs -c
```

Commit:

- The trace log (sanitised if needed).
- The NIC counter delta.
- Annotation: map lines in the trace to the steps in Section 2.

### Section 4 — The chunk-list dissection

From the trace or a `tcpdump` on `rxe0`:

- Show the raw bytes of the RDMA header for the READ request.
- Decode: xid, version, credit, type, write_list entries, inline RPC bytes.
- Confirm the write_list carries exactly one segment of `length=1M`.

If you have a packet capture, include a `scapy` or hex-dump breakdown. If not, point to the kernel log line where `xprt_rdma_marshal_req()` logs the header fields.

### Section 5 — `nconnect` effect

Repeat the test with two mounts:

- Mount 1: `nconnect=1`.
- Mount 2: `nconnect=16`.

Measure:

- Single-reader BW on each (`dd` or `fio` with 1 thread).
- Multi-reader BW on each (`fio` with 16 threads).
- Number of QPs on the client (`rdma resource show`).
- Per-QP utilisation (`cat /sys/class/infiniband/<dev>/ports/1/counters/*`).

Produce the table + a 2-paragraph explanation of what changed and why.

### Section 6 — RFC citations + issues

Three RFCs to cite in Section 2 steps:

- **RFC 8166** sections 4.1 (header), 4.2 (chunks), 4.3 (message types), 7 (port 20049), 8 (security considerations).
- **RFC 8167** section 2 (bidirectional callback channel).
- **RFC 5661** sections 2.9 (sessions), 15.1 (COMPOUND), 18.22 (READ).

List any issues you encountered:

- Kernel version mismatches.
- `svcrdma` buffer size vs. client `rsize`.
- GID index wrong.
- Port 20049 blocked by firewall.
- Any `<!-- needs-research: -->` notes.

## Starter guidance

- **Use `rxe` for the lab if you don't have real RDMA hardware.** It is slow but the protocol walk is identical. `modprobe rdma_rxe` and `rdma link add rxe_0 type rxe netdev <iface>`.
- **Enable `rpcdebug` *before* the trace mount.** Mount-time events are useful; enabling after mount misses them.
- **For the chunk-list dissection**, `tcpdump -i <iface> -w trace.pcap port 20049` captures the wire format (as RoCE UDP or iWARP TCP). Wireshark can decode RDMA CM and RPC-RDMA.
- **For `svcrdma` deep dive**, the source is in `net/sunrpc/xprtrdma/svc_rdma_sendto.c` and `svc_rdma_recvfrom.c`.
- **`nconnect` is per-mount-session.** Changing it requires a fresh mount; umount, remount with new value.
- **Document surprises.** If `tx_rdma_write_bytes` didn't increment on a READ (because the client did `RDMA_READ` instead of the server doing `RDMA_WRITE`), note it. Some NFS-oRDMA implementations and mount options affect direction.

## Acceptance criteria

You pass if `exercise-03/nfs-rdma-walk.md` has **all** of:

- [ ] All six sections present.
- [ ] Section 2 walks every numbered step with both a kernel source citation and an RFC citation.
- [ ] Section 3 includes a captured trace from a real `READ` on your lab.
- [ ] Section 4 decodes at least the RDMA header fields of one captured request.
- [ ] Section 5 includes a measurement table showing `nconnect` scaling.
- [ ] RFC citations are correct and section-level (not just RFC-level).
- [ ] Every surprising / unverified value has a `<!-- needs-research: -->` marker.
- [ ] Total length 1,500–3,000 words. Commit raw traces alongside.

## Stretch goals

- **The `WRITE` walk.** Repeat the exercise for an NFS `WRITE`. Which chunk list is used (read_list, not write_list)? What's the direction of the `RDMA_READ` the server issues?
- **The `nfs-ganesha` server.** Run the same trace against `nfs-ganesha` with its own RDMA backend. Any differences?
- **RFC 8167 backchannel.** Design an experiment to observe a NFSv4.1 session recall or layout recall on the backchannel. Which kernel debug flags expose the reverse QP?
- **pNFS over RDMA.** If your server supports pNFS (VAST does; Linux `nfsd` has partial support), capture the `GETDEVICEINFO` + `LAYOUTGET` + READ-to-DS flow. Compare to the non-pNFS path.
- **Fault injection.** Use `tc netem` or `rdma_ucm` controls to introduce packet drops; observe how `xprtrdma` + `svcrdma` recover (timeouts, retries, reconnects).

## Submission format

Commit to your paired solutions repo as `mod-108/exercise-03/`:

- `nfs-rdma-walk.md` — the main deliverable.
- `traces/` — the `dmesg` output, `tcpdump` pcap (if captured), NIC counter deltas.
- `scripts/` — the one-shot test script that runs the trace reproducibly.
- `(optional) nconnect-benchmarks/` — stretch-goal `fio` runs and plots.
