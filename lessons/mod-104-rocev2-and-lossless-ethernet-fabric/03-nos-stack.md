# The Data-Plane NOS Stack: SONiC, Cumulus, EOS, NX-OS, Junos

Chapter 2 named every DCB knob you have to turn. This chapter is **where you turn them** on each of the five Network Operating Systems that run modern AI-Ethernet fabrics:

1. **Linux SONiC** — community-governed under the Linux Foundation / Open Compute Project. The whitebox default. Runs on Broadcom (Tomahawk, Jericho), Marvell, NVIDIA Spectrum, and Innovium silicon.
2. **NVIDIA Cumulus Linux** — Debian-based NOS, originally from Cumulus Networks, now bundled with NVIDIA Spectrum platforms. Config via `nv` (NVUE) or classic FRR + `/etc/network/`.
3. **Arista EOS** — proprietary, extended Linux underneath. The industry reference for high-end switch CLI. SysDB + agents.
4. **Cisco NX-OS** — proprietary, used on Nexus 9000-series. The incumbent in many enterprises that are now building AI pods.
5. **Juniper Junos (Evolved)** — proprietary, running on QFX and PTX series. Strong in service-provider-adjacent AI builds.

The job of this chapter is **not** to teach you one NOS end-to-end; each vendor has 1000+ pages of docs. The job is to give you the **minimal mental model** per NOS and a **side-by-side table of the twelve knobs that matter for a RoCE leaf-spine**, so you can walk into any one of these stacks and know what to type and why.

## When to pick which NOS

Four sentences, roughly ranked by frequency of use in a 2026 AI build:

- **SONiC** is the default for new whitebox AI pods — Meta, Microsoft, Alibaba, ByteDance. Pick it when you have in-house switch engineers and you want control; it is Linux all the way down.
- **Cumulus** is the default when you buy NVIDIA Spectrum systems and want vendor-turnkey. The bootstrap is faster than SONiC; the AI-fabric buffer profiles are vendor-blessed; NetQ gives you observability out of the box.
- **Arista EOS** is the default when you want brand-tested AI-grade switching and are willing to pay for it. Arista's AI Networking (R4 + 7700R4 + 7060X6 + the DCS-7060DX5-64 class) is a strong AI-fabric story with mature RoCE tuning guides.
- **Cisco NX-OS** and **Juniper Junos** are the right picks when the broader data-center standard is already Cisco or Juniper and the AI pod needs to integrate. Both now have AI-fabric reference designs (Cisco Nexus 9300 EX/FX, Juniper QFX5240).

See each vendor's AI Networking collateral in `resources.md`. This chapter deliberately keeps the comparison **engineering-first** — the CLI matters, the vendor hype does not.

## The twelve knobs, side by side

The table below is the one page an AI-network engineer actually tapes to their wall. Every row is a decision you have to make once per NOS per fabric.

| Knob | SONiC | Cumulus | EOS | NX-OS | Junos |
|---|---|---|---|---|---|
| **Trust DSCP** | `config qos reconfigure` + `pg_profile_lookup.ini` sets DSCP→TC map | `nv set qos remark trust dscp` | `qos trust dscp` per interface | `qos trust-mode dscp` system-wide or per-interface | `class-of-service classifiers dscp` |
| **DSCP→TC map** | `DSCP_TO_TC_MAP` in config DB | `nv set qos traffic-pool dscp-to-tc` | `qos map dscp 26 to traffic-class 3` | `class-map type qos match dscp 26; class policy-map` | `classifiers dscp <name> forwarding-class roce` |
| **PFC on priority 3** | `PFC_ENABLE = "3"` + `buffer_pg` lossless | `nv set interface swpX qos pfc tx enabled priority 3` | `priority-flow-control mode on; priority-flow-control priority 3 no-drop` | `priority-flow-control mode on; no-drop cos 3` | `congestion-notification-profile ... flow-control-queue 3` |
| **PFC watchdog** | `PFC_WD_ENABLE = "true"` per port + `pfc_wd_restoration_time` | `nv set interface swpX qos pfc watchdog` | `priority-flow-control pause watchdog` | `priority-flow-control watch-dog` | **Not uniformly supported — check QFX release notes** |
| **ETS bandwidth** | `SCHEDULER` tables with `type = DWRR`, `weight = 85` | `nv set qos traffic-pool scheduler weight 85` | `tx-queue 3 bandwidth percent 85` | `class policy-map bandwidth percent 85` | `scheduler-maps roce transmit-rate percent 85` |
| **Strict priority for CNP** | `SCHEDULER` `type = STRICT` on queue 7 | `nv set qos traffic-pool scheduler priority strict` | `tx-queue 7 priority strict` | `class policy-map priority level 1` | `scheduler cnp priority strict-high` |
| **WRED on TC3** | `WRED_PROFILE` with `wred_green_enable` + thresholds | `nv set qos traffic-pool congestion-control ecn` | `random-detect ecn; random-detect traffic-class 3 min ... max ... prob ...` | `random-detect ecn; random-detect minimum-threshold ... maximum-threshold ...` | `red-drop-profiles ... fill-level ... drop-probability ...` |
| **ECN marking enabled** | `wred_green_enable = true` with ECN bit flagged | `nv set qos traffic-pool congestion-control ecn` (default: on) | `random-detect ecn` keyword | `random-detect ecn` keyword | `drop-profile-type ECN` on red-drop-profile |
| **BGP unnumbered** | FRR config via `vtysh`: `neighbor swpX interface remote-as external` | `nv set router bgp neighbor swpX remote-as external` | EOS does not do RFC-5549 unnumbered BGP natively (use numbered /31) | NX-OS has partial unnumbered support; usually numbered /31 | Similar — numbered /31 is the Junos norm |
| **EVPN L3VNI** | SONiC `BGP_EVPN` table | `nv set evpn enable on; nv set vrf ... evpn vni 10001` | `router bgp ... address-family evpn` | `feature nv overlay; feature vn-segment-vlan-based; interface nveX` | `routing-instances ... instance-type evpn` |
| **Buffer profile** | `BUFFER_PROFILE` in config DB; vendor-shipped `*.j2` templates per platform | `nv set interface swpX qos buffer-pool` (vendor-shipped) | `platform trident3 forwarding-mode` + Arista's AI profile | `qos service-policy type queuing output` with Nexus AI profile | `chassis fpc X pic 0 traffic-manager buffers ...` |
| **Telemetry / streaming** | SONiC `gNMI` subscriptions; in-band telemetry (INT) if ASIC supports | NetQ agent; gNMI | Arista Streaming Telemetry (`management api` → `openconfig`) | NX-OS streaming telemetry over gRPC | Junos Telemetry Interface (JTI) |

Twelve knobs, five NOSes, sixty cells. You do not memorise sixty things. You memorise:

- The **conceptual rows** (what the knob does — Chapter 2 covers this).
- The **NOS you're actually using**.
- Where the other four are documented so you can look them up on a bake-off.

Below, each NOS gets a paragraph on its *flavour* — the way it feels to operate — plus the config snippet for the three highest-leverage knobs (PFC, ECN, buffer profile).

## SONiC, in one page

SONiC is **not** a classic switch NOS. It is a container-orchestration stack on top of Debian: SWSS / syncd / FRR / snmp / telemetry / etc. all run as Docker containers managed by supervisord, and configuration lives in **Redis** as a set of tables (CONFIG_DB, APPL_DB, ASIC_DB). CLI tools (`config`, `show`) read and write to Redis; `swssyncd` watches APPL_DB and programs the ASIC via SAI (Switch Abstraction Interface). This is why SONiC is portable across Broadcom / Marvell / Spectrum / Innovium silicon — SAI is the abstraction.

The configuration source of truth is `/etc/sonic/config_db.json`. For an AI leaf, the relevant snippet (abbreviated):

```json
"DSCP_TO_TC_MAP": {
  "AI_MAP": {
    "26": "3",
    "48": "7"
  }
},
"TC_TO_PRIORITY_GROUP_MAP": {
  "AI_MAP": { "3": "3", "7": "7" }
},
"TC_TO_QUEUE_MAP": {
  "AI_MAP": { "3": "3", "7": "7" }
},
"WRED_PROFILE": {
  "AI_WRED": {
    "wred_green_enable": "true",
    "ecn": "ecn_all",
    "green_min_threshold": "150000",
    "green_max_threshold": "1500000",
    "green_drop_probability": "5"
  }
},
"SCHEDULER": {
  "AI_DWRR_3": { "type": "DWRR", "weight": "85" },
  "AI_STRICT_7": { "type": "STRICT" }
},
"PFC_ENABLE": {
  "Ethernet0": { "pfc_enable": "3" }
},
"PFC_WD_TABLE": {
  "Ethernet0": {
    "action": "drop",
    "detection_time": "200",
    "restoration_time": "200"
  }
}
```

Apply with `config reload -y`. The SONiC docs (linked in `resources.md`) have the full `AI_LOSSLESS` buffer template for each major platform — use the vendor-shipped `.j2` template for your silicon and tune WRED only.

SONiC's CLI is Linux-native: `vtysh` for BGP/EVPN (FRR), `sonic-cfggen` for templating, `redis-cli -n 4 HGETALL …` for debugging. If you are comfortable with `systemctl` and `docker ps`, SONiC is immediately legible.

## Cumulus Linux, in one page

Cumulus is Debian + FRR + a NOS-layer that integrates FRR with the ASIC SDK. Since the NVIDIA acquisition, the configuration surface is **NVUE** — `nv set … / nv show … / nv config apply` — which is YAML-like, transactional, and the preferred path for new builds. Classic Cumulus (`/etc/network/interfaces`, `/etc/frr/frr.conf`) still works and is still the right answer for legacy configurations, but new work should be NVUE.

An AI leaf in NVUE:

```
nv set interface swp1-32 type swp
nv set interface swp1-32 qos trust dscp
nv set interface swp1-32 qos pfc tx enabled priority 3
nv set interface swp1-32 qos pfc watchdog
nv set qos traffic-pool AI_POOL congestion-control ecn
nv set qos traffic-pool AI_POOL congestion-control red-min 150000
nv set qos traffic-pool AI_POOL congestion-control red-max 1500000
nv set qos traffic-pool AI_POOL congestion-control red-probability 5
nv set qos traffic-pool AI_POOL scheduler weight 85
nv set vrf default router bgp autonomous-system 65001
nv set vrf default router bgp neighbor swp1 remote-as external
nv config apply
```

Cumulus ships **AI-specific buffer profiles** on Spectrum platforms (see `nv show platform buffer-profiles`). Use `nvue_buffer_profile = ROCE_LOSSLESS` as your starting point on Spectrum-4; override only the WRED thresholds.

Cumulus's operational feel: BGP-unnumbered is the native path (`nv set router bgp neighbor swpX remote-as external` is literally all you need on a leaf-spine), everything is `nv show` with `--output json` for automation, and NetQ (Chapter 4) is the native telemetry stack.

## Arista EOS, in one page

EOS is CLI-driven (IOS-like, with its own flavour) and APIs are via `eAPI` (JSON over HTTPS) and native gNMI. SysDB is the in-memory state store; CloudVision Portal (CVP) is the network-management plane.

An AI leaf in EOS — PFC + ECN + ETS snippet:

```
qos map dscp 26 to traffic-class 3
qos map dscp 48 to traffic-class 7

interface Ethernet 1-32
   mtu 9216
   qos trust dscp
   priority-flow-control mode on
   priority-flow-control priority 3 no-drop
   priority-flow-control pause watchdog action errdisable timeout 1 second

policy-map type qos AI_QOS
   class class-default
      police rate pps
   class ROCE_DATA
      bandwidth percent 85
      random-detect ecn minimum-threshold 150 kbytes maximum-threshold 1500 kbytes drop-probability 5
   class CNP
      priority strict

platform trident forwarding-mode hardware-rate-limited  ! platform-dependent
```

EOS strengths in AI: battle-tested CLI, exhaustive `show` family (`show priority-flow-control`, `show qos interface counters`, `show tech-support`), and streaming-telemetry support under `management api gnmi`. The weakness is RFC-5549 unnumbered BGP — EOS prefers numbered /31s on fabric links, so your addressing plan looks more like a classic campus fabric and less like SONiC/Cumulus.

## Cisco NX-OS, in one page

NX-OS is CLI-driven with a Linux underlay you can reach via `run bash sudo bash`. The config model is Cisco classic: `feature X; interface Y; policy-map Z`. On AI-specific Nexus (9300-FX2 / FX3 / GX2 / 9700-EX6 / 9336C-FX2), there are AI-training reference designs published by Cisco that bundle the PFC + ECN + buffer config.

An AI leaf in NX-OS — snippet:

```
feature pfc
feature lldp
feature bgp

class-map type qos match-any ROCE_DATA
   match dscp 26
class-map type qos match-any CNP
   match dscp 48

policy-map type qos AI_QOS
   class ROCE_DATA
      set qos-group 3
   class CNP
      set qos-group 7

system qos
   service-policy type qos input AI_QOS

class-map type queuing match-any c-out-q3
   match qos-group 3
class-map type queuing match-any c-out-q7
   match qos-group 7

policy-map type queuing AI_OUT
   class type queuing c-out-q3
      bandwidth percent 85
      random-detect ecn minimum-threshold 150000 maximum-threshold 1500000 drop-probability 5
   class type queuing c-out-q7
      priority level 1

interface Ethernet1/1-32
   priority-flow-control mode on
   priority-flow-control watch-dog
   service-policy type queuing output AI_OUT

qos service-policy type queuing output default-out-policy
```

Follow Cisco's AI Networking design guides (linked in `resources.md`) for the full platform-specific buffer config. NX-OS's advantage in a mixed shop is Cisco-standard `show` commands and NX-API for automation.

## Juniper Junos (Evolved), in one page

Junos uses a **hierarchical config** (`set / show / commit`) with transactional commits. Junos Evolved on QFX5240 and PTX is the current AI-fabric path; traditional Junos on QFX5110/5200 covers older pods.

An AI leaf in Junos — snippet:

```
set class-of-service forwarding-classes class roce queue-num 3 priority high no-loss
set class-of-service forwarding-classes class cnp queue-num 7 priority strict-high

set class-of-service classifiers dscp ai-classifier forwarding-class roce loss-priority low code-points 011010   # 26
set class-of-service classifiers dscp ai-classifier forwarding-class cnp  loss-priority low code-points 110000   # 48

set class-of-service interfaces et-0/0/* unit 0 classifiers dscp ai-classifier

set class-of-service congestion-notification-profile ai-pfc input ieee-802.1 code-point 011 pfc
set class-of-service interfaces et-0/0/* congestion-notification-profile ai-pfc

set class-of-service drop-profiles ai-wred interpolate fill-level 10 drop-probability 0
set class-of-service drop-profiles ai-wred interpolate fill-level 90 drop-probability 5
set class-of-service schedulers ai-roce transmit-rate percent 85 drop-profile-map protocol any loss-priority low drop-profile ai-wred
```

Junos's commit-and-rollback is the single most pleasant operational feature of any NOS on this list — you `commit confirmed 2` and if you break the network you don't, it rolls back automatically. For large AI builds this is a serious operational safety win.

## BGP-unnumbered vs. EVPN control plane

Two control-plane choices for the IP underlay on an AI fabric:

**BGP-unnumbered (IPv6 link-local + RFC-5549 IPv4-over-IPv6-nexthop)** — the Cumulus / SONiC default. Every leaf-spine link is a /31-free interface; BGP neighbors are discovered via IPv6 Router Advertisement on `swp` interfaces; IPv4 NLRI is carried over IPv6 next-hops. Benefits: zero IP addressing burden on the underlay, auto-discovery via LLDP + IPv6 RA, trivial scaling. This is the clean modern default.

**Numbered /31 fabric links** — the EOS / NX-OS / Junos default. Each leaf-spine link gets a /31 IPv4 pair; BGP sessions ride the /31. Benefits: operational familiarity, trivially supported on every NOS, inspectable with `traceroute`. Drawback: address management across thousands of links.

**EVPN control plane** rides either underlay (Chapter 6 is the deep dive). EVPN on top of unnumbered fabric is the Cumulus/SONiC norm; EVPN on numbered fabric is the Arista/Cisco/Juniper norm. The Type-2 (MAC/IP) and Type-5 (prefix) route families give you multi-tenant segmentation on top.

The **underlay IGP choice** is almost always eBGP leaf-spine — never OSPF or IS-IS, because the single biggest fabric-stability property of eBGP is **AS path for loop detection**, and that is what rescues you when a configuration mistake produces a routing paradox. AI fabrics are also large enough (hundreds to thousands of switches) that IGP flooding becomes a real concern; eBGP's incremental update model scales cleanly.

## Buffer profiles — the one place to not improvise

Every modern ASIC (Spectrum-4, Tomahawk-5, Jericho-3 AI, Trident 4C) has a published **RoCE-optimised buffer profile** from the chip vendor, and every NOS exposes it:

- SONiC — `pg_profile_lookup.ini` per platform, ships with Broadcom / Spectrum / Marvell reference profiles. See `/usr/share/sonic/device/<platform>/*.ini`.
- Cumulus — `nv show platform buffer-profiles` and `nv set qos buffer-pool`.
- EOS — `platform trident3 forwarding-mode` + Arista's AI-training buffer profile (contact Arista AI team for the reference).
- NX-OS — Nexus AI-training buffer profile; documented in the Cisco AI Networking design guide.
- Junos — `chassis fpc N pic 0 traffic-manager buffers` with the Juniper AI reference.

The rule: **pick the vendor profile matching your ASIC, apply it, and tune only the three WRED numbers and the one PFC watchdog threshold**. Do not attempt to re-derive a buffer allocation from Broadcom's ASIC datasheet. You will get it wrong, lose a week, and ship an unstable fabric. Vendor profiles exist for a reason; use them.

## The five-minute health check

On any NOS, after turning up PFC and ECN, the first operational scan is the same shape:

1. **Interface and MTU** — `show interface Ethernet1/1` (EOS/NX-OS), `nv show interface swp1` (Cumulus), `show interfaces et-0/0/0 extensive` (Junos), `show interfaces status` (SONiC). Confirm 400G up, MTU 9216, no CRC errors.
2. **PFC counters** — `show priority-flow-control` (EOS), `show qos interface swp1 pfc-counters` (Cumulus/NVUE), `show interface priority-flow-control` (NX-OS), `show class-of-service interface et-0/0/0` (Junos), `show pfc counters` (SONiC). Expect nonzero RX/TX on priority 3 under load; zero on priority 7.
3. **ECN / WRED counters** — `show qos random-detect` (EOS), `show qos congestion-control counters` (Cumulus/NVUE), `show queuing interface` (NX-OS), `show class-of-service drop-profile` (Junos), `show queuing counters` (SONiC). Expect nonzero marked packets under load.
4. **Buffer usage** — `show platform buffer` (varies). Watch for lossless-pool high-watermark approaching ceiling.
5. **BGP sessions** — `show ip bgp summary` (all four classic NOS), `nv show router bgp` (NVUE), `show bgp neighbor` (SONiC via FRR). Confirm every spine neighbor is Established.

Each of those five commands is a single line. Running them on every leaf after a change takes 60 seconds and catches ~90 % of fabric misconfigurations. The exercise 03 asks you to produce the five-command cheat sheet for the NOS of your choice.

## Automation posture

An AI fabric has 50–500 switches. Hand-CLI is not an option. Each NOS has a native path:

- **SONiC** — Jinja2 templates + CONFIG_DB JSON. CI pipeline renders, then `scp` + `config reload`. gNMI for runtime changes; `sonic-mgmt` project for test.
- **Cumulus** — Ansible modules (`nvidia.nvue`), NetQ API for state. Some shops still use `ifupdown2` + templates for backward compatibility.
- **EOS** — Ansible (`arista.eos`), CloudVision CVaaS for inventory + change management, native eAPI for runtime, AVD (`arista.avd`) for a full config-generation framework.
- **NX-OS** — Ansible (`cisco.nxos`), Cisco NDFC for inventory, DevNet-provided Jinja templates.
- **Junos** — Ansible (`juniper.junos`), Junos XML API, Apstra for intent-based management.

All five converge on: **a declarative source of truth in git, a renderer that produces per-switch config, a commit workflow that applies and verifies**. Chapter 11 (`mod-111-scheduler-and-platform-integration`) picks up this thread in the context of scheduler integration.

## What's in `mod-109` vs. what's in this chapter

Chapter 2 of this module was the protocol-level configuration. This chapter is the NOS-level configuration. **`mod-109` is the observability catalogue** — which counter to alert on, which SLO to publish, which anomaly to page on. The three chapters sit in a line: protocol → config → observability.

## Summary

- The five production NOSes for AI RoCE Ethernet fabrics are **SONiC, Cumulus, Arista EOS, Cisco NX-OS, Juniper Junos**. SONiC and Cumulus dominate whitebox/NVIDIA-turnkey; EOS/NX-OS/Junos dominate branded enterprise builds.
- The twelve-knob matrix at the top of this chapter is the piece you tape to your wall. Every knob is a Chapter 2 concept in NOS-specific syntax.
- **Use the vendor-blessed buffer profile for your ASIC. Do not re-derive.** Tune WRED thresholds and PFC watchdog only.
- **BGP-unnumbered leaf-spine** is the clean modern underlay (SONiC/Cumulus native); numbered /31 is the industry-norm alternative (EOS/NX-OS/Junos native). EVPN overlays either (Chapter 6).
- The five-command health check — interface, PFC, ECN, buffer, BGP — catches 90 % of fabric misconfiguration. Make it a habit.
- Hand-CLI does not scale; adopt a declarative-config + git + CI pipeline on day one. Every NOS has one.

Chapter 4 turns to **Spectrum-X** — the NVIDIA reference AI-Ethernet platform that bundles the Chapter 1–3 story with in-fabric adaptive routing and congestion control.
