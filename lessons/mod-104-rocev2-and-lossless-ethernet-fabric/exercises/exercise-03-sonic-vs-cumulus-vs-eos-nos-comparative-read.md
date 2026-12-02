# exercise-03: SONiC vs. Cumulus vs. EOS NOS Comparative Read

**Estimated effort:** 2 hours

## Objective

Produce a **portable comparison dossier** of the three leading AI-RoCE NOSes — SONiC, NVIDIA Cumulus, and Arista EOS — that maps the twelve-knob matrix from Chapter 3 to the actual syntax, workflow, and operational feel of each. Pick one as your "target NOS" for your own fabric and write a concrete build plan for it.

The dossier is not a NOS textbook. It is the document you reach for when a bake-off meeting asks "how would you turn PFC on in each of these?" — and you can answer with specific syntax in sixty seconds. This is a **reading-and-synthesis** exercise, not a hands-on lab.

## Prerequisites

- Chapter 3 of this module.
- Access to the public documentation for each NOS:
  - SONiC — [github.com/sonic-net/SONiC](https://github.com/sonic-net/SONiC) (QoS and buffer docs under `/doc/qos/`).
  - NVIDIA Cumulus — [docs.nvidia.com/networking-ethernet-software/cumulus-linux](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/).
  - Arista EOS — [arista.com/en/support/product-documentation](https://www.arista.com/en/support/product-documentation).
- Optional: a sim / cEOS-lab / Cumulus-VX / SONiC-VM instance where you can validate at least one snippet.

## Problem statement

You are the AI Network Engineer for a new 1024-GPU training pod. The hardware purchasing committee has shortlisted:

- **Option A**: Celestica DX1036 + Innovium/Marvell silicon, SONiC.
- **Option B**: NVIDIA SN5600 (Spectrum-4), Cumulus Linux + NetQ.
- **Option C**: Arista 7700R4-class AI switches, EOS + CloudVision.

You own the fabric-side build. Produce a dossier that makes the decision boundary legible, plus a **concrete build plan** for whichever NOS you recommend.

## Requirements

Deliver one document (`nos-dossier.md`), ~2500–3500 words, in four parts.

### 1. The twelve-knob matrix, filled in

Reproduce Chapter 3's table and fill every cell. Add one column per NOS showing the exact configuration snippet (CLI, NVUE, or config-DB JSON). Where a knob is not supported, say so explicitly rather than skipping. Minimum rows:

- Trust DSCP
- DSCP→TC map
- PFC on priority 3
- PFC watchdog
- ETS bandwidth / strict priority
- WRED thresholds on TC3
- ECN marking
- BGP neighbor (unnumbered or /31)
- EVPN L3 VNI
- Buffer profile selection
- Telemetry / streaming export
- PFC counter inspection command

### 2. Operational feel

A short (~400 words) section per NOS covering:

- What's the config model (Linux configDB? Transactional NVUE? Classic CLI?)
- What's the primary automation path (Ansible, Jinja, gNMI, YANG)?
- How do you do *change management* (candidate commits, rollback, confirm, ZTP)?
- What's the signature strength and the signature weakness?

Write this in your voice. It should be opinion-forward, grounded in docs you read, not marketing.

### 3. Recommendation

One paragraph: which NOS do you recommend for the 1024-GPU pod, and why? The decision must engage with **at least two** of:

- Operational staff experience.
- Hardware SKU availability / pricing.
- Automation pipeline fit.
- Observability story (NetQ vs. gNMI+Prometheus+Grafana vs. CloudVision).
- Future-proofing (UEC alignment, Spectrum-X availability, etc.).

### 4. Build plan for the chosen NOS

A step-by-step plan for the fabric build, with specific commands. ~500–800 words. Must include:

- The platform-specific buffer profile you'll apply, by name.
- The DSCP→TC mapping command.
- The PFC-and-watchdog command set.
- The BGP underlay (unnumbered or numbered) decision and the commands to bring up one leaf-spine link.
- The two commands you'll bind to a cron for ongoing health monitoring (PFC counters + WRED marks).

## Starter guidance

- **Spend an hour on the SONiC source tree.** SONiC's documentation is scattered but the source is authoritative. `/doc/qos/qos_buffer_model.md` and `/doc/pfc/pfc.md` are the two must-reads.
- **For Cumulus, start from the NVUE guide and walk the Chapter 3 snippet into `nv config diff`.** The documentation is clean; the hardest part is finding the right term (e.g., "traffic-pool" vs. "scheduler").
- **For EOS, Arista's AI Networking page is the best starting point** — it bundles the PFC/ECN/buffer settings into a single reference. CloudVision Portal docs are secondary.
- **When a vendor doc says "see release notes for supported platforms,"** check what silicon is in your option. SONiC on Marvell Teralynx behaves differently from SONiC on Broadcom Tomahawk; Cumulus on Spectrum-4 is different from Cumulus on Spectrum-3.
- **Write the dossier for your future self in six months.** If you can't understand your own notes, a colleague certainly can't.

## Acceptance criteria

You pass this exercise if your dossier meets **all** of:

- [ ] The twelve-knob matrix has a filled cell for every row × every NOS (or an explicit "not supported").
- [ ] Each snippet is a real, compilable NOS fragment — not pseudo-code or a hand-wave.
- [ ] The three "operational feel" sections are specific — each one names at least two tool / API / behaviour details that the two other sections do not name.
- [ ] The recommendation names at least two decision axes and takes a position (not "it depends — depends on what").
- [ ] The build plan is **reproducible by a colleague** — they can open the document, copy-paste commands, and bring up a leaf.
- [ ] The health-monitoring cron commands are real NOS commands, not placeholders.

## Stretch goals

- **Fourth NOS — Cisco NX-OS or Juniper Junos.** Add one of the two to the matrix. Your recommendation does not need to change; the matrix is richer.
- **Automation prototype.** Instead of just naming the automation path, write a minimal Ansible playbook (or equivalent) that applies the DSCP mapping + PFC enable on a single interface. Keep it under 50 lines.
- **Cost model.** Add a per-400G-port cost estimate per option (public pricing or MSRP from vendor sites). Note the caveat that bulk pricing differs.
- **The two-year refresh question.** Add a section on which NOS is best positioned for a 2028 UEC-native refresh. Cite the UEC member list and public vendor roadmap statements.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-104/exercise-03/`:

- `nos-dossier.md` — the full dossier.
- `snippets/` — if you prototyped any Ansible / NVUE / EOS config outside the dossier.
- `sources.md` — every documentation URL you read, with revision / last-updated dates.
