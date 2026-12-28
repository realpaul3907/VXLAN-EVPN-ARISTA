<div align="center">

# 🌐 Arista BGP EVPN-VXLAN Labs

### Enterprise Data Center Networking | EVE-NG | Arista vEOS

**Hands-on design, implementation, verification, and troubleshooting of modern Data Center Fabrics.**

![EVE-NG](https://img.shields.io/badge/Platform-EVE--NG-2563EB?style=for-the-badge)
![Arista](https://img.shields.io/badge/Network_OS-Arista_vEOS-16A34A?style=for-the-badge)
![EVPN](https://img.shields.io/badge/Control_Plane-BGP_EVPN-9333EA?style=for-the-badge)
![VXLAN](https://img.shields.io/badge/Data_Plane-VXLAN-EA580C?style=for-the-badge)

![Completed Labs](https://img.shields.io/badge/Completed_Labs-2-brightgreen?style=flat-square)
![Development](https://img.shields.io/badge/Project-Active_Development-blue?style=flat-square)

**[🏠 Overview](#-project-overview)** |
**[🧪 Labs](#-completed-labs)** |
**[🌐 Architecture](#-network-architecture)** |
**[📖 EVPN Routes](#-evpn-route-types)** |
**[🔧 Verification](#-verification-commands)** |
**[🚀 Roadmap](#-future-lab-roadmap)**

</div>

---

## 📌 Project Overview

This repository documents hands-on **BGP EVPN-VXLAN** lab deployments using **Arista vEOS** on **EVE-NG**.

The project explores the evolution from a single-site Spine-Leaf fabric to a multi-site Data Center Interconnect (DCI) architecture.

Each lab focuses on:

- Network architecture and design
- Underlay and overlay configuration
- BGP EVPN route advertisements
- VXLAN Layer 2 and Layer 3 services
- End-to-end connectivity verification
- Troubleshooting and operational lessons

### 🎯 Learning Objectives

- Build scalable Spine-Leaf architectures.
- Deploy OSPF underlay routing.
- Configure BGP EVPN Route Reflectors.
- Implement VXLAN Layer 2 and Layer 3 overlays.
- Deploy Distributed Anycast Gateways.
- Configure Symmetric Integrated Routing and Bridging (IRB).
- Implement EVPN Ethernet Segment Multihoming.
- Extend VXLAN networks across multiple data centers.
- Troubleshoot EVPN route advertisements and VTEP reachability.

---

## 🖥️ Lab Environment

| Component | Details |
|---|---|
| Virtualization Platform | EVE-NG |
| Network Operating System | Arista vEOS 4.29.2F |
| Virtual Switches | 5 |
| RAM per Switch | 2048 MB |
| End Hosts | 2 × VPCS |
| Linux Endpoint | Slax Linux |
| Underlay Protocol | OSPF |
| Overlay Protocol | BGP EVPN |
| VXLAN Encapsulation | UDP 4789 |
| Tenant VRF | PROD |

> The same five virtual switches are reused across the two lab architectures.

---

## 🧪 Completed Labs

| Lab | Architecture | Key Technologies | Status |
|---|---|---|---|
| [01 - Single-Site EVPN-VXLAN](./01-Single-Site-EVPN-VXLAN/README.md) | Spine-Leaf Fabric | OSPF, iBGP EVPN, VXLAN, ESI Multihoming, Symmetric IRB | ✅ Completed |
| [02 - Multi-Site EVPN DCI](./02-Multi-Site-EVPN-DCI/README.md) | Multi-Site Data Center Interconnect | eBGP EVPN, Border Gateways, L2 Stretch, L3 Routing | ✅ Completed |

---

## 🌐 Network Architecture

### 🏢 Lab 01: Single-Site EVPN-VXLAN

**Autonomous System:** `65000`

- 2 Spine Route Reflectors
- 3 VXLAN Leaf VTEPs
- OSPF Area 0 underlay
- iBGP EVPN overlay
- Distributed Anycast Gateway
- Symmetric IRB
- EVPN All-Active Multihoming

```mermaid
flowchart TB
    subgraph CONTROL["BGP EVPN Control Plane | AS 65000"]
        direction LR
        S1["Spine-1<br/>Lo0: 10.255.0.1<br/>Route Reflector"]
        S2["Spine-2<br/>Lo0: 10.255.0.2<br/>Route Reflector"]
    end

    subgraph FABRIC["VXLAN Fabric | Leaf VTEPs"]
        direction LR
        L1["Leaf-1<br/>VTEP: 10.255.1.11"]
        L2["Leaf-2<br/>VTEP: 10.255.1.12<br/>ESI DF"]
        L3["Leaf-3<br/>VTEP: 10.255.1.13<br/>ESI Non-DF"]
    end

    subgraph HOSTS["Connected Endpoints"]
        direction LR
        H1["Host-1<br/>172.16.10.1/24<br/>VLAN 10"]
        H2["Host-2<br/>172.16.20.2/24<br/>VLAN 20"]
        SLAX["Slax Linux<br/>172.16.10.3/24<br/>VLAN 10"]
    end

    S1 -.->|"iBGP EVPN"| L1
    S1 -.-> L2
    S1 -.-> L3

    S2 -.->|"iBGP EVPN"| L1
    S2 -.-> L2
    S2 -.-> L3

    L1 ---|"Eth3"| H1
    L2 ---|"Eth3"| H2

    L2 ===|"Po3 / ESI"| SLAX
    L3 ===|"Po3 / ESI"| SLAX

    classDef spine fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef leaf fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e

    class S1,S2 spine
    class L1,L2,L3 leaf
    class H1,H2,SLAX host
```

**Diagram legend**

- 🔵 Blue: BGP EVPN Route Reflectors
- 🟢 Green: VXLAN Leaf VTEPs
- 🟡 Yellow: Endpoints
- Dashed lines: Logical iBGP EVPN sessions
- Thick lines: Multihomed Ethernet Segment

The physical underlay uses OSPF over `/31` point-to-point links with MTU 9100.

**Multihoming ESI:** `0011:1111:1111:1111:1101`

> DF election determines BUM forwarding toward the Ethernet Segment. It does not make the Non-DF leaf a standby device for all unicast traffic.

📖 [View Lab 01 Documentation](./01-Single-Site-EVPN-VXLAN/README.md)

---

### 🌍 Lab 02: Multi-Site EVPN-VXLAN DCI

The second lab converts the original fabric into two independent data centers connected through an inter-AS DCI link.

**Site 1:** AS `65001`  
**Site 2:** AS `65002`

```mermaid
flowchart LR
    subgraph DC1["SITE 1 | AS 65001"]
        direction TB
        S1["Site1-Spine<br/>Route Reflector<br/>Lo0: 10.255.1.1"]
        B1["Site1-BGW<br/>Lo0: 10.255.1.12<br/>VTEP: 10.255.11.12"]
        L1["Site1-Leaf<br/>VTEP: 10.255.11.11"]
        H1["Host-1<br/>172.16.10.1/24<br/>VLAN 10"]

        S1 ---|"OSPF /31"| B1
        S1 ---|"OSPF /31"| L1
        L1 ---|"Eth3"| H1
    end

    subgraph DC2["SITE 2 | AS 65002"]
        direction TB
        B2["Site2-BGW<br/>Border Gateway + RR<br/>VTEP: 10.255.22.12"]
        L2["Site2-Leaf<br/>VTEP: 10.255.22.11"]
        H2["Host-2<br/>172.16.20.2/24<br/>VLAN 20"]
        SLAX["Slax Linux<br/>172.16.10.3/24<br/>VLAN 10"]

        B2 ---|"OSPF /31"| L2
        L2 ---|"Eth3"| H2
        L2 ---|"Eth4"| SLAX
    end

    B1 ===|"DCI /31<br/>eBGP EVPN + IPv4"| B2

    classDef spine fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef leaf fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bgw fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e

    class S1 spine
    class L1,L2 leaf
    class B1,B2 bgw
    class H1,H2,SLAX host
```

### DCI Details

| Parameter | Site 1 | Site 2 |
|---|---|---|
| BGP ASN | 65001 | 65002 |
| Border Gateway | Site1-BGW | Site2-BGW |
| DCI Interface | Ethernet2 | Ethernet1 |
| DCI IP | 10.99.0.0/31 | 10.99.0.1/31 |
| EVPN Peering | eBGP Multihop | eBGP Multihop |
| IPv4 Unicast | eBGP | eBGP |

### Key Implementations

- Independent OSPF underlay domains
- eBGP EVPN across DCI
- eBGP IPv4 underlay route exchange
- Remote VTEP loopback reachability
- Internal EVPN route propagation
- VXLAN bridging between VTEPs
- Layer 2 stretching across sites
- Symmetric IRB for inter-VLAN routing

📖 [View Lab 02 Documentation](./02-Multi-Site-EVPN-DCI/README.md)

---

## 🔄 BGP EVPN Control Plane vs VXLAN Data Plane

BGP EVPN and VXLAN perform different functions within the fabric.

```mermaid
flowchart TB
    subgraph CP["CONTROL PLANE | BGP EVPN"]
        direction LR
        RR["Spine Route Reflectors"]
        EVPN["EVPN Reachability Information<br/>Route Types 1, 2, 3, 4, 5"]

        RR --> EVPN
    end

    subgraph DP["DATA PLANE | VXLAN"]
        direction LR
        V1["Source VTEP"]
        VXLAN["VXLAN Encapsulation<br/>UDP 4789"]
        V2["Destination VTEP"]

        V1 --> VXLAN --> V2
    end

    EVPN -.->|"Reachability Information"| VXLAN

    classDef control fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef transport fill:#fef3c7,stroke:#d97706,color:#92400e

    class RR,EVPN control
    class V1,V2 data
    class VXLAN transport
```

| Plane | Technology | Function |
|---|---|---|
| Underlay | OSPF / IP Routing | Provides IP reachability between VTEPs |
| Control Plane | BGP EVPN | Advertises MAC, IP, prefix, and Ethernet Segment reachability |
| Data Plane | VXLAN | Encapsulates and transports tenant traffic |

---

## 📖 EVPN Route Types

BGP EVPN uses different route types to advertise Layer 2 and Layer 3 reachability information.

| Route Type | Name | Primary Purpose |
|---|---|---|
| **Type 1** | Ethernet Auto-Discovery | Aliasing and Mass Withdrawal |
| **Type 2** | MAC/IP Advertisement | MAC and IP Reachability |
| **Type 3** | Inclusive Multicast Ethernet Tag | BUM Traffic Discovery |
| **Type 4** | Ethernet Segment | DF Election |
| **Type 5** | IP Prefix | IP Prefix Advertisement |

### EVPN Route Verification

```bash
show bgp evpn summary
show bgp evpn
show bgp evpn route-type auto-discovery
show bgp evpn route-type mac-ip
show bgp evpn route-type imet
show bgp evpn route-type ethernet-segment
show bgp evpn route-type ip-prefix
```

---

## 🧩 VXLAN Segmentation

The labs use the following tenant segments.

| Segment | VLAN | VNI | Purpose |
|---|---|---|---|
| WEB-SERVERS | 10 | 10010 | Web Server Network |
| APP-SERVERS | 20 | 10020 | Application Network |
| PROD | L3 | 50000 | Tenant VRF Routing |

### Distributed Anycast Gateway

| VLAN | Gateway |
|---|---|
| VLAN 10 | 172.16.10.254/24 |
| VLAN 20 | 172.16.20.254/24 |

**Virtual Router MAC:** `00:1c:73:00:00:99`

---

## 🔧 Verification Commands

<details>
<summary><b>🔹 OSPF Underlay Verification</b></summary>

```bash
show ip ospf neighbor
show ip route ospf
show ip route
show interfaces
```

</details>

<details>
<summary><b>🔹 BGP EVPN Control Plane</b></summary>

```bash
show bgp evpn summary
show bgp evpn
show bgp evpn route-type mac-ip
show bgp evpn route-type ip-prefix
```

</details>

<details>
<summary><b>🔹 VXLAN Data Plane</b></summary>

```bash
show vxlan vtep
show vxlan address-table
show interfaces vxlan 1
show vxlan config-sanity
```

</details>

<details>
<summary><b>🔹 EVPN Multihoming</b></summary>

```bash
show bgp evpn route-type ethernet-segment
show bgp evpn route-type auto-discovery
show lacp neighbor
show port-channel summary
```

</details>

<details>
<summary><b>🔹 VRF and Layer 3 Routing</b></summary>

```bash
show vrf
show ip route vrf PROD
show bgp evpn route-type ip-prefix
show ip interface brief vrf PROD
```

</details>

---

## 🧠 Troubleshooting Lessons

### Lab 01: Single-Site Fabric

- Verify OSPF reachability before troubleshooting EVPN.
- Confirm BGP EVPN Route Reflector sessions.
- Validate VNI and Route Target mappings.
- Verify Ethernet Segment identifiers on multihomed leaves.
- Check DF election and EVPN route advertisements.

### Lab 02: Multi-Site DCI

- Verify remote VTEP loopback reachability.
- Confirm eBGP EVPN sessions between Border Gateways.
- Validate IPv4 unicast routing across DCI.
- Verify internal EVPN routes are advertised across AS boundaries.
- Check `vxlan bridging vtep-to-vtep` on Border Gateways.
- Validate L2 stretching and inter-VLAN routing independently.

---

## ✅ Connectivity Verification

The following tests were successfully completed during Lab 02.

| Test | Source | Destination | Result |
|---|---|---|---|
| L2 Stretch | Host-1 | Slax Linux `172.16.10.3` | ✅ Success |
| L3 Routing | Host-1 | Host-2 `172.16.20.2` | ✅ Success |

### Layer 2 VXLAN Stretch

```text
Source: Host-1 (172.16.10.1)
Destination: Slax Linux (172.16.10.3)

Result: Success
TTL: 64
L2 VNI: 10010
```

### Layer 3 Symmetric IRB

```text
Source: Host-1 (172.16.10.1)
Destination: Host-2 (172.16.20.2)

Result: Success
TTL: 62
L3 VNI: 50000
```

---

## 🚀 Future Lab Roadmap

| Lab | Topic | Status |
|---|---|---|
| 03 | EVPN Multihoming Failure Recovery | 🔜 Planned |
| 04 | EVPN Route Type 5 Deep Dive | 🔜 Planned |
| 05 | Route Target Troubleshooting | 🔜 Planned |
| 06 | VXLAN MTU and Fragmentation | 🔜 Planned |
| 07 | EVPN Control-Plane Troubleshooting | 🔜 Planned |
| 08 | Multi-Site DCI Resiliency | 🔜 Planned |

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

---

## 👨‍💻 Author

**GitHub:** [realpaul3907](https://github.com/realpaul3907)

### Focus Areas

- Data Center Networking
- BGP EVPN-VXLAN
- Arista EOS
- Network Virtualization
- Network Troubleshooting

---

<div align="center">

### ⭐ Building Practical Data Center Networking Skills

**From Single-Site Spine-Leaf Fabrics to Multi-Site EVPN-VXLAN Architectures**

[⬆️ Back to Top](#-arista-bgp-evpn-vxlan-labs)

</div>