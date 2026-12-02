# Build-vs-Buy: Scoring IB vs. Lossless Ethernet vs. UEC vs. Proprietary Fabrics

Your architect is asking which fabric to standardise on for the next generation. The four real candidates are **InfiniBand** (NVIDIA Quantum class), **lossless Ethernet with vendor AI tuning** (Spectrum-X, Arista AI Spine, Cisco AI designs, Juniper AI designs), **UEC-aligned lossless Ethernet** (Ultra Ethernet Consortium specifications, implementations landing in silicon and NOS from 2025 onward), and **proprietary fabrics** (HPE Cray Slingshot, AWS SRD on EFA, Google TPU ICI — the last two being cloud-specific). The architect expects a defensible recommendation; your Director expects it to survive a vendor-aware budget review.

Build-vs-buy here does not mean "build your own silicon vs buy from a vendor." It means **"standardise on which fabric family, and which operator stance toward it."** The stances are:

- **Buy the vertical stack** — adopt the vendor's reference architecture top to bottom (DGX SuperPOD, Spectrum-X Cloud with BlueField, Arista CloudVision + EOS Smart AI Suite, etc.).
- **Buy the silicon + platform, build the automation** — take the chassis and NOS, but own NVUE / NetBox / Ansible / GitOps (Chapter 6) on top.
- **Buy the silicon, build everything above it** — SONiC on white-box, operator-owned NOS + automation.
- **Buy the proprietary turn-key** — Slingshot, AWS SRD on EFA, or a cloud provider's bundled stack.

The matrix below scores along five axes: cost, performance, operator-fit, roadmap, and vendor-risk. The output is a numeric score **and** a written defence. The written defence is what the architect accepts or revises; the numbers alone are never enough.

Primary references:

- Ultra Ethernet Consortium — *Ultra Ethernet Specification* overview and member documentation. [ultraethernet.org/the-spec](https://ultraethernet.org/the-spec/).
- NVIDIA DGX SuperPOD Reference Architecture, Spectrum-X Platform documentation.
- AWS EFA and Scalable Reliable Datagram (SRD) papers. Shalev et al., *A Cloud-Optimized Transport Protocol for Elastic and Scalable HPC* (SRD / EFA). [aws.amazon.com/hpc/efa](https://aws.amazon.com/hpc/efa/).
- Google's technical publications on TPU interconnect (ICI); material presented at ISCA, Hot Chips.
- HPE Slingshot architecture whitepapers. [hpe.com/us/en/compute/hpc/slingshot](https://www.hpe.com/us/en/compute/hpc/slingshot-interconnect.html).
- IBTA — InfiniBand Architecture Specification. [infinibandta.org](https://www.infinibandta.org/).

## The five scoring axes

The matrix is a 5 × N table — five axes down, N options across. Each cell has a score (1–5, lower is better in cost / risk, higher is better in performance / fit / roadmap) **and** a one-line justification. The scores sum to a weighted total; the weights reflect your operator profile.

### Axis 1 — Cost

Cost has three components:

- **Capex per port.** Chassis, line cards, HCAs / NICs, optics, cables.
- **Software and support capex / opex.** NOS licences, management-plane licences, support contracts, DPU licences where applicable.
- **Operator cost (opex).** Engineer-weeks to stand up, maintain, upgrade. A vertical-stack buy has lower operator cost; a build-your-own-NOS stance has higher operator cost but lower unit cost.

Score cost per the total cost of ownership (TCO) over a 5-year horizon, normalised to per-GPU-port. This is the horizon your Finance partner will expect.

### Axis 2 — Performance

Performance for AI workloads is not a single number. The relevant sub-dimensions are:

- **Line-rate bandwidth.** Per-link peak (400G, 800G).
- **Collective bus bandwidth at target node count.** NCCL AllReduce busbw at (say) 128 nodes and 1 GB message. Relative to link rate, after routing / congestion / hashing losses.
- **Tail latency.** p99 / p99.9 of small-message RDMA write on a loaded fabric.
- **Scale ceiling.** Credible operator deployments at the scale you're targeting. 4,096-GPU InfiniBand pods are a well-worn pattern; 16,384-GPU single-fabric Ethernet is newer.
- **Loss / microburst handling.** PFC / ECN mechanics (`mod-104`, `mod-107`) vs IB credit-based flow control (`mod-103`).

The performance score is grounded in `mod-112` burn-in and acceptance evidence where you have it. Where you don't, cite vendor-published numbers *and discount them for operator-realised performance*. Vendor numbers tend to be best-case; operator-realised numbers are typically 80–95% of best-case depending on configuration.

### Axis 3 — Operator-fit

Operator-fit is "how well does this fit the team you have and the practices you run." Sub-dimensions:

- **Automation surface.** NVUE, SONiC + SAI, Ansible network collection coverage, OpenConfig / gNMI surface. Chapter 6 details.
- **Observability coverage.** Counter breadth, counter latency, exporter quality (`mod-109`). The build-vs-buy matrix is heavily influenced by whether the counter you need already exists on the platform's NOS.
- **SRE operability.** Change-advisory tooling, rollback primitives, incident-triage telemetry (Chapter 7).
- **Team experience.** Your team's background — IB-heavy, Ethernet-heavy, SONiC-savvy, Apstra-savvy.
- **Multi-tenant isolation primitives.** `mod-110` is the detailed view; here, the question is whether the fabric supports the isolation story your platform needs.

### Axis 4 — Roadmap

Roadmap quality is about **confidence in what this fabric will be able to do in 24–36 months.** Sub-dimensions:

- **Public roadmap commitments.** Vendor commitments with dates, cited from QBR output.
- **UEC alignment.** Is the platform aligned with UEC specifications? The UEC path is the industry hedge on lossless Ethernet standardisation.
- **Silicon generation pacing.** Is the vendor shipping new silicon on a credible cycle (12–18 months per generation)?
- **Open-source + standards velocity.** For SONiC paths: is the distribution keeping up with SAI, with OpenConfig, with the UEC transport-layer additions?

### Axis 5 — Vendor-risk

Vendor-risk is **what can go wrong that is not technical.** Sub-dimensions:

- **Single-sourcing exposure.** How many realistic alternatives exist for this fabric, this NOS, this HCA / NIC?
- **Migration cost.** If you have to leave this fabric, what does that cost? The migration cost is the price of lock-in.
- **Vendor organisational health.** Is the vendor's AI-networking business line funded, staffed, and strategically important to the vendor?
- **Legal / sanctions / supply-chain risk.** Export-control constraints on specific silicon generations, long-lead optics, specific geographies.
- **Historical delivery.** How often does the vendor ship their stated roadmap on time? This information is in your QBR register (Chapter 2).

## The four candidate fabrics

### Candidate A — InfiniBand (NVIDIA Quantum class)

- **Cost.** Mid-to-high per-port cost. HCAs are NVIDIA-only (Mellanox heritage). Switch fabric is single-vendor (NVIDIA). Optics are multi-vendor. Software is bundled (SM, OFED, UFM).
- **Performance.** Strong, mature, well-characterised at scale. SHARP in-network reductions are a real differentiator for a subset of collective patterns. Scale ceiling is well-demonstrated (10,000+ GPU IB clusters in field production).
- **Operator-fit.** IB has its own operations surface (`mod-103`): SM configuration, SMA, `ibnetdiscover`, UFM. Teams with IB experience find this natural; teams without it face a learning curve. OpenConfig / gNMI coverage is weaker than on Ethernet platforms; automation is UFM + proprietary APIs + NVUE.
- **Roadmap.** NVIDIA's IB roadmap is credible — Quantum-2 to Quantum-X800 to successors. Tightly coupled to NVIDIA's GPU and NIC roadmap.
- **Vendor-risk.** High single-vendor dependency. IB is effectively mono-vendor at the chassis level; HCAs are mono-vendor. Mitigation: Ethernet dual-sourcing as the hedge, but the migration cost is substantial.

### Candidate B — Lossless Ethernet with vendor AI tuning

Spectrum-X, Arista 7800R4 AI Spine, Cisco AI designs on Silicon One, Juniper QFX / PTX with Apstra. Not one candidate but a family; the matrix usually scores each sub-option separately. For brevity, the common properties:

- **Cost.** Multi-vendor silicon options (Tomahawk, Spectrum, Silicon One, Marvell) push unit cost down. NOS / platform costs vary by vendor. Opex depends on how much automation you adopt from the vendor vs build yourself.
- **Performance.** Line-rate matches IB; tail-latency and congestion mechanics are more design-dependent. Arista / NVIDIA / Cisco / Juniper each have distinct congestion-control + adaptive-routing stories. Operator-realised performance varies more than IB because configuration depth is higher.
- **Operator-fit.** Ethernet operations are a larger industry; hiring is easier. gNMI / OpenConfig / Ansible coverage is mature. Multi-tenant isolation via VXLAN-EVPN is well-trodden.
- **Roadmap.** All four vendors have strong Ethernet AI roadmaps. UEC alignment is a leading indicator; see Chapter 8.
- **Vendor-risk.** Multiple viable vendors is the industry hedge. Migration between Ethernet-platform vendors is non-trivial but bounded.

### Candidate C — UEC-aligned lossless Ethernet

The Ultra Ethernet Consortium specification defines a new transport layer (Ultra Ethernet Transport), congestion control, and semantics that target AI workloads. UEC-aligned products started landing in 2025 (silicon) and are shipping in 2026 (platforms); the full spec is 1.0 as of mid-2025, with 1.x successors on the roadmap.

- **Cost.** Expected to track vendor-AI-tuned Ethernet pricing. Multi-vendor silicon support reduces lock-in.
- **Performance.** Design-level targets are competitive with IB on AI-specific metrics (collective efficiency, tail latency, loss recovery). Operator-realised performance at scale is still being characterised; the operator community is building the data.
- **Operator-fit.** UEC is still maturing. Automation surface depends on vendor implementation; as of 2026, each UEC-shipping vendor is also shipping their proprietary features alongside.
- **Roadmap.** The strongest industry roadmap bet for lossless Ethernet standardisation. UEC working groups publish quarterly; the operator-friendly question is "when does the UEC 1.0 transport become the primary operator model in my chosen vendor's NOS, vs sitting as a feature-flag." Your QBR register should track this per vendor.
- **Vendor-risk.** Mid-horizon risk is low (multi-vendor spec). Short-horizon risk is implementation-maturity risk. Operator early-adopters are shaping the spec; later adopters wait for stability.

### Candidate D — Proprietary fabrics (Slingshot, SRD on EFA, TPU ICI)

- **HPE Cray Slingshot.** Ethernet-compatible with Cray-origin adaptive routing + congestion control. Tight integration with HPE Cray EX compute. Fits exascale HPC deployments and AI deployments that resemble HPC profiles.
- **AWS SRD on EFA.** Cloud-exclusive. SRD is the custom transport protocol EFA runs; operators do not deploy it in on-prem settings. Relevant to the matrix only if the build-vs-buy decision includes "move this workload to AWS."
- **Google TPU ICI.** Cloud + Google-only. Relevant only if the decision includes "use Google Cloud TPUs."
- **Cost.** TCO comparison with on-prem fabrics is distorted by the full-cloud cost basis. The right comparison is per-token-training-cost at scale, not per-port.
- **Performance.** Each proprietary fabric is optimised for a specific scale and workload mix (HPC, Transformer training). Published benchmarks are strong but not always comparable.
- **Operator-fit.** Cloud options remove most operator-side work; the on-prem cost is replaced by cloud-service opex. For on-prem HPE, operator-fit is dependent on committing to HPE Cray compute as well.
- **Roadmap.** Each of these is controlled by a single vendor and does not inter-operate with the merchant ecosystem.
- **Vendor-risk.** Maximum lock-in. The operator has little leverage; the migration cost is the cost of re-platforming.

## The matrix

An example scoring (fictitious workload: 4,096-GPU training cluster for Transformer training, operator team with Ethernet background and growing SONiC experience, 36-month roadmap horizon, multi-vendor procurement preference).

```
                       Cost  Perf  Op-fit  Roadmap  Vendor-risk   Weighted
Weights (example)       0.20  0.30   0.20    0.15     0.15          1.00
----------------------------------------------------------------------
Candidate A — IB (NVIDIA Quantum)
  Cost score              3    —     —      —        —              0.60
  Perf score              —    5     —      —        —              1.50
  Op-fit                  —    —     3      —        —              0.60
  Roadmap                 —    —     —      4        —              0.60
  Vendor-risk             —    —     —      —        2 (high risk)  0.30
  Total (higher = better where perf/op-fit/roadmap matter;
         higher = worse where cost/risk matter)                     ~3.6*

Candidate B1 — Spectrum-X (vendor-vertical Ethernet)
  Cost score              3    —     —      —        —              0.60
  Perf score              —    4     —      —        —              1.20
  Op-fit                  —    —     4      —        —              0.80
  Roadmap                 —    —     —      4        —              0.60
  Vendor-risk             —    —     —      —        3              0.45
  Total                                                             ~3.65*

Candidate B2 — Arista AI Spine (vendor-vertical Ethernet)
  Cost score              3    —     —      —        —              0.60
  Perf score              —    4     —      —        —              1.20
  Op-fit                  —    —     4      —        —              0.80
  Roadmap                 —    —     —      4        —              0.60
  Vendor-risk             —    —     —      —        3              0.45
  Total                                                             ~3.65*

Candidate C — SONiC on Tomahawk (open NOS)
  Cost score              4    —     —      —        —              0.80
  Perf score              —    3     —      —        —              0.90
  Op-fit                  —    —     3      —        —              0.60
  Roadmap                 —    —     —      4        —              0.60
  Vendor-risk             —    —     —      —        4 (lower risk) 0.60
  Total                                                             ~3.5*

Candidate D — UEC-ready Ethernet (mid-horizon, early-adopter)
  Cost score              3    —     —      —        —              0.60
  Perf score              —    4     —      —        —              1.20
  Op-fit                  —    —     3      —        —              0.60
  Roadmap                 —    —     —      5        —              0.75
  Vendor-risk             —    —     —      —        4              0.60
  Total                                                             ~3.75*

  * Scores are illustrative; the point of the matrix is the structure
    and the written defence, not the arithmetic.
```

Interpreting the scores:

- The differences between candidates in a well-authored matrix are usually small; your Director should expect that. If a candidate dominates on paper by a large margin, re-check your weights.
- The weights should be defended before the scores are computed. If Finance pushes you to weight cost at 0.4, the matrix recomputes; the recomputation is transparent.
- A weighted total is not the recommendation. The recommendation is **"Candidate X, because Y and Z dominate for our profile, with these specific mitigations for its known weaknesses."** The matrix is the evidence, not the answer.

## Writing the defence

The written defence has four parts:

1. **Operator profile summary.** "4,096 GPUs, Transformer training mix, Ethernet-experienced team with 18 months of SONiC experience, 36-month horizon, multi-vendor preference."
2. **Shortlisted candidates with per-axis scores and justifications.** Not every option. Usually 2–4 shortlist candidates after a first-pass screening.
3. **Weighted total + sensitivity.** Show how the ranking changes if a weight moves. Finance wants to see this.
4. **Recommendation + mitigations.** "Recommend Candidate B2 (Arista AI Spine). Known weaknesses: vendor-lock in the CloudVision tier; mitigation plan is to maintain Ansible network-collection parity with a SONiC-fallback design so migration is bounded. Known strengths that drove the choice: operator-fit scores highest on the shortlist, and the EOS feature-coverage matches the SRE change-review requirements from Chapter 7."

The defence is 2–4 pages, not 20. The architect reads it. The SRE peer reads the operator-fit axis. Procurement reads the cost axis. Your Director reads the recommendation and the roadmap axis.

## Sensitivity analysis

The matrix is a snapshot. Re-run it when any of:

- **A weight changes materially.** New SLO targets from SRE, new budget guardrails from Finance, new team composition.
- **A candidate changes materially.** A vendor ships (or slips) a major roadmap item, UEC 1.x lands, a silicon generation ships.
- **A new candidate appears.** A credible challenger in the merchant-silicon / UEC-aligned space.

Each re-run is a new document, versioned, with a short diff of what changed from the previous version. The matrix is a living artefact in your program repo.

## Common mistakes

- **Scoring only on the vendor's best-case numbers.** Operator-realised numbers are what your users will see. Discount vendor numbers accordingly, and cite what you based the discount on.
- **Ignoring the operator-fit axis.** "The best-performance fabric" is not best if your team cannot operate it reliably. Operator-fit is often the deciding axis once cost and performance are comparable.
- **Weighting vendor-risk at zero.** Teams do this because risk is uncomfortable to score. The matrix includes vendor-risk precisely because the uncomfortable conversation is worth having before the EOL / price-hike / supply constraint hits.
- **Treating the proprietary fabrics as comparable to merchant.** If your decision includes "move to cloud" or "adopt HPE Cray EX," that is a strategic decision that affects compute, storage, and platform in addition to fabric. The matrix is a useful input; it is not the whole decision.
- **No written defence.** A scored matrix without a written defence is a scored matrix; it is not a recommendation. The architect will not accept scored-matrix-only output.

## Summary

- Four real candidate families for AI fabrics at operator scale in 2026: InfiniBand, vendor-AI-tuned lossless Ethernet, UEC-aligned lossless Ethernet, and proprietary fabrics (Slingshot, SRD on EFA, TPU ICI).
- Five scoring axes: cost (TCO per port, 5-year), performance (several sub-dimensions, grounded in `mod-112` evidence where available), operator-fit (automation, observability, SRE operability, team experience, isolation), roadmap (vendor commitments, UEC alignment, silicon pacing), vendor-risk (single-sourcing, migration cost, vendor health, supply constraints, historical delivery).
- Score 1–5 per axis with a one-line justification per cell; weights are defended before scores; weighted total is a summary, not a recommendation.
- The written defence is the deliverable the architect accepts. The matrix is evidence; the defence is the decision.
- Re-run the matrix on weight / candidate / landscape change; version-track each run.

Chapter 5 is the next step: given the fabric family you chose, how to translate a vendor reference architecture into a concrete design.
