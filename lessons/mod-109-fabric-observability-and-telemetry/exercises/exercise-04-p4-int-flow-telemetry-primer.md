# exercise-04: P4 / INT Flow-Telemetry Primer

**Estimated effort:** 2 hours

## Objective

Read the **INT v2.1 specification** and produce a **one-page design memo** for an INT-based straggler-attribution tool on a Spectrum-X (or Tofino) compute fabric, plus a sketch of the collector-side plan. End state: a document that a vendor-engagement meeting could consume to request a specific INT feature set, and a plan sized for a real deployment's cost / coverage trade-offs.

This exercise is **not** a running INT deployment. INT requires specialised silicon; the exercise is the design + feasibility study. It builds the knowledge you need to ask vendors the right questions and to size an INT deployment honestly.

## Prerequisites

- Chapter `05-flow-telemetry-sflow-ipfix-int-p4.md` — the INT / P4 primer.
- Chapter `06-cross-layer-correlation-nccl-to-port.md` — the correlation walk INT augments.
- *P4-16 Language Specification*, at least skimmed — [p4.org/p4-spec/docs/P4-16-v1.2.4-spec.html](https://p4.org/p4-spec/docs/P4-16-v1.2.4-spec.html).
- *INT v2.1 Specification* — [p4.org/p4-spec](https://p4.org/p4-spec/docs/INT_v2_1.pdf). Primary reading for this exercise.
- Optional: NVIDIA Spectrum-X "What Just Happened" documentation — [docs.nvidia.com/networking/display/cumulusnvue58](https://docs.nvidia.com/networking/display/cumulusnvue58/) and search `wjh`.

## Problem statement

Your fabric sees persistent tail-latency outliers on NCCL AllReduce that the per-port SLIs cannot explain. The correlation protocol from Chapter 6 identifies rank 173 slow consistently, but when it reaches Step 5 (per-port L3 counters), no single port stands out. The fabric is either silently congested on multi-hop paths or the per-port signal is not resolute enough.

Your platform team is considering adding INT-based telemetry to the compute spine on the next pod. Procurement wants a one-page design + cost / coverage estimate before approving the extra hardware budget and the collector engineering work.

## Requirements

Deliver `exercise-04/int-design-memo.md` (max 2 pages; 1.5 pages preferred) with the following sections. Keep it tight — this is a decision document, not a tutorial.

### Section 1 — Problem framing (3–4 sentences)

What per-collective evidence do you need that the existing per-port SLIs cannot give? Which SLI in the Chapter 2 catalogue is the straggler-attribution SLI supposed to augment or replace? The audience is a platform lead; speak their language.

### Section 2 — INT feature selection

Which INT v2.1 metadata fields will you ask the switch to emit per hop? At minimum choose from:

- Hop latency.
- Egress timestamp.
- Queue ID + queue depth at dequeue time.
- Egress port.
- Ingress timestamp (for INT-MD).
- Drop reason (for drop-only mirroring, i.e., WJH-style).

For each field selected, explain in one line *what question it answers* in the correlation protocol.

### Section 3 — Switch-side plan

- **Mode:** INT-MD, INT-XD, or vendor WJH-style mirror-on-event?
- **Sampling strategy:** Every packet? 1 per flowlet? 1-in-N random? Drop-only mirror?
- **Pipeline impact:** How many pipeline slots will INT consume on your target ASIC family? (Cite the vendor's reference; it is public for Tofino and documented in the Spectrum-X docs for WJH.)
- **Header overhead budget:** Per hop, per packet. Compute and show the arithmetic. On a 5-hop pod with 1 KB average NCCL message chunks, what fraction of bandwidth do you give up?

### Section 4 — Collector-side plan

- **Ingestion rate.** At your sampling rate and target pod bandwidth, Mpps or reports/sec arriving at the collector?
- **Target substrate.** What is receiving these — Kafka cluster + custom consumer, DPU-hosted sink, something else? Vendor off-the-shelf (e.g., NVIDIA Air / INT appliance) or build?
- **Retention.** How many days of INT reports are worth keeping? Compute storage from Mpps × bytes / report × days. Cite a target TB number.
- **Query path.** How will an on-call engineer actually query the data — ClickHouse, Elastic, custom? What is the latency from "I noticed a slow rank" to "I see its INT hops"?

### Section 5 — Alternative: WJH-only

NVIDIA Spectrum-X's "What Just Happened" is a *drop-focused* subset of INT — mirror on event with reason codes, not per-packet metadata. For many production workloads it is enough. Evaluate: would WJH alone close the straggler-attribution gap from Section 1? If yes, you may be done without full INT. Make the call explicitly: "WJH is sufficient" or "we need full INT on at least the compute spine." Defend it.

### Section 6 — Cost / coverage table

A compact table:

| Scope | Hardware cost | Engineering cost | Coverage of straggler cases |
|---|---|---|---|
| WJH only, existing Spectrum-X | ~0 | 1 engineer-week (collector + dashboard) | Drops, mirror events |
| INT-MD on compute spine only | $X | Y engineer-weeks | Spine-side tail attribution |
| INT-MD fabric-wide | $X × N | ~Z engineer-months | Full path attribution |

You do not need exact dollar figures — order-of-magnitude is fine, and you can mark any uncertain number with `<!-- needs-research: ... -->`. What matters is that the three options are distinguishable.

### Section 7 — Recommendation (3–4 sentences)

Which option do you recommend, and under what condition would you re-evaluate? ("Start with WJH, measure the still-unexplained outlier residual, upgrade to INT on the compute spine if the residual > N% of outliers remains.") Call out the one piece of evidence you need before signing off.

## Starter guidance

- **Read INT v2.1 section 3 first.** The metadata field catalogue is the only part of the spec you *must* know; the rest is encoding details.
- **Compare to WJH documentation.** Spectrum-X WJH is the fastest way to grasp the *drop-attribution subset* of INT in a production context.
- **Overhead math is concrete.** 8–16 B per hop × 5 hops = 40–80 B. On 1 KB payloads that is 4–8%; on 64 KB payloads it is 0.06–0.12%. Choose the operating point matched to NCCL message shape.
- **Collector ingestion rate.** A 1 Tb/s per-rail compute fabric at 1 KB avg payload is 125 Mpps per rail. INT-MD on every packet is unaffordable; sampled INT at 1-in-1024 is 120k reports / sec per rail — manageable with a single-node ClickHouse. Document the math.
- **Avoid fiction.** If you do not know the exact vendor-side pipeline-slot cost, mark `<!-- needs-research: ... -->` and continue. The memo's value is the structure + the honest cost framing, not fabricated precision.
- **Pattern-match to the Chapter 2 catalogue.** INT does not replace the SLI catalogue — it augments the straggler-attribution use case in Chapter 6 Step 2 (identify the straggler) and Step 5 (L3 transport diagnosis). Position the memo that way.

## Acceptance criteria

You pass if `exercise-04/int-design-memo.md` has **all** of:

- [ ] Sections 1–7 above, each with the required content.
- [ ] Explicit INT metadata field list in Section 2, each with the question it answers.
- [ ] Per-hop header-overhead calculation in Section 3 with numbers.
- [ ] Collector ingestion-rate calculation in Section 4 with numbers.
- [ ] A clear decision between WJH-only and full-INT in Section 5, defended.
- [ ] Cost / coverage table in Section 6 (order-of-magnitude is acceptable; `<!-- needs-research: -->` marks for exact figures you cannot verify).
- [ ] A specific recommendation in Section 7 with a re-evaluation trigger.
- [ ] Total length ≤ 2 pages at 11pt; prefer 1.5 pages.
- [ ] Primary citations: the INT v2.1 spec and (at least) the vendor WJH documentation. No secondary summaries without a primary source alongside.

## Stretch goals

- **Minimal P4 sketch.** Write 30–50 lines of P4-16 that, given a `standard_metadata` and an `int_hdr` definition, would add a hop-metadata entry on egress. Does not have to compile — the exercise is "could I read a P4 pipeline and follow INT."
- **DPU-side sink feasibility.** If the fleet runs BlueField-3, sketch an INT sink that offloads collector work onto the DPUs. What provider plugin would you write in DOCA? Do not implement; sketch.
- **INT + sFlow comparison.** Side-by-side: on the same straggler-attribution problem, what does each tool give you? Where does one fail that the other succeeds?
- **UEC reference check.** The Ultra Ethernet Consortium's spec references INT as a capability. Note the one or two places UEC v1.0 talks about telemetry and how it aligns with your memo's recommendation.

## Submission format

Commit to your paired solutions repo as `mod-109/exercise-04/`:

- `int-design-memo.md` — the deliverable.
- Optional: `p4-sketch.p4` if you did the P4 stretch.
- Optional: `references.md` if the memo's citations need more space than Section 7 allows.
