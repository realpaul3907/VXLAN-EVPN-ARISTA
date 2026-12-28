<div align="center">

# 🌐 Arista BGP EVPN-VXLAN Labs

### Enterprise Data Center Networking | EVE-NG | Arista vEOS

**A hands-on journey through modern Data Center Fabric technologies.**

![Platform](https://img.shields.io/badge/Platform-EVE--NG-blue?style=for-the-badge)
![Network OS](https://img.shields.io/badge/Network_OS-Arista_vEOS-green?style=for-the-badge)
![BGP](https://img.shields.io/badge/Overlay-BGP_EVPN-purple?style=for-the-badge)
![VXLAN](https://img.shields.io/badge/Data_Plane-VXLAN-orange?style=for-the-badge)

![Labs](https://img.shields.io/badge/Completed_Labs-2-brightgreen?style=flat-square)
![Status](https://img.shields.io/badge/Project-Active_Development-blue?style=flat-square)

---

**[🏠 Overview](#-project-overview)** •
**[🧪 Labs](#-completed-labs)** •
**[🌐 Architecture](#-architecture-overview)** •
**[📖 EVPN Routes](#-evpn-route-types)** •
**[🔧 Verification](#-verification-commands)** •
**[🚀 Roadmap](#-future-lab-roadmap)**

</div>

---

## 📌 Project Overview

This repository documents hands-on **BGP EVPN-VXLAN** lab deployments using **Arista vEOS** running on **EVE-NG**.

The objective is to design, configure, verify, and troubleshoot modern data center networks using real-world networking concepts.

### 🎯 Learning Objectives

- Build scalable Spine-Leaf architectures.
- Deploy OSPF underlay routing.
- Configure BGP EVPN overlay control planes.
- Implement VXLAN Layer 2 and Layer 3 overlays.
- Deploy Distributed Anycast Gateways.
- Configure Symmetric Integrated Routing and Bridging (IRB).
- Implement EVPN Ethernet Segment Multihoming.
- Extend VXLAN fabrics across multiple data centers.
- Troubleshoot BGP EVPN route advertisements and VTEP reachability.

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
| Encapsulation | VXLAN UDP 4789 |
| Tenant VRF | PROD |

---

### Single-Site EVPN-VXLAN Architecture

```mermaid
flowchart TB

    subgraph CONTROL["BGP EVPN Control Plane | AS 65000"]
        direction LR
        S1["Spine-1<br/>Route Reflector"]
        S2["Spine-2<br/>Route Reflector"]
    end

    subgraph FABRIC["VXLAN Fabric"]
        direction LR
        L1["Leaf-1<br/>VTEP: 10.255.1.11"]
        L2["Leaf-2<br/>VTEP: 10.255.1.12"]
        L3["Leaf-3<br/>VTEP: 10.255.1.13"]
    end

    subgraph HOSTS["Connected Endpoints"]
        direction LR
        H1["Host-1<br/>VLAN 10"]
        H2["Host-2<br/>VLAN 20"]
        SLAX["Slax Linux<br/>VLAN 10"]
    end

    S1 -.->|"iBGP EVPN"| L1
    S1 -.-> L2
    S1 -.-> L3

    S2 -.->|"iBGP EVPN"| L1
    S2 -.-> L2
    S2 -.-> L3

    L1 --- H1
    L2 --- H2
    L2 ===|"ESI Multihoming"| SLAX
    L3 ===|"ESI Multihoming"| SLAX

    classDef spine fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef leaf fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e

    class S1,S2 spine
    class L1,L2,L3 leaf
    class H1,H2,SLAX host
```
### BGP EVPN Control Plane vs VXLAN Data Plane

```mermaid
flowchart TB

    subgraph CP["CONTROL PLANE | BGP EVPN"]
        direction LR
        RR["Spine Route Reflectors"]
        EVPN["EVPN Route Exchange<br/>Types 1, 2, 3, 4, 5"]

        RR --> EVPN
    end

    subgraph DP["DATA PLANE | VXLAN"]
        direction LR
        V1["Leaf-1 VTEP"]
        VXLAN["VXLAN Encapsulation<br/>UDP 4789"]
        V2["Leaf-2 / Leaf-3 VTEPs"]

        V1 --> VXLAN --> V2
    end

    EVPN -.->|"Provides Remote Reachability"| VXLAN

    classDef control fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef transport fill:#fef3c7,stroke:#d97706,color:#92400e

    class RR,EVPN control
    class V1,V2 data
    class VXLAN transport
```
### Multi-Site EVPN DCI Architecture

```mermaid
flowchart LR

    subgraph DC1["DATA CENTER 1 | AS 65001"]
        direction TB
        H1["Host-1<br/>172.16.10.1"]
        L1["Site1-Leaf<br/>VTEP: 10.255.11.11"]
        B1["Site1-BGW<br/>VTEP: 10.255.11.12"]

        H1 ---|"VLAN 10"| L1
        L1 ---|"OSPF Underlay"| B1
    end

    subgraph DC2["DATA CENTER 2 | AS 65002"]
        direction TB
        B2["Site2-BGW<br/>VTEP: 10.255.22.12"]
        L2["Site2-Leaf<br/>VTEP: 10.255.22.11"]
        H2["Host-2<br/>172.16.20.2"]
        SLAX["Slax Linux<br/>172.16.10.3"]

        B2 ---|"OSPF Underlay"| L2
        L2 ---|"VLAN 20"| H2
        L2 ---|"VLAN 10"| SLAX
    end

    B1 ===|"DCI<br/>eBGP EVPN + IPv4"| B2

    classDef leaf fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bgw fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e

    class L1,L2 leaf
    class B1,B2 bgw
    class H1,H2,SLAX host
```

## 🧪 Completed Labs

| Lab | Architecture | Technologies | Status |
|---|---|---|---|
| [01 - Single-Site EVPN-VXLAN](./01-Single-Site-EVPN-VXLAN/) | Spine-Leaf Fabric | OSPF, iBGP EVPN, VXLAN, ESI Multihoming, Symmetric IRB | ✅ Completed |
| [02 - Multi-Site EVPN DCI](./02-Multi-Site-EVPN-DCI/) | Multi-Site Data Center Interconnect | eBGP EVPN, Border Gateways, L2 Stretch, L3 Routing | ✅ Completed |

###