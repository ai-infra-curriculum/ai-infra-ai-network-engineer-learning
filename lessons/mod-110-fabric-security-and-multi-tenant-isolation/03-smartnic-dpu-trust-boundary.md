# The SmartNIC / DPU Trust Boundary

The isolation boundaries in Chapters 1 and 2 stop at the fabric edge. Once a frame lands on a tenant host, the host's kernel decides what to do with it. On a classical NIC that is correct: the host is the trust unit. On an AI fabric with a DPU, the trust unit shifts — the DPU is a *separate computer* sitting between the fabric and the host, running its own OS, with its own filesystem, its own management plane, and its own ACL / policing / telemetry engines. That shift is this chapter.

Two deployment patterns:

- **Host-trusted DPU** — the DPU is a smart NIC offloading things the host kernel otherwise would do (packet steering, OVS datapath, VirtIO, light firewall). Trust is identical to a NIC.
- **Host-untrusted DPU** — the DPU is the only authority the fabric trusts. The host is treated as a workload tenant, not infrastructure; the DPU enforces policy on all host-originated traffic. This is the architecture CSPs use for IaaS and the architecture a production multi-tenant AI fabric converges on.

This chapter is about the second pattern. The engineering question is not "what can a DPU do" — it is "what does it mean for the DPU to be the trust boundary, and what fails if it is wrong?"

Primary references:

- NVIDIA BlueField-3 DPU product brief — [nvidia.com/en-us/networking/products/data-processing-unit](https://www.nvidia.com/en-us/networking/products/data-processing-unit/).
- NVIDIA DOCA SDK documentation — [docs.nvidia.com/doca](https://docs.nvidia.com/doca/).
- AMD Pensando (Elba / Giglio / Salina) product documentation — [amd.com/en/products/data-processing-units/pensando](https://www.amd.com/en/products/data-processing-units/pensando.html). Per-SoC product briefs (e.g. [Giglio](https://www.amd.com/content/dam/amd/en/documents/pensando-technical-docs/product-briefs/pensando-giglio-product-brief.pdf), [Elba](https://www.amd.com/content/dam/amd/en/documents/pensando-technical-docs/product-briefs/pensando-elba-product-brief.pdf), [Salina](https://www.amd.com/content/dam/amd/en/documents/pensando-technical-docs/product-briefs/pensando-salina-product-brief.pdf)) are linked from that page.
- NIST SP 800-207, *Zero Trust Architecture* — [doi.org/10.6028/NIST.SP.800-207](https://doi.org/10.6028/NIST.SP.800-207). Chapter 4 picks this up explicitly.
- CSA, *SDP and Zero Trust* — [cloudsecurityalliance.org/research/topics/zero-trust](https://cloudsecurityalliance.org/research/topics/zero-trust/).

## What a DPU is, concretely

A DPU is a smart NIC with four non-negotiable properties that make it a trust-boundary candidate:

1. **Its own CPU complex and OS**, isolated from the host. On BlueField-3 this is up to 16 Armv8.2 Cortex-A78 cores running an Ubuntu-based BlueField OS / DOCA image; on Pensando Elba and Giglio it is a 16-core Cortex-A72 cluster running the Pensando software stack (see the [AMD Pensando Giglio product brief](https://www.amd.com/content/dam/amd/en/documents/pensando-technical-docs/product-briefs/pensando-giglio-product-brief.pdf)).
2. **A hardware packet-processing pipeline** — P4-programmable or fixed-function — that enforces datapath policy without host involvement. On BlueField this is the ASAP² engine + eBPF / OVS-hardware offload; on Pensando it is the P4 pipeline.
3. **A management plane disjoint from the host**, reachable over a separate OOB port or a dedicated management VF, with its own IP address, credentials, and lifecycle.
4. **Attested boot / signed firmware** — the DPU can prove to an attestation service that it is running the firmware the platform owner expects, independent of the host.

Any device missing one of these four is a smart NIC, not a trust boundary. A classical NIC with a kernel driver and in-host configuration cannot be trusted while the host is not; it is subordinate to the host.

## The shift: from host-trusted to DPU-trusted

### Host-trusted mode (what most fabrics start as)

Flow policy, NAT, encryption, telemetry — everything configured through the host kernel. The DPU is hardware that accelerates a host-owned policy. Compromise the host, you compromise the policy.

### DPU-trusted mode

The DPU boots an image signed by the platform owner. It brings up its own management-plane connection to the fabric security controller. It installs the tenant-isolation policy (ACLs, flow rules, encryption endpoints) *before* the host boots. When the host boots, the DPU presents one or more VFs to it — the host sees a NIC. The DPU is now a mandatory enforcement point between the host and the fabric: every packet the host sends traverses the DPU pipeline before leaving; every packet arriving traverses the DPU pipeline before being presented to the host.

Compromise the host, and the host sees exactly what the DPU presents — a VF plus whatever VFs the DPU's policy allows. The host cannot reconfigure the DPU, cannot see other tenants' traffic, cannot bypass the DPU's ACLs.

The trust statement, in one sentence: **the DPU authenticates to the fabric and enforces the fabric's policy on the host, not the other way around.**

## What the DPU enforces

On a production AI fabric, the DPU is the policy-enforcement point for:

### 1. Tenant-level NAT / firewall

Between the host VFs and the fabric, the DPU runs stateful firewall rules keyed by tenant identity (tenant ID in a VXLAN VNI, pKey, or local flow-ID). The host's view of the fabric is confined to what the tenant's policy permits. A compromised root user on the host can send any packet they like; the DPU drops anything outside the tenant's reachability policy.

Two engineering notes:

- Stateful conntrack on a DPU is expensive — flow-count caps are an explicit design constraint. On BlueField-3 this is a documented hardware flow-table size (tens of millions of entries); on Pensando the P4 pipeline + table dimensions set the limit. Design for a realistic flows/tenant budget.
- Rule push latency matters on container churn. If the policy is pushed on every pod schedule event, measure the end-to-end rule-install time from controller → DPU → pipeline. It is a primary SLI of the DPU control plane.

### 2. Encryption and decryption

The DPU owns the tenant's cryptographic endpoints, not the host. Patterns in current deployments:

- **IPsec offload.** DPU terminates IPsec SAs; host sees cleartext inside its tenant network. Works well for host-to-host across the WAN and for site-to-site VPN into the AI fabric.
- **TLS offload.** DPU offloads record-layer crypto for high-rate inference endpoints; the host application still speaks TLS but the DPU does the per-packet AES-GCM.
- **MACsec offload.** DPU terminates MACsec on its fabric-side port (Chapter 1). Host-side traffic is in the clear to the DPU, encrypted beyond it.

The single most important engineering question: **who holds the private keys?** In host-trusted mode, the host can read them. In DPU-trusted mode, the keys are provisioned to the DPU over the DPU-side management plane and never cross into host memory. This is the only configuration that lets you make a defensible statement about key compromise after a host breach.

### 3. Tenant-side telemetry

The DPU exposes a per-tenant view of telemetry — flow records, counters, drop reasons — that the tenant can subscribe to without seeing anything about other tenants. The DPU's DOCA Telemetry Service (BlueField) or Pensando telemetry pipeline (Giglio) is the per-tenant observability surface that `mod-109`'s per-tenant SLIs sit on top of.

### 4. RDMA / RoCE policy

A particular concern for AI fabrics. A compromised host with raw RDMA verbs access can post reads against remote memory regions that the host has registered. Policy enforcement for RDMA has to live below the host:

- The DPU gates QP creation and MR registration against a tenant policy (which pKeys, which GID / GUID ranges, which remote MRs are reachable).
- The DPU polices per-QP credit / bandwidth — the control-plane policer that stops a tenant from running the physical link at 100% every tick.
- The DPU owns the RDMA retransmit / congestion state for tenant traffic, so a tenant cannot forge PFC frames or CNPs upstream.

This is one of the places where "DPU is the trust boundary" is operationally meaningful. On a NIC-trusted fabric, RDMA security is the host kernel's problem. On a DPU-trusted fabric, RDMA security has a dedicated enforcement point that does not rust with host kernel CVEs.

## BlueField deep-dive: separated and embedded modes

NVIDIA BlueField-3 (and its predecessors) ships with a mode switch that is the single most important configuration choice in a DPU-trust deployment:

- **Separated-host mode (host-trusted).** The DPU presents a VF to the host; policy is managed through the host kernel's standard tools. Equivalent to a smart NIC. Default out-of-the-box.
- **DPU mode (host-untrusted).** The DPU owns the SmartNIC's control plane. The host sees a NIC VF with limited privileges. All management (netdev admin, flow rules, encryption config) is on the DPU Arm OS, reachable only via the DPU management plane.

The DPU-mode config is the one you want for multi-tenant isolation. It is also the one that requires the biggest shift in operational practice — your runbooks, your telemetry subscriptions, your firmware update tooling all now target the DPU as an independent host.

Related documentation: see the DOCA Programming Guide and BlueField Networking Platform documentation under [docs.nvidia.com/doca](https://docs.nvidia.com/doca/).

### DOCA — the DPU programming model

DOCA is the software stack that runs on BlueField. Three parts you need to know:

- **DOCA Flow** — API for programming the ASAP² pipeline (matches, actions, counters).
- **DOCA Telemetry Service (DTS)** — exports DPU-side counters, flow records, and drop reasons in a schema the shared pipeline consumes.
- **DOCA Argus** (with the lower-level **DOCA App Shield** library underneath it) — host-introspection services that read host memory from the DPU side for runtime security monitoring (see the [DOCA Argus Service Guide](https://networking-docs.nvidia.com/doca/archive/3-5-0/doca-argus-service-guide)).

A multi-tenant AI fabric uses all three: DOCA Flow installs the per-tenant pipeline, DTS exposes the per-tenant telemetry, and the host-introspection agent is the DPU-side detection control.

## Pensando / AMD Giglio compare-point

The Pensando architecture (AMD Giglio as the current generation; Elba / Capri in prior gens) is the primary comparison point for BlueField in production AI / cloud fabrics. Where BlueField runs an Arm OS with a programmable datapath, Pensando organises around a **P4-programmable pipeline** (16 stages, similar to Tofino conceptually) with an Arm control-plane cluster that configures and monitors it.

Operational differences worth calling out:

- **Programming model.** BlueField = DOCA Flow + Arm-OS applications; Pensando = PSM (Policy and Services Manager) + P4 pipeline programs. If your team speaks P4 fluently, Pensando's model is more direct; if you want higher-level APIs and a richer Linux-on-DPU experience, BlueField is a better fit.
- **Ecosystem fit.** BlueField is tightly integrated with the NVIDIA networking stack (Spectrum-X, UFM, NetQ, DOCA, Mellanox ConnectX heritage); Pensando is deployed via a vendor-neutral PSM (used in HPE Aruba, VMware, and classical enterprise contexts).
- **Form factor and placement.** Both come in PCIe card and switch-embedded forms. In an AI fabric, the host-side DPU is the dominant placement; in a cloud IaaS context you may see "DSS" (distributed services switch) placements.
- **Attestation and signing.** Both support signed firmware and secure boot anchored in a hardware root of trust (e.g., the Elba / Giglio product briefs specify "secure boot with hardware root of trust"); the specific attestation protocol stack is vendor- and release-specific, so pin it against current security documentation when the fleet-wide attestation service is defined.

The design question is almost never "which is strictly better"; it is "which matches the rest of our platform's management surface." An NVIDIA-heavy AI fabric converges to BlueField; a mixed-vendor fabric plus a strong P4 bench converges to Pensando.

## The attestation anchor

A DPU-trust architecture relies on the DPU being what you think it is. Two concrete practices:

1. **Signed firmware + measured boot.** The DPU's bootloader verifies the firmware signature against a platform public key before executing. Measurements are recorded into a TPM or TPM-equivalent and can be read back by the platform owner via attestation.
2. **Remote attestation protocol.** The DPU authenticates to a fleet attestation service at boot and periodically thereafter, presenting a signed quote of its measurements. The attestation service decides whether the DPU is cleared to participate in the fabric. If it is not, the fabric does not route tenant traffic through it.

This is the mechanism that connects the DPU trust boundary to the broader zero-trust architecture (Chapter 4). Without it, a "DPU-trusted" deployment is one supply-chain attack away from an undetected compromise. With it, a compromised DPU fails the attestation challenge and is quarantined.

## What the DPU does *not* do

- **The DPU is not a hardware firewall for the host's user-space.** If a tenant's training job contains a vulnerability that reaches an exposed service on the tenant's own VF IP, the DPU can enforce *which other endpoints can talk to it* but cannot inspect the application protocol. Application-layer defence is still the application's responsibility.
- **The DPU is not a secure enclave for training data.** The host still sees its tenant's training data in RAM. The DPU keeps *other tenants* from reaching it on the fabric; it does not keep the local process from reading it.
- **The DPU is not a substitute for Chapter 1's wire encryption.** On the untrusted inter-DC span, MACsec is still the right control; the DPU terminates the MACsec session but does not replace it.
- **The DPU is not a substitute for Chapter 2's fabric partitioning.** Switches still enforce pKeys / VRFs; the DPU enforces at a different layer in the same stack.

## Failure modes

Three failure modes that recur in DPU-trust rollouts.

### 1. Mode confusion

A fleet with some DPUs in "DPU mode" and some in "separated-host mode" has a broken trust story. A tenant whose policy assumes DPU enforcement lands on a host where the DPU is in host-trusted mode and the policy is silently unenforced. Mitigation: inventory and continuously-verify the DPU mode of every host; refuse to schedule multi-tenant workloads on hosts in the wrong mode.

### 2. Rule-table exhaustion

A DPU has a finite flow table. A tenant with pathological control-plane churn (e.g., short-lived connections under a misbehaving mesh) can push the table into eviction / overflow. Overflow behaviour is vendor-specific and sometimes includes "software fallback" that is 100× slower. Mitigation: per-tenant rule budgets; alarm on table utilisation; DPU-side policer on connection-establishment rate.

### 3. Management-plane co-mingling

Inviting convenience: route the DPU management plane through the host OOB interface. Result: a host-root user can snoop or disrupt the DPU's management-plane traffic. Mitigation: a strictly separate OOB network for DPU management, or a logically isolated VF that the host cannot access.

## Where this chapter sits

Chapters 1 and 2 secured the fabric itself — wire encryption and tenant partitioning. Chapter 3 moves the trust boundary onto the host — not into the host. Chapter 4 maps all three controls to the SP 800-207 Zero Trust pillars; Chapter 5 maps them to the MITRE ATLAS techniques they defeat.

## Summary

- A DPU is a smart NIC with its own CPU, isolated OS, its own management plane, a programmable data-plane pipeline, and signed / attested firmware. A smart NIC missing any of these is not a trust boundary.
- In DPU-trusted mode the DPU authenticates to the fabric and enforces policy on the host, not the other way around. The host is treated as a tenant, not infrastructure. BlueField's "DPU mode" vs "separated-host mode" is this toggle made explicit.
- The DPU enforces tenant-level NAT / firewall, cryptographic endpoints (IPsec, TLS, MACsec termination), per-tenant telemetry, and RDMA policy. Keys live on the DPU, not the host.
- BlueField (NVIDIA, DOCA / Arm-Linux programming model) and Pensando / Giglio (AMD, P4-pipeline + PSM) are the two realistic DPU families; choice is driven by ecosystem alignment, not single-metric superiority.
- The DPU's trustworthiness is anchored in signed-firmware + measured-boot + remote-attestation. Without attestation, the DPU-trust story is no stronger than hardware supply chain.
- The three recurring failure modes are mode confusion across the fleet, flow-table exhaustion, and management-plane co-mingling with the host. Each has a direct mitigation and a telemetry SLI.
- Chapter 4 maps Chapters 1–3 onto SP 800-207 Zero Trust and the CISA AI-systems-securely guidance; Chapter 5 maps them to MITRE ATLAS. The DPU is the policy-enforcement point for most of what shows up in those mappings.
