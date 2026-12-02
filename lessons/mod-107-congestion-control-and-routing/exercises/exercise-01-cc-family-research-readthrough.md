# exercise-01: Congestion-Control Family Research Readthrough

**Estimated effort:** 3 hours

## Objective

Produce a **comparative read-through document** of the seven canonical data-centre congestion-control papers covered in Chapter 1 — DCQCN, HPCC, TIMELY, Swift, EQDS, IRN, and DCTCP. End state: you can walk into a design review and explain, from memory, which paper chose which trade-off, which switches and NICs each algorithm requires, and where each one would show up in your fabric's roadmap.

Not a synthesis essay — a *structured extraction* document, so the output is referenceable six months later and auditable by a peer.

## Prerequisites

- Chapter `01-cc-family-research.md` (the research-paper family map).
- Chapter `06-ecn-aqm-pfc-standards.md` (so RFC 3168, RFC 7567, 802.1Qbb are in head).
- The seven papers from the chapter's primary references. All are freely available (ACM DL PDF, USENIX open access, or author-posted PDFs via a web search on `<first_author> <paper_title> SIGCOMM/NSDI`).
- A reading afternoon.

## Problem statement

Your platform team is evaluating a switch to UEC-compliant hardware on the next pod. To brief the architecture review, you need to present the research landscape the UEC spec descends from. The deliverable is a single document — `cc-family.md` — that can be read in 15 minutes, cited in a slide deck, and defended under questioning from an architect who knows the material.

The structure is non-negotiable (so the document is comparable to other engineers' versions). The content is yours.

### The per-paper rubric (seven papers × these ten rows)

For *each* of the seven papers, extract and record:

1. **Citation** — authors, venue, year, DOI/URL.
2. **One-sentence problem statement** — what pathology does the paper attack? (From the paper's intro.)
3. **Signal source** — what does the control law consume? (ECN, INT, RTT, credit, SACK — one or more.)
4. **Signal site** — where is the signal extracted? (Switch queue, NIC timestamp, receiver scheduler.)
5. **Response locus** — where does the response happen? (Sender NIC rate, sender cwnd, receiver credit, selective retx.)
6. **Transport dependency** — what transport does it assume? (TCP, RoCEv2 RC, custom NIC-side transport, datagram.)
7. **Switch requirements** — what must the switch do that it may not already? (Nothing, ECN, INT, flexible ordering, per-hop telemetry.)
8. **NIC requirements** — what must the NIC do? (Nothing, hardware timestamps, SACK-like retx, reorder buffer, credit grant.)
9. **Deployment evidence** — what does the paper claim in the eval section? Workloads tested, scale, headline number. One sentence.
10. **Where it lives in production (if anywhere) in 2026** — your inference, cited to the module's references. (DCQCN → Spectrum / ConnectX production; Swift → Google Pony-Express; HPCC → some Alibaba fabrics, pieces in Spectrum-X hardware CC; EQDS → research + UEC inspiration; IRN → UEC transport layer; TIMELY → superseded by Swift at Google; DCTCP → RFC 8257, Linux kernel default for DC TCP.)

The rubric is intentionally dense. Expect 300–500 words per paper.

## Requirements

Deliver `cc-family.md` containing:

1. **A seven-row comparison table.** One row per paper. Columns (abbreviated): citation | one-sentence summary | signal | site | response | switch req | NIC req | prod. evidence. This is the "glanceable" section. One page max.

2. **The per-paper extract** — seven sections, one per paper, each with the ten rows filled in. Use consistent headings so a reader can jump between papers.

3. **Trade-off map.** A 2D diagram (ASCII art or embedded PNG) that places the seven papers on axes `switch sophistication required` × `NIC sophistication required`. The Chapter 1 version is provided; your version may be identical or re-drawn for clarity.

4. **Four cross-cutting observations.** 100–200 words each, your synthesis:
   - **What signal is "won" in production?** (ECN is nearly universal; delay is Google; INT is coming but not yet default; credit is UEC's bet.)
   - **Where does the complexity move?** (More capable NICs or more capable switches — and why the choice matters for fleet procurement.)
   - **What does "requires PFC" cost?** (Operational burden + deadlock risk + tuning + watchdog.)
   - **If you had to pick one paper from this list to read first for a new hire, which, and why?**

5. **Role-relevance notes.** Three bulleted paragraphs:
   - Which of the seven papers would you re-read before a DCQCN tuning session (Chapter 2)? Why?
   - Which would you re-read before designing a packet-spraying fabric (Chapter 3)? Why?
   - Which would you re-read before a UEC vendor pitch (Chapter 5)? Why?

6. **Citation hygiene.** Full citation at the top of each per-paper section. DOI or URL to the paper's canonical source (ACM DL, USENIX, author's page). Not a secondary link.

## Starter guidance

- **Read in this order.** DCTCP first (shortest, most foundational), then DCQCN (the production baseline), then TIMELY, then Swift, then HPCC, then IRN, then EQDS. You will pattern-match faster if you build the mental model from the roots up.
- **Skim the eval sections after the first pass.** The front of each paper tells you the architecture; the back tells you what it moves in benchmarks. On a first read extract the design; on a second read extract the benchmark claim.
- **Keep the rubric table filling as you read.** Do not read all seven and then try to remember; write the table row during the paper.
- **The ten-row rubric is the hardest part.** Rows 7 (switch req) and 8 (NIC req) are the ones you will be asked about in a vendor review; fill those with care.
- **Challenge yourself on row 5 (response locus).** Some papers have multiple loci (EQDS has credit at the receiver and sender-side pacing). Note both; identify the primary.
- **Do not plagiarise the paper's abstract.** Your one-sentence problem statement must be in your own words, extracted from the introduction and your reading, not copy-pasted.

## Acceptance criteria

You pass if `cc-family.md` has **all** of:

- [ ] Seven-row comparison table at the top, all eight columns filled.
- [ ] Seven per-paper sections, each with the ten rubric rows filled.
- [ ] A 2D trade-off map figure (ASCII or embedded).
- [ ] Four cross-cutting observations, each 100–200 words.
- [ ] Three role-relevance paragraphs (DCQCN / spraying / UEC).
- [ ] Every citation points to the primary source (ACM DL, USENIX, author's page). No Wikipedia, no blog summaries.
- [ ] Each per-paper section < 500 words — comprehensive but concise.
- [ ] The document is referenceable: you could paste any one per-paper section into a slide deck and have it stand alone.

## Stretch goals

- **Read PowerTCP (NSDI 2022)** as an eighth paper in the family. How does it extend HPCC? Position it on the trade-off map.
- **Read Falcon (USENIX ATC 2024)** — Google's post-Aquila transport. Where does it fit? How does it relate to Swift and HPCC?
- **Build the "signal-to-response-latency" ordering.** For each of the seven papers, estimate the end-to-end feedback latency (packet mark → sender reaction). Order the list; DCQCN is roughly one RTT, HPCC is one RTT (but with much better info), EQDS is less (receiver-driven), DCTCP is one RTT. Tabulate.
- **Read the DCQCN *follow-up* paper (Guo et al., SIGCOMM 2016, "RDMA over Commodity Ethernet at Scale").** Microsoft's operational experience after the 2015 algorithm paper. What did they learn? What would they change? Add a one-pager on "what the DCQCN paper missed."

## Submission format

Commit to your paired solutions repo as `mod-107/exercise-01/`:

- `cc-family.md` — the deliverable.
- `notes/` (optional) — your per-paper reading notes if you want to show the trail.

Keep the deliverable itself under 6,000 words. If you exceed it, the extracts have drifted from "structured" toward "essay"; prune.
