# exercise-07: UEC v1.0 Specification Read-through

**Estimated effort:** 2 hours

## Objective

Perform a **targeted read** of the Ultra Ethernet Specification v1.0 (June 2025) — not cover-to-cover, but focused on the five pillars named in Chapter 7 — and produce an **engineer's annotation document** that ties each UEC feature to the RoCEv2 pathology it addresses. The deliverable is the two-page briefing you would hand to an architect who asks "what does UEC actually change?"

## Prerequisites

- Chapter 1 (RoCEv2 end-to-end), Chapter 2 (DCB / PFC / ECN), Chapter 4 (Spectrum-X), Chapter 5 (hyperscaler case studies), and Chapter 7 (UEC) of this module.
- The UEC v1.0 specification — download from [ultraethernet.org](https://ultraethernet.org/).
- The UEC v1.0 overview whitepaper — [ultraethernet.org](https://ultraethernet.org/wp-content/uploads/sites/20/2023/10/23.07.12-UEC-1.0-Overview-FINAL-WITH-LOGO.pdf).
- (Ideal) At least one secondary read from the UEC member sites (NVIDIA, Microsoft, Arista, Broadcom, etc.) publicly discussing UEC alignment.

## Problem statement

Your architect has heard of UEC and wants to know "what does it actually change, when do we care, and what should we buy differently now." Your reading-plus-notes brief is their input.

## Requirements

Deliver one document (`uec-brief.md`), ~1500–2000 words, structured as:

### 1. The five pillars, mapped to pathology

A table:

| UEC pillar | Problem in RoCEv2 it addresses | How RoCEv2 copes today (if at all) | Spec section reference |

Rows must cover (at minimum):
- Packet spraying with out-of-order delivery.
- Flexible ordering semantics (message vs. packet).
- Receiver-driven credit flow control.
- In-band telemetry for congestion signalling.
- In-network collectives (INC).

For "problem in RoCEv2," be specific: not "congestion" but "end-to-end ECN loop latency on a two-tier fabric is ~RTT, 10–50 μs, which is comparable to the duration of one NCCL chunk at 400 Gb/s."

### 2. Three annotated quotes

Pick three specific paragraphs from the UEC spec (section references required). For each:

- The exact quote (2–6 lines).
- The spec section.
- A 3–5 sentence annotation in your voice: what the paragraph is saying, why it matters for AI workloads, and what it changes vs. today's RoCEv2.

The three must collectively span at least two of the five pillars. Ideally they span: (a) a transport-header / packet-level concept, (b) a congestion-control / credit concept, (c) an INC or ordering-semantics concept.

### 3. What RoCEv2 fallback looks like

A short section (~300 words) on the UEC fallback story. If a UET NIC is connected to a non-UET switch (or vice versa), what happens? Quote the spec; explain to the architect why this matters for staged migrations.

### 4. Who has committed and what ships

A short bullet section (~200 words):

- UEC steering members (the eight named in Chapter 7).
- At least two public statements of direction from vendor roadmaps or conference talks (Broadcom, NVIDIA, Microsoft, Meta — pick what you can source).
- Shipping-today status: which silicon / NICs are UEC-aligned as of your reading date.
- A conservative estimate of when UET will be the mainstream for new AI fabric builds (give a year range, justified).

### 5. The architect's three questions

Three concrete decisions they should make now:

- Should we buy UEC-capable silicon in the next refresh (yes/no + 1-sentence justification).
- Should we delay a planned RoCE build to wait for UET (yes/no + 1-sentence justification).
- Should we prototype UET today (yes/no + 1-sentence justification).

### 6. Risks and open questions

Three honest risks or open questions. Chapter 7 names several (vendor fragmentation, NIC complexity, workload readiness, good-enough problem). Pick three you consider most relevant to your organisation and argue each.

## Starter guidance

- **Don't read the spec cover-to-cover.** It's long. Use the table of contents as a map. The overview whitepaper is a readable 20-minute primer; read it first.
- **Anchor the annotations.** Every claim should be either a UEC spec section reference or a cross-reference to an earlier chapter of this module.
- **For the shipping-today section, be honest about uncertainty.** Vendor roadmaps shift. State your reading date explicitly.
- **The architect's three questions are the most valuable output.** Spend time on them. The pillar table gets you the vocabulary; the questions are the decision.
- **Keep the tone grounded.** UEC marketing is exuberant. Your brief should be measured.

## Acceptance criteria

You pass this exercise if your document meets **all** of:

- [ ] The five-pillar table has at least five rows and the "problem in RoCEv2" column is specific (names latencies, counters, or operational pathologies — not just "congestion").
- [ ] Each annotated quote has a correct spec-section reference, a 3–5 sentence annotation, and ties back to a pathology in Chapter 1 or 2.
- [ ] The RoCEv2 fallback section quotes or cites the spec's fallback / interop language.
- [ ] The who-has-committed section cites at least two primary sources (not restatements of this module).
- [ ] The architect's three questions each take a position (not "it depends") and are justified in one sentence.
- [ ] You do not claim any UEC product is shipping unless you can cite the vendor's announcement.
- [ ] Your reading date is stated at the top.

## Stretch goals

- **Cross-reference against IB.** For each of the five UEC pillars, note which IB feature (from `mod-103`) it parallels. UEC credit-based flow control ↔ IB link-layer credits. UEC INC ↔ SHARP. UEC packet spraying ↔ IB adaptive routing. This is useful for making the "UEC closes the gap to IB" argument.
- **Cross-reference against Spectrum-X.** For each pillar, note what Spectrum-X does today in that space. This frames UEC as "Spectrum-X, standardised."
- **Workload impact note.** Pick one AI workload (e.g., a specific NCCL collective) and describe how it would run differently on a UET fabric than on a RoCEv2 fabric. Be specific — same packet count? Different? Different reorder depth required?
- **Procurement checklist.** Draft a one-page "when procuring a new 400G switch / NIC, look for these UEC features in the datasheet" checklist for the architect.

## Submission format

Commit to your personal fork of the paired solutions repo as `mod-104/exercise-07/`:

- `uec-brief.md` — the brief.
- `sources.md` — UEC spec revision, whitepaper date, vendor statements with URLs and access dates.
- `annotations/` — optional: your UEC spec highlights / PDF annotations.
