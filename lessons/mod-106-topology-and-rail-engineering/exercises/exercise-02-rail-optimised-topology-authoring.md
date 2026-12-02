# exercise-02: Rail-Optimised Topology Authoring

**Estimated effort:** 3 hours

## Objective

Author a **machine-readable topology description** for a 4-SU (1024-GPU) DGX H100 rail-optimised fat-tree, plus the derived **cabling diagram**, **NCCL topology file**, and a one-page **topology README** explaining the design decisions. End state — a design packet a data-centre installer could cable the pod from, and a NCCL runtime could consume, without needing to ask you clarifying questions.

## Prerequisites

- Chapter `01-clos-and-fat-tree-first-principles.md` and `02-rail-optimised-fat-tree.md`.
- Exercise 01 completed (for the parameter-derivation skill).
- Familiarity with YAML (NVIDIA Air / Containerlab topology format) or the format of your preferred digital twin.
- Reference [NCCL topology-file documentation](https://github.com/NVIDIA/nccl/blob/master/doc/README.md) and the DGX H100 reference-architecture PDF.

## Problem statement

The procurement team is finalising the switch order for a new 4-SU pod. Before the order ships you must deliver three artefacts so the install team and the platform-engineering team can start building without you:

1. **A topology description** (`topology.yaml` or `topology.clab.yaml`) that lists every switch, every server, every link, and every cable's expected type. Machine-readable; version-controlled.
2. **A cabling diagram** (`cabling.csv`) derived from the topology — one row per cable, with cable ID, source `(server/switch, port)`, destination `(switch, port)`, cable type (DAC/AOC/pluggable), and physical-length band.
3. **An NCCL topology file** (`topo.xml`) that reflects the per-server GPU-to-NIC-to-PCIe-root pairing for the 8 CX-7 NICs in a DGX H100. (You can derive from NVIDIA's reference `topo.xml` for DGX H100 — the point is that you understand the shape of the file.)
4. **A `topology-README.md`** explaining the design decisions, the rail-alignment invariants, and the fault-domain description.

The target pod is identical to Chapter 1's worked example: 4 SU = 128 DGX H100 servers = 1024 H100 GPUs. 8 compute rails. 32 compute leaves (4 per rail × 8 rails). 16 compute spines (2 per rail × 8 rails). 1:1 compute fabric.

Scope note: the exercise is the compute fabric. Storage and management fabrics are out of scope for this exercise (see `mod-108`).

## Requirements

### Deliverable 1 — topology description

A machine-readable YAML or equivalent that lists:

- 128 servers (`srv-001 … srv-128`), each with 8 compute NICs (`eth0 … eth7` or `mlx5_0 … mlx5_7`).
- 32 compute leaves (`leaf-r0-01 … leaf-r7-04` — one group of 4 leaves per rail).
- 16 compute spines (`spine-r0-01 … spine-r7-02` — one group of 2 spines per rail).
- Every server → leaf link, obeying the rail-alignment rule.
- Every leaf → spine link within a rail.
- No cross-rail links.

Automate generation; do not hand-write 500+ link entries. A short Python / Jinja2 script that iterates the rail-alignment rule is acceptable (preferred).

### Deliverable 2 — cabling diagram

A `cabling.csv` with columns:
- `cable_id` (unique identifier).
- `src_device` (e.g., `srv-017`).
- `src_port` (e.g., `mlx5_3`).
- `dst_device` (e.g., `leaf-r3-01`).
- `dst_port` (e.g., `swp17`).
- `cable_type` (e.g., `NDR 400G DAC`, `NDR 400G AOC`, `NDR 400G DR4 pluggable + fibre`).
- `length_band` (e.g., `<3m`, `3-30m`, `30-100m`, `>100m`).
- `rail_id` (0–7; required on server-leaf and leaf-spine entries).

Derived from the topology description. Any inconsistency between topology and cabling is a bug in your generator.

### Deliverable 3 — NCCL topology file

A `topo.xml` for one DGX H100 server, following the NCCL topology-file schema. The point of this deliverable is to show you understand:
- The per-GPU PCIe path.
- The per-NIC PCIe path.
- The GPU-to-NIC "closest" relationship NCCL will encode (GPU `X` ↔ NIC `X`).
- How `NCCL_TOPO_FILE=/opt/nvidia/nccl/topo.xml` will be consumed at `ncclCommInitRank` time.

You may adapt NVIDIA's published DGX H100 `topo.xml` as a starting point. Include a comment explaining what each major section does.

### Deliverable 4 — topology README

A `topology-README.md` that documents, in 500–800 words:

- **The design decision.** Rail-optimised fat-tree chosen because [reasons from Chapter 2].
- **The rail-alignment invariant.** Precisely stated: "server `s` port `p` → any leaf in `leaf-r{p}-*`". How this is enforced in the generator. How a digital twin (Chapter 5) would detect a violation.
- **The fault-domain description.** What happens if one leaf fails? One spine? A whole rail? One server? Enumerate the degradation per scenario.
- **The NCCL env-var baseline** your pod will ship with — at minimum `NCCL_IB_HCA`, `NCCL_TOPO_FILE`, `NCCL_PXN_DISABLE`, `NCCL_P2P_PXN_LEVEL`, `NCCL_IB_GID_INDEX`. (Reference `mod-105` Chapter 3.)
- **The nine-item design-review checklist from Chapter 2** — checked off, with evidence.

## Starter guidance

- **Automate the YAML generation.** 128 servers × 8 NICs = 1024 downlinks; 32 leaves × 32 uplinks = 1024 uplinks. Writing 2048 YAML entries by hand is boring and error-prone. A 40-line Python script using a Jinja2 template is enough.
- **Choose the leaf-assignment function deliberately.** The invariant "server `s`'s nic-`p` goes to leaf in `leaf-r{p}-*`" leaves open which specific leaf. A sensible assignment: `leaf-r{p}-{(s - 1) // 32}` (servers 1–32 go to leaf-`r{p}-0`; servers 33–64 go to leaf-`r{p}-1`; etc.). Document the function you picked.
- **Cable types are predictable.** Server-to-leaf is same-rack → DAC. Leaf-to-spine is in-row → AOC (if < 30 m) or short-reach pluggable (if longer). Super-spine is not present at 4-SU pod size.
- **Don't hand-roll the NCCL topology file from scratch.** Start from NVIDIA's reference file. You are learning the schema, not inventing it.
- **Be strict with rail-alignment**. If your generator ever produces a cable from `srv-X eth3` to `leaf-r5-01`, your logic is wrong; stop and fix it. This is the single invariant Chapter 2 is about.

## Acceptance criteria

You pass if your deliverables satisfy **all** of:

- [ ] `topology.yaml` (or equivalent) lists all 128 servers, 32 leaves, 16 spines, and all links.
- [ ] Every server-to-leaf link obeys `server_port X → leaf_rail X` — no cross-rail links.
- [ ] Every leaf-to-spine link stays within one rail.
- [ ] `cabling.csv` derived automatically; row-count matches the topology's link-count.
- [ ] Cable types assigned based on a stated length-band assumption.
- [ ] `topo.xml` provided and explained; references per-GPU / per-NIC PCIe paths for a DGX H100.
- [ ] `topology-README.md` covers the five required sections.
- [ ] The nine-item Chapter 2 checklist passes (or any failure is explicitly documented and justified).
- [ ] Generation script committed; topology is reproducible from source.

## Stretch goals

- **Validate in a digital twin.** Load your topology into NVIDIA Air or Containerlab (Chapter 5). Run the ping / routing / rail-alignment-check / ECMP-distribution sanity tests. Attach the passing output.
- **Wiring-mistake injection.** Deliberately flip one cable (e.g., `srv-017 eth3` → `leaf-r5-01` instead of `leaf-r3-01`) and show that your validation detects it. The output should name the exact violated cable.
- **8-SU scale.** Re-derive at 8 SU (2048 GPUs). Generate the topology. Show the formulas that scale from 4-SU: `leaves_per_rail = 8`, `spines_per_rail = 4`, bisection = 409.6 Tb/s. Super-spine not required at 8 SU.
- **Spectrum-X variant.** Re-emit the same topology for a Spectrum-X Cloud Ethernet deployment — same rail-alignment, Spectrum-4 switches, SONiC NOS. Point out the parts that are identical and the parts that change (NOS, routing protocol, VLAN vs. partition-key for isolation).
- **Documentation generator.** Add a one-page auto-generated topology diagram (via `graphviz` or similar) from the topology description. Include it in `topology-README.md`.

## Submission format

Commit to your paired solutions repo as `mod-106/exercise-02/`:

- `topology.yaml` — the machine-readable topology description.
- `generator.py` (or equivalent) — the script that produced the topology.
- `cabling.csv` — the cabling diagram.
- `topo.xml` — the NCCL topology file.
- `topology-README.md` — the design documentation.
- `diagrams/` (if using the stretch goal) — one rendered topology diagram.
- `validation/` (if using the digital-twin stretch goal) — the test outputs.
