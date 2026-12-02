# exercise-02: Vendor Roadmap and Failure Mode Drill

**Estimated effort:** 2 hours

## Objective

For two assigned vendors, produce a roadmap-review packet that would stand up at a QBR: public and NDA-weighted roadmap (approximate dates, confidence weights), differentiators relevant to your operator profile, known failure modes with field-citable references, and a per-vendor escalation runbook. The goal is to build the vendor-literacy muscle the rest of the module depends on — Exercises 3 and 4 both consume this exercise's output.

## Prerequisites

- Chapter [`02-vendor-engagement-discipline-qbr-roadmap-and-escalation.md`](../02-vendor-engagement-discipline-qbr-roadmap-and-escalation.md) — the QBR / roadmap / escalation discipline this packet instantiates.
- Chapter [`03-vendor-landscape-merchant-silicon-platforms-and-optics.md`](../03-vendor-landscape-merchant-silicon-platforms-and-optics.md) — the vendor landscape the packet grounds in.
- Access to each chosen vendor's public documentation, product pages, and (ideally) past presentations at OCP Summit / GTC / Cisco Live / Juniper NXTWORK / HPE Discover.

## Problem statement

### Vendor selection

Choose **two** of the following vendor relationships to profile. Pick one platform vendor and one with a different role (silicon, DPU, optics) to exercise the full landscape:

- **Platform:** NVIDIA Networking, Arista, Cisco, Juniper, HPE Cray (Slingshot).
- **Silicon:** Broadcom, Marvell.
- **DPU:** NVIDIA BlueField, AMD Pensando.
- **Optics:** Coherent, Lumentum, Cisco Acacia (as a specific line within Cisco), Marvell Inphi.
- **Open NOS:** a specific SONiC distribution (Microsoft Azure SONiC, NVIDIA SONiC, Aviz, Hedgehog, Dell).

Your two choices should together cover different layers and different roadmap horizons, so Exercises 3 and 4 have real material to work with.

### Deliverables

Commit to `mod-113/exercise-02/` in your paired solutions repo. Per vendor (two sub-directories, `vendor-a/` and `vendor-b/`):

- `profile.md` — the roadmap + differentiators + failure-mode profile.
- `roadmap-items.yaml` — structured roadmap entries with dates, confidence weights, operator dependencies, sources.
- `failure-modes.md` — known failure modes with public-citation references and operator-triage notes.
- `escalation-runbook.yaml` — the per-vendor escalation runbook per Chapter 2.
- Plus a top-level `README.md` tying both profiles together with a one-paragraph comparative observation.

## Requirements

### 1. Per-vendor `profile.md`

Sections (all mandatory):

- **Company and product-family overview.** 2–4 paragraphs: who the vendor is, what product family you're profiling, where they sit in the vendor-landscape map (Chapter 3).
- **Strategic positioning.** How this vendor positions against the alternatives. What do they claim as differentiators?
- **Public roadmap (12-month horizon).** Named products, approximate quarters, source citations. Public material only.
- **NDA-weighted roadmap signals (if any).** If you have NDA access via your organisation, note that NDA material is referenced generically; if not, explicitly state "NDA access not assumed; public-only roadmap in `roadmap-items.yaml`."
- **Operator-relevant differentiators.** For *your* operator profile (reuse Exercise 1's program as the profile), which of the vendor's differentiators are load-bearing and which are marketing?
- **Known limitations.** Where does the vendor's offering have gaps or weak coverage, relative to your operator profile?

Length: 3–5 pages per vendor.

### 2. Per-vendor `roadmap-items.yaml`

At least five roadmap entries per vendor. Schema per Chapter 2:

```yaml
- id: <vendor>-<year>-<slug>
  product_name: <...>
  category: <silicon | platform | nos | optics | dpu | ...>
  target_ga_quarter: <YYYY-QN>
  confidence_weight: <0.0 - 1.0>
  operator_dependency: <which of your pods depends on this>
  source:
    - <URL or document reference with date>
  eol_implications: <what does this replace, when does it reach sustaining / EOL>
```

Confidence weighting follows Chapter 2: next quarter ≈ 0.95; 4 quarters out ≈ 0.5; 8 quarters out ≈ 0.2. Adjust per the vendor's historical delivery record if you have evidence.

### 3. Per-vendor `failure-modes.md`

At least four documented failure modes per vendor. Each entry:

- **Signature.** What the field operator observes (counter deltas, log signature, incident symptom).
- **Scope.** Which products / software versions are affected (where known).
- **Mechanism.** The known or hypothesised cause (cite public sources, or mark `<!-- needs-research: ... -->` if unverified).
- **Operator triage.** How your team would diagnose it today — the counter chain, the log query, the escalation decision.
- **Vendor-side ticket pattern.** What class of ticket (counter deficiency / RMA / hand-back / feature request) this escalates as.

Failure modes must be grounded in **public references** (vendor release notes, security advisories, operator blog posts, conference presentations, Github issues on open-source software). Do NOT fabricate incident examples. Where you'd like to describe a specific failure but cannot find a public reference, mark `<!-- needs-research: ... -->` and move on.

### 4. Per-vendor `escalation-runbook.yaml`

Per Chapter 2's runbook shape. Must include:

- Support-portal URL, phone number (where public), TAM-email template.
- Counter-deficiency path: L1 / L2 / L3 contacts, SLA expectations.
- RMA path: tier-1 process, severity-1 process, spare-pool contact placeholder.
- Hand-back path: tier-1 process, tier-2 (TAM-escalated), tier-3 (QBR-raised).
- Severity ladder aligned to the vendor's definitions, not just yours.
- Named operator owners (per Exercise 1's RACI).

### 5. Top-level `README.md`

- One-paragraph comparative observation: how do these two vendors compare on your operator profile? Which gaps does each cover that the other does not? Which gaps overlap (and therefore you have no coverage)?
- Links to each vendor sub-directory.
- One "open question for QBR" per vendor — a concrete question you would ask in the next QBR based on the gaps surfaced in this exercise.

## Starter guidance

- **Read before you write.** Each vendor's public documentation surface is large; skim the AI-specific product pages, then the release notes for the past 12 months, then any OCP Summit / GTC / Cisco Live / NXTWORK presentations. Then write.
- **"AI-specific" is not every product page.** Focus on the product family relevant to AI-fabric operators; don't inventory every SKU in the vendor's portfolio.
- **Failure modes are grounded, not speculative.** If you have never deployed the vendor's product, you have not personally seen their failure modes. Rely on public references, vendor release notes, community mailing lists, security advisories. Mark speculative claims.
- **The confidence weight is a judgment call; defend it.** For each roadmap entry, briefly note in a comment why you chose the weight you did. Historical delivery pattern (did they ship their Q1 commitments in Q1?) is the main input.
- **The escalation runbook is actionable.** An on-call engineer at 3 am should be able to use your runbook. Verify the support URL loads; verify the ticket-portal path is accurate to the public documentation.
- **The comparative observation is not a build-vs-buy answer.** That's Exercise 3. Here, the observation is "these two vendors overlap / don't overlap on X, Y, Z"; it is a packing input, not a decision.
- **Keep it factual.** No invented metrics, benchmarks, or incident counts. If you want to describe a benchmark, cite it; if you can't cite it, don't describe it.

## Acceptance criteria

You pass if `mod-113/exercise-02/` contains:

- [ ] `vendor-a/profile.md`: all six mandatory sections, 3–5 pages, with source citations.
- [ ] `vendor-a/roadmap-items.yaml`: at least five entries, all with source + confidence weight + operator dependency.
- [ ] `vendor-a/failure-modes.md`: at least four entries, all grounded in public references or marked `<!-- needs-research: ... -->`.
- [ ] `vendor-a/escalation-runbook.yaml`: all paths per Chapter 2; URLs verified live.
- [ ] `vendor-b/...`: same deliverables.
- [ ] `README.md`: comparative observation + one open-QBR question per vendor.
- [ ] No fabricated incidents, benchmarks, or metrics.

## Stretch goals

- **A third vendor.** Add a `vendor-c/` to cover the third layer of the landscape you skipped.
- **Historical delivery trend.** For each of the five roadmap entries per vendor, look up the vendor's delivery record on their prior comparable commitments (release notes, conference announcements). Note the trend; adjust confidence weights accordingly, with rationale.
- **QBR agenda draft.** Draft the QBR agenda for a hypothetical "QBR 2027-Q1" for Vendor A, grounded in the gaps your profile surfaced.
- **Interop matrix.** For both vendors, note which features inter-op cleanly with each other at the layer of relevance (e.g., optics vendors × platform vendors; or DPU vendors × switch vendors). Grounded in public interop testing where available.

## Submission format

Commit to your paired solutions repo as `mod-113/exercise-02/`:

- `vendor-a/profile.md`
- `vendor-a/roadmap-items.yaml`
- `vendor-a/failure-modes.md`
- `vendor-a/escalation-runbook.yaml`
- `vendor-b/profile.md`
- `vendor-b/roadmap-items.yaml`
- `vendor-b/failure-modes.md`
- `vendor-b/escalation-runbook.yaml`
- `README.md`
- Optional: `vendor-c/...`, `vendor-a/qbr-2027-q1-agenda.md`, `interop-matrix.md` for the stretches.
