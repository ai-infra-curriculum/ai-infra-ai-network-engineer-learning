# exercise-01: MACsec Rollout on an Inter-DC Link

**Estimated effort:** 2 hours

## Objective

Produce the **MACsec rollout plan** — change-window script, MTU audit, failure-mode runbook, and telemetry hooks — for a single inter-DC link carrying AI-fabric traffic between two sites. End state: a reviewed, executable rollout document that a change-advisory-board can approve without further clarification.

Not an implementation exercise. The deliverable is the *plan* — the cipher-suite + key-management decision with rationale, the before-and-after verification steps, the explicit abort criteria. If you have a lab capable of running the plan, run it; the plan itself is the graded artefact.

## Prerequisites

- Chapter `01-macsec-on-inter-dc-and-cross-region-fabric.md` — the MACsec architecture, cipher-suite table, key-management modes, failure-mode catalogue.
- Working knowledge of your switch vendor's MACsec configuration syntax (Cumulus, SONiC, NX-OS, EOS, Junos — pick one).
- Familiarity with the `mod-109` SLI catalogue structure (Chapter 2 of `mod-109`).

## Problem statement

You are the AI network engineer responsible for the east-west WAN link between **Site-A** (training pod, 2k GPUs) and **Site-B** (checkpoint storage, 400 PB object store with a parallel-FS front-end). The link details:

- **Physical.** 400 Gb/s coherent, single dark fibre pair leased from a regional carrier.
- **Logical.** Point-to-point Ethernet, L2 pseudowire presented to each site's border leaf.
- **Border silicon.** Site-A: NVIDIA Spectrum-4 border-leaf, 400 Gb/s port. Site-B: same chassis class.
- **Traffic profile.** Checkpoint replication (~10 TB per training job, bursty); dataset fetch (continuous, ~40 Gb/s average, bursts to 300 Gb/s); keep-alive control-plane (<100 Mb/s).
- **Carrier commitments.** 9216 B MTU on the pseudowire; Ethertype 0x88E5 "may be passed transparently — confirm with assigned engineer." <!-- The ambiguity is deliberate: your plan must close it before the change. -->
- **Current state.** Link is up and carrying production traffic unencrypted.

Threat model: nation-state-grade adversary with physical access to the fibre between carrier regenerators. You cannot assume any single intermediate device is trustworthy. Business commitment: no training-job interruption during cutover — the link must stay up and in-service while MACsec is being enabled.

## Requirements

Deliver `exercise-01/macsec-rollout.md` (the plan) plus `exercise-01/mka-config.txt` (the vendor-syntax config fragment for one end; a sibling file for the other end is optional).

### Plan structure

1. **Executive summary.** 150 words max. The business commitment, the scope (one link), the chosen controls (MACsec cipher suite + key mode), the risk headline.
2. **Pre-change audit.**
   - MTU audit: show the computation. Carrier MTU - MACsec overhead - any other encap - fabric application MTU. State whether the fabric MTU must change.
   - Carrier-transparency audit: how you will confirm 0x88E5 passes untouched. A proposed test method (e.g., send known-pattern MACsec frames one-way with both ports down on the other end) is acceptable; "ask the carrier" alone is not.
   - PN-exhaustion budget: using the chosen cipher suite's PN width and the link rate, compute the maximum safe rekey interval. Show the math.
3. **Chosen design.**
   - Cipher suite and why (XPN variant required at 400 Gb/s — justify from Chapter 1).
   - Key-management mode. Two inter-DC links, static peering → PSK is defensible; fleet scale → 802.1X EAP-TLS. State which and why.
   - Rekey interval, and the margin over PN-exhaustion.
   - Who holds the keys (platform keystore? HSM? vendor keychain?) and the rotation procedure.
4. **Change-window script.**
   - Ordered list of steps. Numbered. Each step: command (vendor syntax), expected outcome, abort condition.
   - Includes: configure MACsec on side A with interface admin-down, bring up matching side B, verify MKA state `secured` on both ends, re-enable production traffic.
   - Explicit abort criteria for each step. "If MKA stays `authenticated-only` for > 2 min, abort" is the right shape.
5. **Post-change verification.**
   - Throughput: baseline `iperf3` or `ib_write_bw` measurement vs post-change.
   - MACsec counters: enumerate the counters (encrypted / protected / validated / invalid-ICV / late-packet / delay-protected) and the expected baseline values.
   - Fabric-side SLIs: list the `mod-109` SLIs that must remain in their normal bands during and after cutover.
6. **Failure-mode runbook.** For each of the four Chapter-1 failure modes (carrier middle-box interference, rekey storms, PN exhaustion, overbroad CAK), give: symptom, detection source, immediate mitigation, long-term fix.
7. **Rollback.** The procedure to disable MACsec and return to the pre-change state within the change window. Must be testable from the plan without further clarification.
8. **Telemetry additions.** The new SLIs this change introduces into the `mod-109` catalogue — MACsec encrypted-frame rate, invalid-ICV rate, MKA-state, rekey-event-rate — with thresholds and rationale.

### Config fragment

`exercise-01/mka-config.txt`:

- Vendor-syntax config for one end. Cipher suite, MKA policy, key chain (PSK) or dot1x profile (EAP-TLS).
- Comments on any non-default value explaining why.
- Clear indication of what must be mirrored on the other end.

### Factual-claim discipline

- Any vendor-specific claim (added latency, cipher suite support on a specific ASIC, MKA behaviour on flap) must cite a vendor-doc URL or be marked `<!-- needs-research: ... -->`.
- Carrier-specific claims (0x88E5 transparency, MTU) must identify the carrier confirmation step rather than being assumed.

## Starter guidance

- **Start from the Chapter 1 ordered sequence.** The chapter lists the ten-step rollout — use it as the plan skeleton. Each step becomes a section.
- **MTU math goes in writing.** `9216 (carrier) - 32 (MACsec SecTAG + ICV) = 9184 B available for inner Ethernet frame`. If the fabric runs 9000 B jumbo, you have headroom. If the fabric runs 9216 B edge-to-edge, you do not.
- **Cipher-suite choice is not a judgment call at 400 Gb/s.** Chapter 1 explains why XPN is mandatory. Cite that reasoning and move on.
- **Key management: pick one and defend it.** On two links with static peers, PSK with a documented rotation procedure is defensible. If the fleet is heading to dozens of inter-DC links, the plan should note the eventual migration path to 802.1X.
- **Rekey interval math.** PN width × PPS budget. With XPN-256, a 64-bit PN at 400 Gb/s × 64-byte frames (~800 Mpps worst case) still gives you hundreds of thousands of years to exhaust — the rekey interval is picked for cryptographic hygiene (operational rotation), not exhaustion. State both.
- **Abort criteria are the hardest part.** For each step, ask: "what would tell me this step failed, within what time budget?" If the answer is fuzzy, tighten it.
- **Rollback is not 'remove the config'.** A rollback that leaves the port in a half-configured state is worse than the problem. Write the explicit un-do steps.

## Acceptance criteria

You pass if `exercise-01/macsec-rollout.md` + `exercise-01/mka-config.txt` have **all** of:

- [ ] Executive summary, pre-change audit, chosen design, change-window script, post-change verification, failure-mode runbook, rollback, telemetry additions — all present.
- [ ] MTU math shown explicitly; if headroom is negative, the plan addresses it before the change.
- [ ] Cipher suite is one of `GCM-AES-XPN-128` / `GCM-AES-XPN-256` at this link rate, with Chapter-1 rationale cited.
- [ ] Key-management mode chosen with stated reasoning; key rotation procedure described.
- [ ] Rekey interval + PN-exhaustion margin computed.
- [ ] Each change-window step has a command, an expected outcome, and an abort condition.
- [ ] Failure-mode runbook covers all four Chapter-1 failure modes.
- [ ] Rollback is testable from the plan.
- [ ] At least four new SLIs proposed for the `mod-109` catalogue with thresholds + rationale.
- [ ] Every vendor-specific claim is cited or marked `<!-- needs-research: ... -->`.

## Stretch goals

- **Second end's config.** Produce the mirrored config for the other end; verify it is byte-equivalent in cipher suite and policy and that the CAK name matches.
- **802.1X-EAP-TLS path.** Produce a second plan targeting EAP-TLS instead of PSK, and identify the ten most-different lines between the two.
- **Carrier escalation memo.** Draft a one-page memo to the carrier NOC explaining the 0x88E5 transparency requirement, the MTU requirement, and the specific test you intend to run during the change window. Written for a non-expert audience.
- **Fleet-wide roll-up.** If the org has four inter-DC links, extend the plan into a phased roll-out across all four, with dependency analysis and fleet-wide abort criteria.

## Submission format

Commit to your paired solutions repo as `mod-110/exercise-01/`:

- `macsec-rollout.md` — the plan.
- `mka-config.txt` — the switch-side config fragment.
- Optional: `mka-config-sideb.txt` — the mirrored config for the other end.
- Optional: `eap-tls-alt-plan.md` — the 802.1X variant from the stretch goal.
- Optional: `carrier-memo.md` — the escalation memo.
