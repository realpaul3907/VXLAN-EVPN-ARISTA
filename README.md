<div align="center">

# 🌐 Arista BGP EVPN-VXLAN Labs

**Enterprise Data Center Networking · EVE-NG · Arista vEOS**

Hands-on EVPN-VXLAN design, configuration, verification, and troubleshooting across three labs.

![Platform](https://img.shields.io/badge/Platform-EVE--NG-2563eb) ![Network OS](https://img.shields.io/badge/Network%20OS-Arista%20vEOS-16a34a) ![Control Plane](https://img.shields.io/badge/Control%20Plane-BGP%20EVPN-7c3aed) ![Data Plane](https://img.shields.io/badge/Data%20Plane-VXLAN-ea580c) ![Completed Labs](https://img.shields.io/badge/Completed%20Labs-3-brightgreen)

</div>

## 🧭 Quick Navigation

| Start here | Architecture | Technical reference |
|:---|:---|:---|
| [Overview](#-project-overview) | [Lab 01](#-lab-01-single-site-evpn-vxlan) | [EVPN Route Types](#-evpn-route-types) |
| [Completed Labs](#-completed-labs) | [Lab 02](#-lab-02-multi-site-evpn-dci) | [Verification Commands](#-verification-commands) |
| [Repository Structure](#-repository-organization) | [Lab 03: VLAN-to-VNI](#-lab-03-multi-site-vlan-to-vni-mapping) | [Troubleshooting](#-key-troubleshooting-lessons) |
| [Roadmap](#-future-lab-roadmap) | [Control vs Data Plane](#-control-plane-vs-data-plane) | [Segments and Gateways](#-segments-and-gateways) |

---

## 📌 Project Overview

This repository documents **three completed BGP EVPN-VXLAN experiments** on EVE-NG. Lab 01 is a single-site EVPN fabric. Labs 02 and 03 use the same **five Arista vEOS 4.29.2F switches** in a multi-site design; Lab 03 adds two VPCS endpoints to the working Lab 02 topology.

**Learning objectives:** OSPF underlay, BGP EVPN overlay, VXLAN VTEPs, distributed anycast gateways, symmetric IRB, Ethernet Segment multihoming, multi-site DCI troubleshooting, and Layer 2 VLAN-to-VNI mapping.

### 🖥️ Lab Environment

| Component | Specification |
|---|---|
| Network OS | Arista vEOS 4.29.2F |
| Virtualization | EVE-NG |
| Switches | 5 × vEOS, 2048 MB RAM each in the multi-site lab |
| Endpoints, Labs 01/02 | 2 × VPCS and 1 × Slax Linux |
| Endpoints, Lab 03 | 4 × VPCS and 1 × Slax Linux |
| Underlay | OSPF, /31 point-to-point links; DCI IPv4 eBGP |
| Overlay | BGP EVPN |
| Data plane | VXLAN, UDP 4789 |
| Existing tenant VRF | PROD (L3 VNI 50000) |
| New Lab 03 service | L2-only VNI 46000, no gateway required |

## 🧪 Completed Labs

| Lab | Architecture | Highlights | Status |
|---|---|---|---|
| [01 · Single-Site EVPN-VXLAN](01-Single-Site-EVPN-VXLAN/README.md) | AS 65000 spine-leaf | Dual RRs, three VTEPs, ESI multihoming, symmetric IRB | ✅ Complete |
| [02 · Multi-Site EVPN DCI](02-Multi-Site-EVPN-DCI/README.md) | AS 65001 ↔ AS 65002 | eBGP EVPN, BGWs, inter-site L2 extension and L3 routing | ✅ Complete |
| [03 · Multi-Site VLAN-to-VNI Mapping](03-Multi-Site-VLAN-to-VNI-Mapping/README.md) | AS 65001 ↔ AS 65002 | VLAN 460 ↔ VNI 46000 ↔ VLAN 1460; EVPN Type-2/3; verified L2 connectivity | ✅ Verified |

## 🌐 Network Architecture

The diagrams are **logical illustrations**, not full physical wiring diagrams. Dashed links indicate EVPN control-plane relationships where shown. Refer to each lab folder for detailed topology and configuration.

### 🏢 Lab 01: Single-Site EVPN-VXLAN

```mermaid
flowchart TB
    S1["Spine-1<br/>RR: 10.255.0.1"]
    S2["Spine-2<br/>RR: 10.255.0.2"]
    L1["Leaf-1<br/>VTEP: 10.255.1.11"]
    L2["Leaf-2<br/>VTEP: 10.255.1.12<br/>DF"]
    L3["Leaf-3<br/>VTEP: 10.255.1.13<br/>Non-DF"]
    H1["Host-1<br/>172.16.10.1/24<br/>VLAN 10"]
    H2["Host-2<br/>172.16.20.2/24<br/>VLAN 20"]
    SL["Slax Linux<br/>172.16.10.3/24<br/>VLAN 10"]
    S1 -.-> L1
    S1 -.-> L2
    S1 -.-> L3
    S2 -.-> L1
    S2 -.-> L2
    S2 -.-> L3
    L1 -->|Eth3| H1
    L2 -->|Eth3| H2
    L2 ==>|Po3 / ESI| SL
    L3 ==>|Po3 / ESI| SL
    classDef rr fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef leaf fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    class S1,S2 rr
    class L1,L2,L3 leaf
    class H1,H2,SL host
```

**Underlay:** OSPF Area 0, /31 links, MTU 9100. **Overlay:** iBGP EVPN AS 65000 with spine route reflectors. **ESI:** `0011:1111:1111:1111:1101`.

**DF note:** DF election controls designated forwarding of BUM traffic toward the Ethernet Segment. The Non-DF leaf is not necessarily standby for unicast forwarding.

### 🌍 Lab 02: Multi-Site EVPN DCI

```mermaid
flowchart LR
    subgraph SITE1["Site 1 | AS 65001"]
        S1["Site1-Spine<br/>EVPN RR"]
        L1["Site1-Leaf<br/>VTEP: 10.255.11.11"]
        B1["Site1-BGW<br/>VTEP: 10.255.11.12"]
        H1["Host-1<br/>172.16.10.1<br/>VLAN 10"]
        S1 ---|OSPF| L1
        S1 ---|OSPF| B1
        L1 --> H1
    end
    subgraph SITE2["Site 2 | AS 65002"]
        B2["Site2-BGW<br/>EVPN RR<br/>VTEP: 10.255.22.12"]
        L2["Site2-Leaf<br/>VTEP: 10.255.22.11"]
        H2["Host-2<br/>172.16.20.2<br/>VLAN 20"]
        SL["Slax Linux<br/>172.16.10.3<br/>VLAN 10"]
        B2 ---|OSPF| L2
        L2 --> H2
        L2 --> SL
    end
    B1 ==>|"DCI: eBGP EVPN + IPv4"| B2
    classDef rr fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef leaf fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bgw fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    class S1 rr
    class L1,L2 leaf
    class B1,B2 bgw
    class H1,H2,SL host
```

**DCI:** Site1-BGW Ethernet2 `10.99.0.0/31` ↔ Site2-BGW Ethernet1 `10.99.0.1/31`. IPv4 eBGP provides inter-site underlay reachability; EVPN eBGP exchanges overlay reachability. Both sites preserve remote leaf VTEP next-hop reachability.

### 🔄 Control Plane vs Data Plane

```mermaid
flowchart LR
    RR["BGP EVPN Route Reflectors"] -.->|"EVPN reachability"| V1["Source VTEP"]
    RR -.->|"EVPN reachability"| V2["Destination VTEP"]
    V1 ==>|"VXLAN / UDP 4789 over IP underlay"| V2
    classDef control fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef vtep fill:#dcfce7,stroke:#16a34a,color:#166534
    class RR control
    class V1,V2 vtep
```

- **Underlay:** Routes outer IP packets between VTEP addresses.
- **Control plane:** BGP EVPN distributes MAC/IP and other tenant reachability.
- **Data plane:** VXLAN encapsulates Layer 2 frames across the IP network.

## 🔁 Lab 03: Multi-Site VLAN-to-VNI Mapping

**Question:** Can two hosts on different local VLAN IDs communicate within the same Layer 2 broadcast domain across data centers?

**Result:** Yes, when both local VLANs map to the same L2 VNI and the EVPN/VXLAN service is correctly extended.

### Lab 03 Addressing and Mapping

| Parameter | Site 1 | Site 2 |
|---|---|---|
| AS | 65001 | 65002 |
| Leaf | Site1-Leaf | Site2-Leaf |
| VTEP | `10.255.11.11` | `10.255.22.11` |
| New endpoint | Host-3 | Host-4 |
| Access port | Ethernet2 | Ethernet2 |
| IP address | `172.16.30.101/24` | `172.16.30.201/24` |
| Local VLAN | **460** | **1460** |
| L2 VNI | **46000** | **46000** |
| Gateway | Not required | Not required |

### Lab 03: Logical Packet-Flow Diagram

```mermaid
flowchart LR
    subgraph DC1["Data Center 1 | AS 65001"]
        H3["Host-3<br/>172.16.30.101/24"] -->|"Untagged access frame<br/>Ethernet2"| L1["Site1-Leaf<br/>Local VLAN 460<br/>VTEP 10.255.11.11"]
    end
    subgraph DCI["IP Underlay / DCI"]
        VX["VXLAN Overlay<br/>L2 VNI 46000<br/>EVPN Type-2 / Type-3"]
    end
    subgraph DC2["Data Center 2 | AS 65002"]
        L2["Site2-Leaf<br/>Local VLAN 1460<br/>VTEP 10.255.22.11"] -->|"Untagged access frame<br/>Ethernet2"| H4["Host-4<br/>172.16.30.201/24"]
    end
    L1 ==>|"VLAN 460 → VNI 46000"| VX
    VX ==>|"VNI 46000 → VLAN 1460"| L2
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef leaf fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef overlay fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    class H3,H4 host
    class L1,L2 leaf
    class VX overlay
```

This diagram simplifies the multi-site transport. The working BGWs and DCI infrastructure from Lab 02 remain in place; it does **not** imply a dedicated direct cable between the leaves.

### What Happens to the Frame?

1. Host-3 sends an ARP broadcast for `172.16.30.201` within local VLAN 460.
2. Site1-Leaf associates local VLAN 460 with L2 VNI 46000.
3. VXLAN carries the inner Ethernet frame over the routed underlay/DCI. EVPN IMET information supports BUM flood membership.
4. Site2-Leaf decapsulates the VXLAN frame and maps VNI 46000 to its **local VLAN 1460**.
5. Host-4 receives the frame on its access port and replies. EVPN Type-2 MAC reachability enables subsequent unicast forwarding.

The overlay does **not** require the same 802.1Q VLAN number at both sites. It uses the common VNI to identify the Layer 2 service.

### Example VLAN-to-VNI Configuration

**Site1-Leaf:**

```eos
interface Vxlan1
   vxlan vlan 460 vni 46000

router bgp 65001
   vlan 460
      rd 10.255.1.11:46000
      route-target both 65000:46000
      redistribute learned
```

**Site2-Leaf:**

```eos
interface Vxlan1
   vxlan vlan 1460 vni 46000

router bgp 65002
   vlan 1460
      rd 10.255.2.11:46000
      route-target both 65000:46000
      redistribute learned
```

These are **illustrative service excerpts**, not full running-config exports. For all four VTEP service additions, host settings, and detailed verification, see [Lab 03 documentation](03-Multi-Site-VLAN-to-VNI-Mapping/README.md).

### Verified Lab 03 Results

| Verification | Observed evidence |
|---|---|
| Host-3 → Host-4 | Five successful replies, TTL 64 |
| Host-4 → Host-3 | Five successful replies, TTL 64 |
| EVPN Type-2 | Remote Host-4 MAC `0050.7966.680a` advertised with next hop `10.255.22.11` |
| EVPN Type-3 | IMET entries for the new service VNI 46000 |
| Site2-Leaf MAC table | VLAN **1460**: remote Host-3 MAC `0050.7966.6809` via **Vx1** |
| Site2-Leaf local MAC | VLAN **1460**: Host-4 MAC `0050.7966.680a` via **Et2** |

**Key proof:** The remote Site 1 MAC is learned under **Site 2's local VLAN 1460**, even though its source host belongs to **VLAN 460** at Site 1. TTL 64 is consistent with Layer 2 bridging; the MAC and EVPN evidence strengthen the conclusion.

### Why VXLAN Helps with VLAN Limitations

- An 802.1Q VLAN ID has **12 bits** (normally 1–4094 usable VLAN IDs).
- A VXLAN VNI has **24 bits**, supporting a much larger logical network identifier space.
- Local VLAN numbering can differ between VTEPs while mapping to one L2 overlay service.
- VXLAN **does not increase the VLAN limit on an individual switch**; it separates local VLAN IDs from the wider overlay identifier space.

### Lab 03 Media

![Animated VLAN-to-VNI forwarding flow](03-Multi-Site-VLAN-to-VNI-Mapping/assets/vlan-to-vni-flow.gif)

[Open the Lab 03 topology and configuration](03-Multi-Site-VLAN-to-VNI-Mapping/README.md).

*Visual in this file was generated with Microsoft Copilot.*

## 📖 EVPN Route Types

| Type | Name | Role |
|---|---|---|
| 1 | Ethernet Auto-Discovery | Aliasing and mass withdrawal |
| 2 | MAC/IP Advertisement | MAC reachability and optional MAC/IP binding |
| 3 | Inclusive Multicast Ethernet Tag (IMET) | BUM flood membership discovery |
| 4 | Ethernet Segment | Ethernet Segment discovery and DF election |
| 5 | IP Prefix | IP prefix advertisement |

### 🧩 Segments and Gateways

| Segment | Local VLAN(s) | VNI | Gateway / VRF |
|---|---|---|---|
| WEB-SERVERS | 10 | L2 VNI 10010 | `172.16.10.254/24` |
| APP-SERVERS | 20 | L2 VNI 10020 | `172.16.20.254/24` |
| PROD | N/A | L3 VNI 50000 | Tenant VRF PROD |
| LAB03-L2-EXTENSION | 460 (Site 1), 1460 (Site 2) | L2 VNI 46000 | None; L2-only |

**Anycast virtual MAC for routed services:** `00:1c:73:00:00:99`.

## 🔧 Verification Commands

### OSPF and DCI underlay

```eos
show ip ospf neighbor
show ip route ospf
show ip route
show ip bgp summary
```

### BGP EVPN

```eos
show bgp evpn summary
show bgp evpn
show bgp evpn route-type auto-discovery
show bgp evpn route-type mac-ip
show bgp evpn route-type imet
show bgp evpn route-type ethernet-segment
show bgp evpn route-type ip-prefix
```

### VXLAN and VTEPs

```eos
show vxlan vtep
show vxlan address-table
show interfaces Vxlan1
show vxlan config-sanity
show vxlan flood vtep
show mac address-table
```

### Multihoming and VRF

```eos
show port-channel summary
show lacp neighbor
show bgp evpn route-type ethernet-segment
show ip route vrf PROD
```

### Lab 03 checks

```eos
show vlan 460
show vlan 1460
show bgp evpn route-type mac-ip
show bgp evpn route-type imet
show mac address-table
show vxlan address-table
```

On Site1-Leaf, verify remote VTEP `10.255.22.11` is reachable; on Site2-Leaf, verify `10.255.11.11` is reachable. Use the appropriate per-device commands for each VLAN.

## 🛠️ Key Troubleshooting Lessons

1. **EVPN route visibility is not enough.** Remote VTEP next-hop addresses must also be reachable through the underlay.
2. **BGW behavior matters.** The Lab 02 design required `vxlan bridging vtep-to-vtep` for its VXLAN-to-VXLAN L2 forwarding path.
3. **Route reflectors distribute reachability; they do not replace the data plane.** Inspect both EVPN routes and VXLAN forwarding tables.
4. **Symmetric IRB is different from L2 stretching.** Lab 03 has no inter-VLAN routing and no additional L3 VNI.
5. **Match route targets for the same EVPN service.** Different route distinguishers identify separate advertisements; matching RTs enable import/export policy for the shared L2 service.

## 🗺️ Future Lab Roadmap

- [x] Single-site EVPN-VXLAN with multihoming and symmetric IRB
- [x] Multi-site EVPN DCI with inter-site L2 and L3 reachability
- [x] Multi-site VLAN-to-VNI mapping with different local VLAN IDs
- [ ] Capture and annotate VXLAN UDP/4789 packet headers in Wireshark
- [ ] Explore failure scenarios for VTEP reachability and BUM flooding
- [ ] Extend validation with additional EVPN route and forwarding checks

## 📚 Repository Organization

```text
VXLAN-EVPN-ARISTA/
├── 01-Single-Site-EVPN-VXLAN/
│   └── README.md
├── 02-Multi-Site-EVPN-DCI/
│   └── README.md
├── 03-Multi-Site-VLAN-to-VNI-Mapping/
│   ├── README.md
│   ├── configs/
│   ├── evidence/
│   └── assets/
└── README.md
```

> **Scope:** This repository is a learning and verification portfolio. Some device excerpts are illustrative; consult the individual lab notes for verified observations and configuration provenance.
