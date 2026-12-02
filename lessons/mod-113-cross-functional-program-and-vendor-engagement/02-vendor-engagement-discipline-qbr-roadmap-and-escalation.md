# Vendor Engagement Discipline: QBRs, Roadmap Review, and Escalation

Every vendor you work with wants three things from you. They want a QBR slot (so their sales team hits quarter). They want roadmap input (so their PM team ships the right next thing). And they want time with your Director (so their executive team retains the account). You want three things from them: visibility into their roadmap, fast resolution of counter deficiencies and RMAs, and a committed EOL date for anything your fleet depends on.

Vendor engagement goes badly when those two lists of three each get adjudicated ad-hoc. A vendor shows up for a QBR without an agenda, your team spends 90 minutes listening to a pitch deck, no roadmap commitment comes out, and nobody updates the open-escalation list. Six weeks later a transceiver goes end-of-life with 90 days notice, the next pod's BOM melts, and procurement is on your calendar asking questions you cannot answer because the committed-but-undated EOL sat in nobody's queue.

This chapter is the discipline that defends against that: the vendor-engagement loop as an artefact-producing cadence. The QBR template, the roadmap-review protocol, the counter-deficiency / RMA escalation path, and the open-item register the whole thing feeds.

Primary references:

- NVIDIA *Enterprise Support* program documentation. [docs.nvidia.com/networking/display/nvofedv24](https://docs.nvidia.com/networking/display/nvofedv24).
- Arista *A-Care* support program documentation. [arista.com/en/support/customer-support](https://www.arista.com/en/support/customer-support).
- Cisco *Service Portfolio* documentation. [cisco.com/c/en/us/services](https://www.cisco.com/c/en/us/services/).
- Juniper *J-Care* support program documentation. [juniper.net/support/services](https://www.juniper.net/us/en/support/services/).
- HPE *Pointnext* support services. [hpe.com/services/pointnext](https://www.hpe.com/us/en/services/pointnext.html).

## The engagement loop

A vendor relationship at operator scope is a loop, not a line. Four stages, run on a quarterly cadence:

```
┌────────────────────┐
│  (1) QBR            │
│  Agenda-driven,     │
│  outcome-oriented   │
└─────────┬──────────┘
          │  commitments, risks
          ▼
┌────────────────────┐
│  (2) Roadmap review │
│  12-month public +  │
│  NDA roadmap, EOL   │
│  calendar           │
└─────────┬──────────┘
          │  verified commitments
          ▼
┌────────────────────┐
│  (3) Escalation ops │
│  Counter def's,     │
│  RMAs, hand-back    │
│  tickets            │
└─────────┬──────────┘
          │  closed tickets, patterns
          ▼
┌────────────────────┐
│  (4) Open-item      │
│  register           │
│  Living list of     │
│  commitments and    │
│  outstanding issues │
└─────────┬──────────┘
          │  agenda inputs
          ▼
     (back to QBR)
```

Every stage produces an artefact. The register is the durable memory; the QBR is the periodic reconciliation.

## Stage 1 — The QBR

A QBR (quarterly business review) is 60–90 minutes with a vendor's account team plus their relevant technical lead (SE, PM, or TAM, depending on vendor). It has a written agenda, published to the vendor 5 business days in advance, and a written output, published to both sides within 3 business days after.

### The agenda template

```markdown
# QBR — <vendor> × <operator> — YYYY-QN

## Attendees
- Operator: <AI-NE lead>, <architect>, <procurement>, <SRE peer if active issue>
- Vendor: <account director>, <SE / TAM>, <PM for relevant line>

## 1. Review of commitments from last QBR (10 min)
For each commitment from the previous QBR:
- status: delivered / slipped / cancelled
- evidence: link to artefact / ticket / release note

## 2. Open escalation summary (10 min)
Open counter deficiencies, open RMAs, open hand-back tickets. Status per item, blocker, vendor action, operator action.

## 3. Roadmap window — next 12 months (20 min)
Vendor presents: new product lines, feature additions, EOL calendar, major software release schedule. Operator asks pointed questions. Every commitment is recorded in the register.

## 4. Operator-side signals (15 min)
Operator presents: field incident patterns relevant to this vendor, counter-deficiency patterns, qualification regressions, next-generation decisions in flight.

## 5. Explicit asks (10 min)
Operator → vendor: bounded, written asks. Vendor → operator: same.

## 6. Action items (5 min)
Named owner on both sides for every open item. Due date. Follow-up channel.
```

Three rules make the QBR work:

1. **No pitch decks in agenda slots 2–5.** If the vendor opens with a slide titled "Spectrum-X 2027 roadmap" that's one slide; a 20-minute pitch is not the QBR, it's a webinar, and it is not in slot 3. Protect the time ruthlessly.
2. **Every commitment is pinned to an artefact.** "We're planning to support OpenConfig in Q3" becomes "vendor commits to OpenConfig gNMI leaf-router support in NOS release X.Y.Z, targeted 2027-Q3." The pinning is what makes slippage visible.
3. **The output document is written, not slides.** Six months from now the question is "did they commit to X?" The written output answers the question; the slide deck does not.

### The QBR output document

```markdown
# QBR output — <vendor> × <operator> — YYYY-QN — YYYY-MM-DD

## Commitments carried forward from previous QBR
| Commitment | Target date | Status | Evidence |
|---|---|---|---|

## New commitments from this QBR
| Commitment | Target date | Named vendor owner | Named operator consumer |
|---|---|---|---|

## Open escalations — status update
| Ticket | Opened | Severity | Status | Next step | Owner |
|---|---|---|---|---|---|

## Risks registered
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|

## Action items
| Action | Owner | Due | Follow-up channel |
|---|---|---|---|
```

Both sides sign (literally, in the document footer). The document is then the first item of the *next* QBR's agenda.

## Stage 2 — Roadmap review

Vendor roadmaps live in three layers:

1. **Public roadmap.** Marketing-approved. Found in press releases, Hot Chips presentations, OCP Summit talks. Useful for aligning your team's public narrative with the vendor's.
2. **NDA roadmap.** Disclosed under a signed NDA. Named products, approximate quarters, planned features. Useful for your capacity plan and your architect's decisions.
3. **Private roadmap.** Vendor-internal. You do not see it. Occasionally a trusted PM will hint at it; never cite it.

Your program plans off layers 1 and 2, with a **confidence weighting** that discounts future quarters. An NDA roadmap item in the next quarter weighs ~0.95; four quarters out weighs ~0.5; eight quarters out weighs ~0.2. The weighting is not arbitrary — it reflects the historical slip rate of vendors in this industry. The architect expects you to represent future-quarter commitments with their confidence weight, not at face value.

Critical fields to capture per roadmap item:

| Field | Example |
|---|---|
| Product name | "Spectrum-5 ASIC" |
| Vendor | "NVIDIA Networking" |
| Category | "Compute leaf / spine silicon" |
| Target GA quarter | "2027-Q3" |
| Confidence weight | 0.6 |
| Operator dependency | "east-pod-09 build-vs-buy matrix" |
| Source | "NDA roadmap doc v2026.11, slide 14" |
| EOL implications | "Spectrum-4 moves to Sustaining in 2028-Q4" |

The EOL column is non-negotiable. Every roadmap item has an implicit EOL story for whatever it is replacing. Capture it when the item is captured, not when the EOL notice arrives.

### The EOL calendar

An EOL calendar is a separate register, derived from the roadmap reviews. For every component in your committed capacity plan (switches, HCAs, NICs, transceivers, cables, management appliances, software releases), the calendar carries: GA date, last-order date, end-of-service date, end-of-support date. Procurement's reorder decisions come from this calendar; your "when do we have to migrate?" decisions come from it; your Director's capex schedule bends around it.

Vendors generally publish this on their support portals (NVIDIA LTS calendars, Arista EOS release-cycle doc, Cisco EOL notices, Juniper Junos release train documentation, HPE OneView lifecycle). Scrape it quarterly; cross-check it against the roadmap items from the QBR.

## Stage 3 — Escalation operations

Three ticket classes dominate operator-vendor interactions:

1. **Counter deficiency.** A metric the operator needs (BER by lane, PFC pause duration per QP, ECN mark rate per flow label, retrain-event counter) is not exposed by the vendor's NOS / driver / management plane. The ticket is a feature request with operational urgency.
2. **RMA (return merchandise authorisation).** A unit is physically faulty. The ticket is a hardware return. Usually entered through the support portal with a case ID.
3. **Hand-back.** A unit passed vendor acceptance but failed operator burn-in (`mod-112` Chapter 6). The ticket is a "re-test and remediate" case.

Each has a different escalation path. The escalation runbook is per-vendor:

```yaml
vendor: nvidia-networking
support_entry:
  portal: https://nvid.nvidia.com/dashboard
  phone: <tier-1>
  tam_email: tam-<account>@nvidia.com
counter_deficiency_path:
  l1: tam
  l2: nos_pm
  l3: engineering_director
  sla:
    acknowledge: 2 business days
    design_response: 10 business days
    implementation_target: next feature release with >= 1 release lead time
rma_path:
  tier1_rma: support portal, 24h response
  severity_1: phone + portal case + TAM notified
  spare_pool_contact: <spares-contact>
handback_path:
  tier1_handback: support portal + burn-in-evidence attached
  tier2: TAM meeting within 5 business days
  tier3: QBR raised item
```

The runbook lives in the program repository, versioned, one per vendor. Your SRE peer references it from their on-call documentation. Your Platform peer references it from theirs.

### The severity ladder

A severity-1 is an active production pod outage on this vendor's hardware. A severity-2 is a degraded pod. A severity-3 is a non-production issue. A severity-4 is a counter-deficiency or feature request. The SLA table above is per-severity; align your own ticket severity on entry to the vendor's definition, not to your internal SRE severity — the two are not necessarily aligned, and alignment at ticket-entry time avoids "we thought you meant sev-1" exchanges later.

### The hand-back packet

When a pod component fails burn-in, the hand-back packet (`mod-112` Chapter 6) is the vendor-facing artefact. Three properties matter:

- **Specific.** "Host dgx-317 fails `perftest ib_write_bw` at message-size 64K / QP-count 4, measured 42 Gbps, specified 90 Gbps, counter deltas symbol_error_counter=12,314 over 60 seconds, local_link_integrity_errors=17."
- **Cited.** The expected threshold cites the vendor spec; the measured value cites the raw results file; the counter deltas cite the observation window.
- **Actionable.** Explicit ask: "replace HCA; re-run Tier-2 sweep as qualification; close ticket on 10 consecutive clean 300-second runs."

The hand-back packet is written in a voice vendor-support engineers read under time pressure. Sentences, not paragraphs. Numbers, not adjectives. The full template lives in `mod-112` Exercise 1.

## Stage 4 — The open-item register

The living document that stitches the loop together:

```yaml
register:
  updated: 2026-12-02
  
  commitments:
    - id: commit-2026-Q3-nvidia-01
      vendor: nvidia-networking
      commitment: "Spectrum-4 NOS 5.2 release with OpenConfig gNMI full leaf-router model"
      source: "QBR output 2026-Q3 doc, section 'new commitments'"
      target_date: 2027-Q1
      status: on_track  # on_track | slipping | delivered | cancelled
      operator_consumer: east-pod-08 automation
      last_verified: 2026-11-20
    - ...

  escalations:
    - id: esc-2026-11-17-01
      vendor: arista
      type: counter_deficiency
      summary: "Per-queue PFC pause duration not exposed in gNMI; needed for mod-104 microburst triage."
      opened: 2026-11-17
      severity: 4
      status: vendor_acknowledged
      next_review: 2026-12-10
      operator_owner: alex.ic-ne@example.com
    - ...

  roadmap_dependencies:
    - id: rd-2027-pod-09
      operator_project: east-pod-09
      depends_on_commits: [commit-2026-Q3-nvidia-01, commit-2026-Q3-arista-02]
      risk: "If either slips, east-pod-09 technology choice re-opens."
    - ...
```

The register is the first artefact a new engineer in your role reads. It is also the artefact you open at the start of every QBR to drive the "review of commitments" section. A program whose register is empty or stale is a program that is being surprised by its vendors.

## The multi-vendor equilibrium

Operating an AI fabric with a single vendor is easier; operating it with two or three vendors is more resilient. The program's job includes maintaining enough multi-vendor fluency that you can:

- **Compare roadmaps head-to-head** without bias, which Chapter 3 teaches.
- **Reproduce an incident signature** across vendors' NOSes when the counter exists in both — this is how you confirm it is a design issue, not a vendor bug, and vice versa.
- **Threaten (credibly) to migrate.** The pricing and roadmap-prioritisation leverage you have is proportional to the credibility of your migration threat. A team that cannot operate anything other than NOS-X does not have leverage with the NOS-X vendor.

The equilibrium does not require dual-sourcing every component. It requires that for each major component class, you have a known second source and a known migration-cost estimate.

## Common anti-patterns

- **"The TAM is enough."** TAMs are valuable but they are account-side, not engineering-side. A counter-deficiency escalation goes to the NOS PM; the TAM routes it. Skipping the TAM burns goodwill; relying only on the TAM stalls escalations. Use both lanes.
- **"The vendor roadmap doc is confidential; we can't commit to it in our plan."** Then you have a plan that does not reflect the roadmap you are planning against. The right pattern: carry the roadmap item in your internal planning with its confidence weight; in external / cross-team docs, abstract to "next-generation leaf silicon" without naming the product.
- **"QBRs are too short to get into the technical weeds."** Correct — and that's why slot 3 (roadmap) is not a technical deep-dive. The technical deep-dive is a separate scheduled hour, with the PM + a lead engineer. The QBR is the reconciliation, not the design session.
- **"Every escalation is a sev-1 if we yell loud enough."** The opposite is true. A program that calls sev-1 on everything gets rate-limited; a program that reserves sev-1 for actual production outages gets its sev-1s picked up in minutes.
- **"We don't need an open-item register; we have Jira."** Jira is a ticket system; the register is a cross-cutting commitments + roadmap-dependencies document. They complement each other; neither substitutes for the other.

## What this chapter does not cover

- **Contract and SOW negotiation.** Those are Procurement and Legal. You contribute technical requirements; you do not sign the contract.
- **Executive-level vendor relationships.** Your Director and VP own those. You brief them for executive-level vendor interactions; you do not run them.
- **Standards engagement via vendor engineers.** A separate loop, covered in Chapter 8. The QBR is the account-team channel; the standards-WG channel is mailing-list and in-person.

## Summary

- Vendor engagement is a four-stage quarterly loop: QBR, roadmap review, escalation operations, open-item register. All four produce artefacts.
- The QBR is agenda-driven, written-output, pitch-deck-free in the technical slots. Every commitment is pinned to a product / release / date.
- Vendor roadmaps live in three layers (public, NDA, private). Plan off layers 1 and 2 with a decaying confidence weight; carry an EOL calendar derived from layer 2.
- Escalation operations run on a per-vendor runbook with a severity-aligned SLA. Hand-back packets are specific, cited, actionable, and written in a vendor-support voice.
- The open-item register is the durable memory that connects QBR to QBR; a stale register is the single most reliable signal of a program being surprised by its vendors.
- Multi-vendor fluency is the leverage that keeps roadmap commitments honest. The program's job includes maintaining it.

Chapter 3 is the vendor landscape: who the players are, what they ship, how they fail.
