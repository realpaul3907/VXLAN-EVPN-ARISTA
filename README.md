<div align="center">

# 🌐 Arista BGP EVPN-VXLAN Labs

**Enterprise Data Center Networking | EVE-NG | Arista vEOS**

Hands-on design, configuration, verification, and troubleshooting of EVPN-VXLAN fabrics.

![EVE-NG](https://img.shields.io/badge/Platform-EVE--NG-2563EB?style=for-the-badge)
![Arista](https://img.shields.io/badge/Network_OS-Arista_vEOS-16A34A?style=for-the-badge)
![EVPN](https://img.shields.io/badge/Control_Plane-BGP_EVPN-9333EA?style=for-the-badge)
![VXLAN](https://img.shields.io/badge/Data_Plane-VXLAN-EA580C?style=for-the-badge)

![Labs](https://img.shields.io/badge/Completed_Labs-2-brightgreen)

[Overview](#-project-overview) · [Labs](#-completed-labs) · [Architecture](#-network-architecture) · [EVPN Routes](#-evpn-route-types) · [Verification](#-verification-commands) · [Roadmap](#-future-lab-roadmap)

</div>

---

## 📌 Project Overview

This repository documents two completed BGP EVPN-VXLAN lab designs on **EVE-NG**, using **five Arista vEOS 4.29.2F switches**, two VPCS hosts, and one Slax Linux endpoint. The same virtual switches are repurposed between labs.

**Learning objectives:** OSPF underlay, BGP EVPN overlay, VXLAN VTEPs, distributed anycast gateways, symmetric IRB, Ethernet Segment multihoming, and multi-site DCI troubleshooting.

### 🖥️ Lab Environment

| Component | Specification |
|---|---|
| Network OS | Arista vEOS 4.29.2F |
| Virtualization | EVE-NG |
| Switches | 5 × vEOS, 2048 MB RAM each |
| Endpoints | 2 × VPCS, 1 × Slax Linux |
| Underlay | OSPF, /31 point-to-point links |
| Overlay | BGP EVPN |
| Data plane | VXLAN, UDP 4789 |
| Tenant VRF | PROD |

---

## 🧪 Completed Labs

| Lab | Architecture | Highlights | Status |
|---|---|---|---|
| [01 · Single-Site EVPN-VXLAN](01-Single-Site-EVPN-VXLAN/README.md) | AS 65000 Spine-Leaf | Dual RRs, three VTEPs, ESI multihoming, symmetric IRB | ✅ Complete |
| [02 · Multi-Site EVPN DCI](02-Multi-Site-EVPN-DCI/README.md) | AS 65001 ↔ AS 65002 | eBGP EVPN, BGWs, inter-site L2 stretch and L3 routing | ✅ Complete |
| [03 · Multi-Site VLAN-to-VNI Mapping](03-Multi-Site-VLAN-to-VNI-Mapping/README.md) | AS 65001 ↔ AS 65002 | VLAN 460 ↔ VNI 46000 ↔ VLAN 1460, EVPN Type-2/Type-3, Layer 2 extension | ✅ Verified |

---

## 🌐 Network Architecture

The diagrams below are **logical overviews**. For detailed interface-level physical topologies, see each lab README. Dashed links indicate logical EVPN control-plane sessions, not physical cables.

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

**Underlay:** OSPF Area 0, /31 links, MTU 9100. **Overlay:** iBGP EVPN AS 65000, spines as route reflectors. **ESI:** `0011:1111:1111:1111:1101`.

> **DF note:** DF election controls designated forwarding of BUM traffic toward the Ethernet Segment. The Non-DF leaf is not necessarily standby for unicast forwarding.

### 🌍 Lab 02: Multi-Site EVPN DCI

```mermaid
flowchart LR
    subgraph SITE1["Site 1 - AS 65001"]
        S1["Site1-Spine<br/>EVPN RR"]
        L1["Site1-Leaf<br/>VTEP: 10.255.11.11"]
        B1["Site1-BGW<br/>VTEP: 10.255.11.12"]
        H1["Host-1<br/>172.16.10.1<br/>VLAN 10"]
        S1 ---|OSPF| L1
        S1 ---|OSPF| B1
        L1 --> H1
    end
    subgraph SITE2["Site 2 - AS 65002"]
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
### 🌐 Lab 03: Multi-Site VLAN-to-VNI Mapping

This experiment demonstrates Layer 2 extension across
two data centers using different local VLAN IDs.

**Site 1 (AS 65001)**
- VLAN: 460
- VNI: 46000
- Host-3: 172.16.30.101/24

**Site 2 (AS 65002)**
- VLAN: 1460
- VNI: 46000
- Host-4: 172.16.30.201/24

### Verification Results

✅ Bidirectional ICMP connectivity  
✅ EVPN Type-2 MAC advertisements  
✅ EVPN Type-3 IMET advertisements  
✅ Remote MAC learning through VXLAN  
✅ Layer 2 connectivity without inter-VLAN routing  

### Key Learning

Different local VLAN IDs can participate in the same
Layer 2 VXLAN service when mapped to a common VNI.

VXLAN uses a 24-bit VNI, providing a larger overlay
identifier space than traditional 12-bit VLAN IDs.

This does not increase the VLAN limit of an individual switch.

📚 [View Complete Lab 03 Documentation](03-Multi-Site-VLAN-to-VNI-Mapping/README.md)

**DCI:** Site1-BGW Ethernet2 `10.99.0.0/31` ↔ Site2-BGW Ethernet1 `10.99.0.1/31`. The directly connected IPv4 eBGP session and loopback-based multihop EVPN session serve different purposes. The OSPF links shown are underlay paths; VXLAN is an overlay between VTEPs.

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

- **Underlay:** Routes IP packets between VTEP addresses.
- **Control plane:** BGP EVPN distributes tenant reachability information.
- **Data plane:** VXLAN encapsulates tenant traffic between VTEPs.

---

## 📖 EVPN Route Types

| Type | Name | Role |
|---|---|---|
| 1 | Ethernet Auto-Discovery | Aliasing and mass withdrawal |
| 2 | MAC/IP Advertisement | MAC and IP reachability |
| 3 | Inclusive Multicast Ethernet Tag | BUM membership discovery |
| 4 | Ethernet Segment | ES discovery and DF election |
| 5 | IP Prefix | IP prefix advertisement |

### 🧩 Segments and Gateways

| Segment | VLAN | VNI | Gateway / VRF |
|---|---|---|---|
| WEB-SERVERS | 10 | 10010 | 172.16.10.254/24 |
| APP-SERVERS | 20 | 10020 | 172.16.20.254/24 |
| PROD | L3 | 50000 | Tenant VRF |

**Anycast virtual MAC:** `00:1c:73:00:00:99`.

---

## 🔧 Verification Commands

<details>
<summary><b>OSPF underlay</b></summary>

```text
show ip ospf neighbor
show ip route ospf
show ip route
```

</details>

<details>
<summary><b>BGP EVPN routes</b></summary>

```text
show bgp evpn summary
show bgp evpn
show bgp evpn route-type auto-discovery
show bgp evpn route-type mac-ip
show bgp evpn route-type imet
show bgp evpn route-type ethernet-segment
show bgp evpn route-type ip-prefix
```

</details>

<details>
<summary><b>VXLAN and VTEPs</b></summary>

```text
show vxlan vtep
show vxlan address-table
show interfaces vxlan 1
show vxlan config-sanity
```

</details>

<details>
<summary><b>Multihoming and VRF</b></summary>

```text
show port-channel summary
show lacp neighbor
show bgp evpn route-type ethernet-segment
show ip route vrf PROD
```

</details>

---

## ✅ Verified Lab 02 Connectivity

| Source | Destination | Observation | Interpretation |
|---|---|---|---|
| Host-1 `172.16.10.1` | Slax `172.16.10.3` | Ping succeeds, TTL 64 | L2 stretch, VNI 10010 |
| Host-1 `172.16.10.1` | Host-2 `172.16.20.2` | Ping succeeds, TTL 62 | Symmetric IRB, L3 VNI 50000 |

These are observations from the completed lab, not synthetic test output.

---

## 🔍 Multi-Site EVPN-VXLAN DCI: Troubleshooting Lessons

During Lab 02, the eBGP EVPN sessions between the Border Gateways were established, but remote endpoint connectivity was initially unsuccessful.

The troubleshooting process identified two critical issues affecting the underlay and VXLAN data plane.

### Issue 1: Remote VTEP Next-Hop Unreachable

The EVPN routes retained their originating leaf VTEP addresses because `next-hop-unchanged` was configured on the Border Gateways.

However, Site 1 and Site 2 operated independent OSPF underlay domains.

The remote VTEP `/32` loopbacks were initially unreachable.

**Resolution:**

- Advertised the leaf VTEP `/32` loopbacks through DCI IPv4 eBGP.
- Redistributed the relevant BGP routes into each site's OSPF underlay.
- Verified remote VTEP reachability and EVPN next-hop resolution.

| Site | Required Remote VTEP |
|---|---|
| Site 1 | `10.255.22.11/32` |
| Site 2 | `10.255.11.11/32` |

**Result:** Remote EVPN next hops became reachable, allowing inter-site Layer 3 forwarding.

### Issue 2: VXLAN-to-VXLAN Bridging

After Layer 3 connectivity was restored, stretched VLAN 10 traffic still failed across the DCI.

The Border Gateways required VXLAN-to-VXLAN Layer 2 bridging.

**Resolution:**

Enabled the following on both Border Gateways:

```eos
interface Vxlan1
   vxlan bridging vtep-to-vtep
```

**Result:** Layer 2 traffic could traverse the DCI using VNI 10010.

### ✅ Verified Connectivity

| Source | Destination | Result | Technology |
|---|---|---|---|
| Host-1 | Slax Linux `172.16.10.3` | ✅ Success, TTL 64 | L2 VXLAN Stretch |
| Host-1 | Host-2 `172.16.20.2` | ✅ Success, TTL 62 | Symmetric IRB |

> **Key Takeaway:** Established BGP EVPN sessions do not guarantee successful VXLAN forwarding. EVPN route advertisements, underlay next-hop reachability, and VXLAN data-plane forwarding must be verified independently.

**Note:** The current working lab does not require `bgp redistribute-internal` for normal iBGP-to-eBGP EVPN route advertisement.

📖 [Detailed Lab 02 Documentation](02-Multi-Site-EVPN-DCI/README.md)


---

## 🚀 Future Lab Roadmap

| Lab | Focus | Status |
|---|---|---|
| 03 | EVPN multihoming failure recovery | Planned |
| 04 | EVPN Type-5 deep dive | Planned |
| 05 | Route Target troubleshooting | Planned |
| 06 | VXLAN MTU and fragmentation | Planned |
| 07 | EVPN control-plane troubleshooting | Planned |
| 08 | Multi-site DCI resiliency | Planned |

---

## 📚 Repository Structure

```text
VXLAN-EVPN-ARISTA/
├── README.md
├── 01-Single-Site-EVPN-VXLAN/
│   └── README.md
└── 02-Multi-Site-EVPN-DCI/
    └── README.md
```

## 👨‍💻 Author

[realpaul3907 on GitHub](https://github.com/realpaul3907)

---

<div align="center">

**⭐ From single-site Spine-Leaf fabrics to multi-site EVPN-VXLAN DCI**

</div>
