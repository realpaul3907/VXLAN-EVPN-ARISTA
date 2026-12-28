# BGP EVPN-VXLAN Study & Lab Summary (Arista vEOS)

## 1. Lab Topology & Addressing (`AS 65000`)
* **Platform:** EVE-NG | 5x Arista vEOS (`4.29.2F`, `2048 MB` RAM each) + 2x VPCS + 1x Slax Linux
* **Underlay:** OSPF Area `0.0.0.0` | `/31` P2P links | `MTU 9100` (absorbs 50B VXLAN overhead)
* **Control Plane:** iBGP EVPN (`AS 65000`) | Spines act as Route Reflectors (`no bgp default ipv4-unicast`)
* **Data Plane:** VXLAN (`UDP 4789`, `interface Vxlan1`)

| Node | Role | Loopback0 (RID) | Loopback1 (VTEP) | Mgmt IP | Attached Endpoints |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Spine-1** | Route Reflector | `10.255.0.1/32` | — | `192.168.100.21` | Underlay Spine |
| **Spine-2** | Route Reflector | `10.255.0.2/32` | — | `192.168.100.22` | Underlay Spine |
| **Leaf-1** | Single-Homed VTEP | `10.255.0.11/32` | `10.255.1.11/32` | `192.168.100.23` | `Host-1` (`Eth3`, VLAN 10: `172.16.10.1/24`) |
| **Leaf-2** | Multihomed VTEP (DF) | `10.255.0.12/32` | `10.255.1.12/32` | `192.168.100.24` | `Host-2` (`Eth3`, VLAN 20: `172.16.20.2/24`)<br>`Linux` (`Eth4` / `Po3`, ESI-1) |
| **Leaf-3** | Multihomed VTEP (NDF) | `10.255.0.13/32` | `10.255.1.13/32` | `192.168.100.25` | `Linux` (`Eth3` / `Po3`, ESI-1: `172.16.10.3/24`)<br>`Lo99` (`vrf PROD`: `10.99.99.1/24`) |

---

## 2. Segment & VRF Mapping
* **VLAN 10 (`WEB-SERVERS`):** L2 VNI `10010` | RD `<RID>:10010` | RT `65000:10010` | Anycast GW `172.16.10.254/24`
* **VLAN 20 (`APP-SERVERS`):** L2 VNI `10020` | RD `<RID>:10020` | RT `65000:10020` | Anycast GW `172.16.20.254/24`
* **Tenant `vrf PROD`:** L3 VNI `50000` | RD `<RID>:50000` | RT `65000:50000` | Virtual MAC `00:1c:73:00:00:99`

## Network Topology

```mermaid
flowchart TB

    subgraph FABRIC["Single-Site EVPN-VXLAN Fabric | AS 65000"]
        direction TB

        subgraph SPINES["Spine Layer | iBGP EVPN Route Reflectors"]
            direction LR
            S1["Spine-1<br/>Lo0: 10.255.0.1<br/>BGP RR"]
            S2["Spine-2<br/>Lo0: 10.255.0.2<br/>BGP RR"]
        end

        subgraph LEAVES["Leaf Layer | VXLAN VTEPs"]
            direction LR
            L1["Leaf-1<br/>Lo0: 10.255.0.11<br/>VTEP: 10.255.1.11"]
            L2["Leaf-2<br/>Lo0: 10.255.0.12<br/>VTEP: 10.255.1.12<br/>ESI DF"]
            L3["Leaf-3<br/>Lo0: 10.255.0.13<br/>VTEP: 10.255.1.13<br/>ESI Non-DF"]
        end

        S1 ---|"OSPF /31"| L1
        S1 ---|"OSPF /31"| L2
        S1 ---|"OSPF /31"| L3

        S2 ---|"OSPF /31"| L1
        S2 ---|"OSPF /31"| L2
        S2 ---|"OSPF /31"| L3
    end

    subgraph ENDPOINTS["Connected Endpoints"]
        direction LR
        H1["Host-1<br/>172.16.10.1/24<br/>VLAN 10"]
        H2["Host-2<br/>172.16.20.2/24<br/>VLAN 20"]
        SLAX["Slax Linux<br/>bond0: 172.16.10.3/24<br/>VLAN 10"]
    end

    L1 ---|"Ethernet3"| H1
    L2 ---|"Ethernet3"| H2

    L2 ===|"Port-Channel3<br/>ESI Multihoming"| SLAX
    L3 ===|"Port-Channel3<br/>ESI Multihoming"| SLAX

    classDef spine fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef leaf fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e

    class S1,S2 spine
    class L1,L2,L3 leaf
    class H1,H2,SLAX host
```
---

## 3. Core Concepts Mastered

### A. Underlay vs. Overlay & Packet Pipeline
1. **Control Plane (BGP EVPN):** Pre-populates MAC/IP-to-VTEP mappings before traffic flows.
2. **Data Plane (VXLAN):** Wraps L2 Ethernet frames in UDP/4789 with the deterministic `VLAN -> VNI` mapping.
3. **Underlay (OSPF ECMP):** Routes outer VTEP-to-VTEP IP packets across Spine links without knowing tenant VLANs/IPs.

### B. Peer-Linkless Active-Active Multihoming (Replacing MLAG/vPC)
* **Shared ESI (`0011:1111:1111:1111:1101`) & LACP System-ID (`0011.1111.1101`):** Makes `Leaf-2` and `Leaf-3` appear as a single switch to the dual-homed server without a physical peer-link.
* **Designated Forwarder (DF) Election:** `Leaf-2` (`10.255.1.12`) won `modulus` election for `VNI 10010` and forwards BUM traffic down `Po3`; `Leaf-3` (`Non-DF`) blocks BUM frames to prevent duplicates while forwarding unicast active-active.
* **Aliasing:** Combining a single Type-2 MAC route with Type-1 Ethernet A-D routes lets `Leaf-1` load-balance flows across both `10.255.1.12` and `10.255.1.13` (`maximum-paths 4 ecmp 4`).
* **Mass Withdrawal:** Link failure on `Leaf-3` withdraws one Type-1 Per-ES route, failing over all MACs on that ESI instantaneously.

### C. Distributed Anycast Gateway & Symmetric IRB
* **`ip address virtual` + `ip virtual-router mac-address`:** Enables first-hop routing on every Leaf without IP conflicts or EVPN GARP flooding.
* **Tenant VRF Isolation (`vrf PROD`):** Keeps overlay routing separate from `vrf default` (underlay OSPF/BGP).
* **Symmetric IRB (`L3 VNI 50000`):** Ingress Leaf routes `VLAN 10 -> VNI 50000` (using egress Leaf's `router-mac`); Egress Leaf routes `VNI 50000 -> VLAN 20`.

---

## 4. The 5 BGP EVPN Route Types

| Type | Name | Function | Trigger |
| :--- | :--- | :--- | :--- |
| **Type-1** | Ethernet Auto-Discovery (A-D) | **Aliasing** (Per-EVI) & **Mass Withdrawal** (Per-ES) | Multihomed `Po` with ESI comes `UP` |
| **Type-2** | MAC / IP Advertisement | Advertises host MACs & `/32` IPs (`redistribute learned`) | Host sends ARP/traffic on local port |
| **Type-3** | Inclusive Multicast (IMET) | Builds VXLAN BUM flood list per VNI | VLAN mapped to VNI in `Vxlan1` + BGP |
| **Type-4** | Ethernet Segment (ES) | Discovers ESI peers (`RT 11:11:11:11:11:01`) & runs DF election | `evpn ethernet-segment` active on `Po` |
| **Type-5** | IP Prefix Route | Advertises entire IP subnets (`/24`, `0.0.0.0/0`) across VRFs | Connected/external routes in L3 VRF |

---

## 5. Essential Arista EOS CLI Commands
```eos
show ip ospf neighbor                           # Verify underlay adjacencies
show bgp evpn summary                           # Verify EVPN peering to Spines
show bgp evpn route-type auto-discovery         # Inspect Type-1 (Aliasing / Mass Withdrawal)
show bgp evpn route-type mac-ip                 # Inspect Type-2 (Host MACs & /32 IPs)
show bgp evpn route-type imet                   # Inspect Type-3 (VXLAN flood list)
show bgp evpn route-type ethernet-segment       # Inspect Type-4 (ESI peers)
show bgp evpn route-type ip-prefix ipv4         # Inspect Type-5 (L3 VRF subnets)
show bgp evpn instance                          # Verify DF vs. Non-DF election winner
show vxlan address-table                        # Verify hardware VTEP & ECMP next-hops
show ip route vrf PROD                          # Verify L3 VNI 50000 & router-mac routes
```

---

## 6. Complete Device Configurations

### Spine-1 (`192.168.100.21`)
```eos
hostname Spine-1
username admin privilege 15 secret 123
service routing protocols model multi-agent
!
interface Loopback0
 ip address 10.255.0.1/32
 ip ospf area 0.0.0.0
!
interface Ethernet1
 description To-Leaf-1
 no switchport
 mtu 9100
 ip address 10.0.1.0/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet2
 description To-Leaf-2
 no switchport
 mtu 9100
 ip address 10.0.1.2/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet3
 description To-Leaf-3
 no switchport
 mtu 9100
 ip address 10.0.1.4/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Management1
 ip address 192.168.100.21/24
!
management ssh
 authentication mode password
!
ip routing
!
router ospf 1
 router-id 10.255.0.1
!
router bgp 65000
 router-id 10.255.0.1
 no bgp default ipv4-unicast
 neighbor LEAVES peer group
 neighbor LEAVES remote-as 65000
 neighbor LEAVES update-source Loopback0
 neighbor LEAVES route-reflector-client
 neighbor LEAVES send-community extended
 neighbor 10.255.0.11 peer group LEAVES
 neighbor 10.255.0.12 peer group LEAVES
 neighbor 10.255.0.13 peer group LEAVES
 !
 address-family evpn
  neighbor LEAVES activate
```

### Spine-2 (`192.168.100.22`)
```eos
hostname Spine-2
username admin privilege 15 secret 123
service routing protocols model multi-agent
!
interface Loopback0
 ip address 10.255.0.2/32
 ip ospf area 0.0.0.0
!
interface Ethernet1
 description To-Leaf-1
 no switchport
 mtu 9100
 ip address 10.0.2.0/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet2
 description To-Leaf-2
 no switchport
 mtu 9100
 ip address 10.0.2.2/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet3
 description To-Leaf-3
 no switchport
 mtu 9100
 ip address 10.0.2.4/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Management1
 ip address 192.168.100.22/24
!
management ssh
 authentication mode password
!
ip routing
!
router ospf 1
 router-id 10.255.0.2
!
router bgp 65000
 router-id 10.255.0.2
 no bgp default ipv4-unicast
 neighbor LEAVES peer group
 neighbor LEAVES remote-as 65000
 neighbor LEAVES update-source Loopback0
 neighbor LEAVES route-reflector-client
 neighbor LEAVES send-community extended
 neighbor 10.255.0.11 peer group LEAVES
 neighbor 10.255.0.12 peer group LEAVES
 neighbor 10.255.0.13 peer group LEAVES
 !
 address-family evpn
  neighbor LEAVES activate
```

### Leaf-1 (`192.168.100.23`)
```eos
hostname Leaf-1
username admin privilege 15 secret 123
service routing protocols model multi-agent
!
vrf instance PROD
!
ip routing
ip routing vrf PROD
ip virtual-router mac-address 00:1c:73:00:00:99
!
vlan 10
 name WEB-SERVERS
vlan 20
 name APP-SERVERS
!
interface Loopback0
 ip address 10.255.0.11/32
 ip ospf area 0.0.0.0
!
interface Loopback1
 ip address 10.255.1.11/32
 ip ospf area 0.0.0.0
!
interface Ethernet1
 description To-Spine-1
 no switchport
 mtu 9100
 ip address 10.0.1.1/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet2
 description To-Spine-2
 no switchport
 mtu 9100
 ip address 10.0.2.1/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet3
 description To-Host-1
 switchport access vlan 10
!
interface Management1
 ip address 192.168.100.23/24
!
management ssh
 authentication mode password
!
interface Vlan10
 vrf PROD
 ip address virtual 172.16.10.254/24
!
interface Vlan20
 vrf PROD
 ip address virtual 172.16.20.254/24
!
interface Vxlan1
 vxlan source-interface Loopback1
 vxlan udp-port 4789
 vxlan vlan 10 vni 10010
 vxlan vlan 20 vni 10020
 vxlan vrf PROD vni 50000
!
router ospf 1
 router-id 10.255.0.11
!
router bgp 65000
 router-id 10.255.0.11
 no bgp default ipv4-unicast
 maximum-paths 4 ecmp 4
 neighbor SPINES peer group
 neighbor SPINES remote-as 65000
 neighbor SPINES update-source Loopback0
 neighbor SPINES send-community extended
 neighbor 10.255.0.1 peer group SPINES
 neighbor 10.255.0.2 peer group SPINES
 !
 vlan 10
  rd 10.255.0.11:10010
  route-target both 65000:10010
  redistribute learned
 !
 vlan 20
  rd 10.255.0.11:10020
  route-target both 65000:10020
  redistribute learned
 !
 address-family evpn
  neighbor SPINES activate
 !
 vrf PROD
  rd 10.255.0.11:50000
  route-target import evpn 65000:50000
  route-target export evpn 65000:50000
  redistribute connected
```

### Leaf-2 (`192.168.100.24`)
```eos
hostname Leaf-2
username admin privilege 15 secret 123
service routing protocols model multi-agent
!
vrf instance PROD
!
ip routing
ip routing vrf PROD
ip virtual-router mac-address 00:1c:73:00:00:99
!
vlan 10
 name WEB-SERVERS
vlan 20
 name APP-SERVERS
!
interface Loopback0
ip address 10.255.0.12/32
ip ospf area 0.0.0.0
!
interface Loopback1
ip address 10.255.1.12/32
ip ospf area 0.0.0.0
!
interface Ethernet1
description To-Spine-1
no switchport
mtu 9100
ip address 10.0.1.3/31
ip ospf network point-to-point
ip ospf area 0.0.0.0
!
interface Ethernet2
description To-Spine-2
no switchport
mtu 9100
ip address 10.0.2.3/31
ip ospf network point-to-point
ip ospf area 0.0.0.0
!
interface Ethernet3
description To-Host-2-VLAN20
switchport access vlan 20
!
interface Ethernet4
description To-Linux-ens3
channel-group 3 mode active
!
interface Port-Channel3
description Dual-Homed-Linux
switchport access vlan 10
!
evpn ethernet-segment
identifier 0011:1111:1111:1111:1101
route-target import 11:11:11:11:11:01
port-channel lacp fallback static
port-channel lacp fallback timeout 1
lacp system-id 0011.1111.1101
!
interface Management1
ip address 192.168.100.24/24
!
management ssh
authentication mode password
!
interface Vlan10
vrf PROD
ip address virtual 172.16.10.254/24
!
interface Vlan20
vrf PROD
ip address virtual 172.16.20.254/24
!
interface Vxlan1
vxlan source-interface Loopback1
vxlan udp-port 4789
vxlan vlan 10 vni 10010
vxlan vlan 20 vni 10020
vxlan vrf PROD vni 50000
!
router ospf 1
router-id 10.255.0.12
!
router bgp 65000
router-id 10.255.0.12
no bgp default ipv4-unicast
maximum-paths 4 ecmp 4
neighbor SPINES peer group
neighbor SPINES remote-as 65000
neighbor SPINES update-source Loopback0
neighbor SPINES send-community extended
neighbor 10.255.0.1 peer group SPINES
neighbor 10.255.0.2 peer group SPINES
!
vlan 10
rd 10.255.0.12:10010
route-target both 65000:10010
redistribute learned
!
vlan 20
rd 10.255.0.12:10020
route-target both 65000:10020
redistribute learned
!
address-family evpn
neighbor SPINES activate
!
vrf PROD
rd 10.255.0.12:50000
route-target import evpn 65000:50000
route-target export evpn 65000:50000
redistribute connected

### Leaf-3 (`192.168.100.25`)
```eos
hostname Leaf-3
username admin privilege 15 secret 123
service routing protocols model multi-agent
!
vrf instance PROD
!
ip routing
ip routing vrf PROD
ip virtual-router mac-address 00:1c:73:00:00:99
!
vlan 10
 name WEB-SERVERS
vlan 20
 name APP-SERVERS
!
interface Loopback0
 ip address 10.255.0.13/32
 ip ospf area 0.0.0.0
!
interface Loopback1
 ip address 10.255.1.13/32
 ip ospf area 0.0.0.0
!
interface Loopback99
 description Simulated-External-WAN-Subnet
 vrf PROD
 ip address 10.99.99.1/24
!
interface Ethernet1
 description To-Spine-1
 no switchport
 mtu 9100
 ip address 10.0.1.5/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet2
 description To-Spine-2
 no switchport
 mtu 9100
 ip address 10.0.2.5/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet3
 description To-Linux-ens4
 channel-group 3 mode active
!
interface Port-Channel3
 description Dual-Homed-Linux
 switchport access vlan 10
 !
 evpn ethernet-segment
  identifier 0011:1111:1111:1111:1101
  route-target import 11:11:11:11:11:01
 port-channel lacp fallback static
 port-channel lacp fallback timeout 1
 lacp system-id 0011.1111.1101
!
interface Management1
 ip address 192.168.100.25/24
!
management ssh
 authentication mode password
!
interface Vlan10
 vrf PROD
 ip address virtual 172.16.10.254/24
!
interface Vlan20
 vrf PROD
 ip address virtual 172.16.20.254/24
!
interface Vxlan1
 vxlan source-interface Loopback1
 vxlan udp-port 4789
 vxlan vlan 10 vni 10010
 vxlan vlan 20 vni 10020
 vxlan vrf PROD vni 50000
!
router ospf 1
 router-id 10.255.0.13
!
router bgp 65000
 router-id 10.255.0.13
 no bgp default ipv4-unicast
 maximum-paths 4 ecmp 4
 neighbor SPINES peer group
 neighbor SPINES remote-as 65000
 neighbor SPINES update-source Loopback0
 neighbor SPINES send-community extended
 neighbor 10.255.0.1 peer group SPINES
 neighbor 10.255.0.2 peer group SPINES
 !
 vlan 10
  rd 10.255.0.13:10010
  route-target both 65000:10010
  redistribute learned
 !
 vlan 20
  rd 10.255.0.13:10020
  route-target both 65000:10020
  redistribute learned
 !
 address-family evpn
  neighbor SPINES activate
 !
 vrf PROD
  rd 10.255.0.13:50000
  route-target import evpn 65000:50000
  route-target export evpn 65000:50000
  redistribute connected
```

### Endpoint Configurations (`Host-1`, `Host-2`, `Slax Linux`)
```text
# Host-1 (VPCS - VLAN 10)
ip 172.16.10.1/24 172.16.10.254
save

# Host-2 (VPCS - VLAN 20)
ip 172.16.20.2/24 172.16.20.254
save
```

```bash
# Slax Linux (/etc/rc.local - Dual-Homed VLAN 10)
#!/bin/bash
[ ! -f /etc/ssh/ssh_host_rsa_key ] && ssh-keygen -A
/usr/sbin/sshd
modprobe bonding mode=2 miimon=100
ip link set ens3 down
ip link set ens4 down
echo +ens3 > /sys/class/net/bond0/bonding/slaves
echo +ens4 > /sys/class/net/bond0/bonding/slaves
ip link set ens3 up
ip link set ens4 up
ip link set bond0 up
ip addr add 172.16.10.3/24 dev bond0
ip route add 172.16.20.0/24 via 172.16.10.254 dev bond0
ip route add 10.99.99.0/24 via 172.16.10.254 dev bond0
```
