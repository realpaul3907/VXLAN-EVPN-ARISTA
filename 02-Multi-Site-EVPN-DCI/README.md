# BGP EVPN-VXLAN Multi-Site (DCI) Study & Lab Backup (Arista vEOS)

## 1. Multi-Site Architecture & Addressing (`AS 65001` ↔ `AS 65002`)
* **Platform:** EVE-NG | 5x Arista vEOS (`4.29.2F`, `2048 MB` RAM each) + 2x VPCS + 1x Slax Linux (`01-evpn-lab.sb`)
* **Site-1 (`AS 65001`):** OSPF Area `0.0.0.0` (`10.1.0.x/31`) | iBGP EVPN Route Reflector (`Site1-Spine`)
* **Site-2 (`AS 65002`):** OSPF Area `0.0.0.0` (`10.2.0.x/31`) | `Site2-BGW` acts as both Border Gateway & Site-2 RR
* **DCI Link:** `Site1-BGW Eth2` (`10.99.0.0/31`) ↔ `Site2-BGW Eth1` (`10.99.0.1/31`) | `MTU 9100` | eBGP IPv4 + eBGP EVPN

| Node | Multi-Site Role | AS | Loopback0 (RID) | Loopback1 (VTEP) | Mgmt IP | Attached Endpoints |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Site1-Spine** | Site-1 Route Reflector | `65001` | `10.255.1.1/32` | — | `192.168.100.31` | Underlay Spine |
| **Site1-Leaf** | Site-1 Access Leaf | `65001` | `10.255.1.11/32` | `10.255.11.11/32` | `192.168.100.32` | `Host-1` (`Eth3`, VLAN 10: `172.16.10.1/24`) |
| **Site1-BGW** | Site-1 Border Gateway | `65001` | `10.255.1.12/32` | `10.255.11.12/32` | `192.168.100.33` | DCI Link (`Eth2`: `10.99.0.0/31`) |
| **Site2-BGW** | Site-2 Border Gateway + RR | `65002` | `10.255.2.12/32` | `10.255.22.12/32` | `192.168.100.34` | DCI Link (`Eth1`: `10.99.0.1/31`) |
| **Site2-Leaf** | Site-2 Access Leaf | `65002` | `10.255.2.11/32` | `10.255.22.11/32` | `192.168.100.35` | `Host-2` (`Eth3`, VLAN 20: `172.16.20.2/24`)<br>`Linux` (`Eth4`, VLAN 10: `172.16.10.3/24`) |

---

## 2. Segment & VRF Mapping
* **VLAN 10 (`STRETCHED-WEB`):** L2 VNI `10010` | RD `<RID>:10010` | RT `65000:10010` | Anycast GW `172.16.10.254/24`
* **VLAN 20 (`APP-SERVERS`):** L2 VNI `10020` | RD `<RID>:10020` | RT `65000:10020` | Anycast GW `172.16.20.254/24`
* **Tenant `vrf PROD`:** L3 VNI `50000` | RD `<RID>:50000` | RT `65000:50000` | Virtual MAC `00:1c:73:00:00:99`

## Network Topology

```mermaid
flowchart LR

    subgraph SITE1["SITE 1 | AS 65001"]
        direction TB

        S1["Site1-Spine<br/>Route Reflector<br/>Lo0: 10.255.1.1"]

        B1["Site1-BGW<br/>Border Gateway<br/>Lo0: 10.255.1.12<br/>VTEP: 10.255.11.12"]

        L1["Site1-Leaf<br/>Lo0: 10.255.1.11<br/>VTEP: 10.255.11.11"]

        H1["Host-1<br/>172.16.10.1/24<br/>VLAN 10"]

        S1 ---|"OSPF /31"| B1
        S1 ---|"OSPF /31"| L1
        L1 ---|"Ethernet3"| H1
    end

    subgraph SITE2["SITE 2 | AS 65002"]
        direction TB

        B2["Site2-BGW<br/>Border Gateway + RR<br/>Lo0: 10.255.2.12<br/>VTEP: 10.255.22.12"]

        L2["Site2-Leaf<br/>Lo0: 10.255.2.11<br/>VTEP: 10.255.22.11"]

        H2["Host-2<br/>172.16.20.2/24<br/>VLAN 20"]

        SLAX["Slax Linux<br/>172.16.10.3/24<br/>VLAN 10"]

        B2 ---|"OSPF /31"| L2
        L2 ---|"Ethernet3"| H2
        L2 ---|"Ethernet4"| SLAX
    end

    B1 ===|"DCI<br/>eBGP EVPN + IPv4"| B2

    classDef spine fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef leaf fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bgw fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e

    class S1 spine
    class L1,L2 leaf
    class B1,B2 bgw
    class H1,H2,SLAX host
```

## 3. Key Multi-Site DCI Design Lessons Learned
1. **Underlay VTEP Reachability (`address-family ipv4` + `redistribute ospf`/`bgp`):**
   * BGP EVPN will not install remote Type-2/Type-5 routes into `vrf PROD` unless the remote VTEP IP (`10.255.11.11/32` and `10.255.22.11/32`) is reachable in the `default` underlay routing table.
   * Advertising each site's OSPF `/32` VTEP loopbacks over `eBGP IPv4` across the DCI link and redistributing BGP into local OSPF solves both BGP next-hop validation and VXLAN outer UDP/4789 packet delivery.
2. **Route Reflector + Border Gateway Rules:**
   * **`bgp redistribute-internal`:** Required on Border Gateways so routes learned via iBGP from internal leaves are re-advertised across eBGP EVPN to the remote site.
   * **`next-hop-unchanged`:** Required on `Site2-BGW` (acting as both Route Reflector and BGW) when advertising reflected leaf EVPN routes over eBGP.
   * **`vxlan bridging vtep-to-vtep`:** Required under `interface Vxlan1` on Border Gateways so Layer 2 VXLAN frames (`VLAN 10` stretched across sites) can traverse VTEP-to-VTEP without hairpin filtering.
3. **End-to-End Verification Proof:**
   * **`Host-1` (`172.16.10.1`) → `Linux` (`172.16.10.3`):** `ttl=64` (Pure L2 VNI `10010` bridged across `AS 65001` ↔ `AS 65002`).
   * **`Host-1` (`172.16.10.1`) → `Host-2` (`172.16.20.2`):** `ttl=62` (2-hop Symmetric IRB routed via `L3 VNI 50000` across `AS 65001` ↔ `AS 65002`).

---

## 4. Complete Device Configurations

### 1. `Site1-Spine` (`192.168.100.31` — `AS 65001` Route Reflector)
```eos
hostname Site1-Spine
username admin privilege 15 secret 123
service routing protocols model multi-agent
!
interface Loopback0
 ip address 10.255.1.1/32
 ip ospf area 0.0.0.0
!
interface Ethernet1
 description To-Site1-Leaf
 no switchport
 mtu 9100
 ip address 10.1.0.0/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet2
 description To-Site1-BGW
 no switchport
 mtu 9100
 ip address 10.1.0.2/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Management1
 ip address 192.168.100.31/24
!
management ssh
 authentication mode password
!
ip routing
!
router ospf 1
 router-id 10.255.1.1
!
router bgp 65001
 router-id 10.255.1.1
 no bgp default ipv4-unicast
 neighbor SITE1-LEAVES peer group
 neighbor SITE1-LEAVES remote-as 65001
 neighbor SITE1-LEAVES update-source Loopback0
 neighbor SITE1-LEAVES route-reflector-client
 neighbor SITE1-LEAVES send-community extended
 neighbor 10.255.1.11 peer group SITE1-LEAVES
 neighbor 10.255.1.12 peer group SITE1-LEAVES
 !
 address-family evpn
  neighbor SITE1-LEAVES activate
```

### 2. `Site1-Leaf` (`192.168.100.32` — `AS 65001` Access Leaf)
```eos
hostname Site1-Leaf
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
 name STRETCHED-WEB
vlan 20
 name APP-SERVERS
!
interface Loopback0
 ip address 10.255.1.11/32
 ip ospf area 0.0.0.0
!
interface Loopback1
 ip address 10.255.11.11/32
 ip ospf area 0.0.0.0
!
interface Ethernet1
 description To-Site1-Spine
 no switchport
 mtu 9100
 ip address 10.1.0.1/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet3
 description To-Host-1
 switchport access vlan 10
!
interface Management1
 ip address 192.168.100.32/24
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
 router-id 10.255.1.11
!
router bgp 65001
 router-id 10.255.1.11
 no bgp default ipv4-unicast
 neighbor 10.255.1.1 remote-as 65001
 neighbor 10.255.1.1 update-source Loopback0
 neighbor 10.255.1.1 send-community extended
 !
 vlan 10
  rd 10.255.1.11:10010
  route-target both 65000:10010
  redistribute learned
 !
 vlan 20
  rd 10.255.1.11:10020
  route-target both 65000:10020
  redistribute learned
 !
 address-family evpn
  neighbor 10.255.1.1 activate
 !
 vrf PROD
  rd 10.255.1.11:50000
  route-target import evpn 65000:50000
  route-target export evpn 65000:50000
  redistribute connected
```

### 3. `Site1-BGW` (`192.168.100.33` — `AS 65001` Border Gateway)
```eos
hostname Site1-BGW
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
 name STRETCHED-WEB
vlan 20
 name APP-SERVERS
!
interface Loopback0
 ip address 10.255.1.12/32
 ip ospf area 0.0.0.0
!
interface Loopback1
 ip address 10.255.11.12/32
 ip ospf area 0.0.0.0
!
interface Ethernet1
 description To-Site1-Spine
 no switchport
 mtu 9100
 ip address 10.1.0.3/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet2
 description DCI-Link-To-Site2-BGW
 no switchport
 mtu 9100
 ip address 10.99.0.0/31
!
interface Management1
 ip address 192.168.100.33/24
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
 vxlan bridging vtep-to-vtep
!
router ospf 1
 router-id 10.255.1.12
 redistribute bgp
!
router bgp 65001
 router-id 10.255.1.12
 no bgp default ipv4-unicast
 bgp redistribute-internal
 neighbor 10.99.0.1 remote-as 65002
 neighbor 10.255.1.1 remote-as 65001
 neighbor 10.255.1.1 update-source Loopback0
 neighbor 10.255.1.1 send-community extended
 neighbor 10.255.2.12 remote-as 65002
 neighbor 10.255.2.12 update-source Loopback0
 neighbor 10.255.2.12 ebgp-multihop 3
 neighbor 10.255.2.12 send-community extended
 !
 vlan 10
  rd 10.255.1.12:10010
  route-target both 65000:10010
  redistribute learned
 !
 vlan 20
  rd 10.255.1.12:10020
  route-target both 65000:10020
  redistribute learned
 !
 address-family evpn
  neighbor 10.255.1.1 activate
  neighbor 10.255.2.12 activate
  neighbor 10.255.2.12 next-hop-unchanged
 !
 address-family ipv4
  neighbor 10.99.0.1 activate
  network 10.255.1.12/32
  network 10.255.11.11/32
  network 10.255.11.12/32
  redistribute ospf
 !
 vrf PROD
  rd 10.255.1.12:50000
  route-target import evpn 65000:50000
  route-target export evpn 65000:50000
  redistribute connected
```

### 4. `Site2-BGW` (`192.168.100.34` — `AS 65002` Border Gateway + RR)
```eos
hostname Site2-BGW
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
 name STRETCHED-WEB
vlan 20
 name APP-SERVERS
!
interface Loopback0
 ip address 10.255.2.12/32
 ip ospf area 0.0.0.0
!
interface Loopback1
 ip address 10.255.22.12/32
 ip ospf area 0.0.0.0
!
interface Ethernet1
 description DCI-Link-To-Site1-BGW
 no switchport
 mtu 9100
 ip address 10.99.0.1/31
!
interface Ethernet2
 description To-Site2-Leaf
 no switchport
 mtu 9100
 ip address 10.2.0.0/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Management1
 ip address 192.168.100.34/24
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
 vxlan bridging vtep-to-vtep
!
router ospf 1
 router-id 10.255.2.12
 redistribute bgp
!
router bgp 65002
 router-id 10.255.2.12
 no bgp default ipv4-unicast
 bgp redistribute-internal
 neighbor 10.99.0.0 remote-as 65001
 neighbor 10.255.1.12 remote-as 65001
 neighbor 10.255.1.12 update-source Loopback0
 neighbor 10.255.1.12 ebgp-multihop 3
 neighbor 10.255.1.12 send-community extended
 neighbor 10.255.2.11 remote-as 65002
 neighbor 10.255.2.11 update-source Loopback0
 neighbor 10.255.2.11 route-reflector-client
 neighbor 10.255.2.11 send-community extended
 !
 vlan 10
  rd 10.255.2.12:10010
  route-target both 65000:10010
  redistribute learned
 !
 vlan 20
  rd 10.255.2.12:10020
  route-target both 65000:10020
  redistribute learned
 !
 address-family evpn
  neighbor 10.255.1.12 activate
  neighbor 10.255.1.12 next-hop-unchanged
  neighbor 10.255.2.11 activate
 !
 address-family ipv4
  neighbor 10.99.0.0 activate
  network 10.255.2.12/32
  network 10.255.22.11/32
  network 10.255.22.12/32
  redistribute ospf
 !
 vrf PROD
  rd 10.255.2.12:50000
  route-target import evpn 65000:50000
  route-target export evpn 65000:50000
  redistribute connected
```

---

### 5. `Site2-Leaf` (`192.168.100.35` — `AS 65002` Access Leaf)
```eos
hostname Site2-Leaf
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
 name STRETCHED-WEB
vlan 20
 name APP-SERVERS
!
interface Loopback0
 ip address 10.255.2.11/32
 ip ospf area 0.0.0.0
!
interface Loopback1
 ip address 10.255.22.11/32
 ip ospf area 0.0.0.0
!
interface Ethernet1
 description To-Site2-BGW
 no switchport
 mtu 9100
 ip address 10.2.0.1/31
 ip ospf network point-to-point
 ip ospf area 0.0.0.0
!
interface Ethernet3
 description To-Host-2-VLAN20
 switchport access vlan 20
!
interface Ethernet4
 description To-Linux-VLAN10
 switchport access vlan 10
!
interface Management1
 ip address 192.168.100.35/24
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
 router-id 10.255.2.11
!
router bgp 65002
 router-id 10.255.2.11
 no bgp default ipv4-unicast
 neighbor 10.255.2.12 remote-as 65002
 neighbor 10.255.2.12 update-source Loopback0
 neighbor 10.255.2.12 send-community extended
 !
 vlan 10
  rd 10.255.2.11:10010
  route-target both 65000:10010
  redistribute learned
 !
 vlan 20
  rd 10.255.2.11:10020
  route-target both 65000:10020
  redistribute learned
 !
 address-family evpn
  neighbor 10.255.2.12 activate
 !
 vrf PROD
  rd 10.255.2.11:50000
  route-target import evpn 65000:50000
  route-target export evpn 65000:50000
  redistribute connected
```

---

### 6. Endpoint Configurations (`Host-1`, `Host-2`, `Slax Linux`)

```text
# Host-1 (VPCS - Site-1 VLAN 10)
ip 172.16.10.1/24 172.16.10.254
save

# Host-2 (VPCS - Site-2 VLAN 20)
ip 172.16.20.2/24 172.16.20.254
save
```

```bash
# Slax Linux (/etc/rc.local - Site-2 VLAN 10, saved via 01-evpn-lab.sb)
#!/bin/bash
[ ! -f /etc/ssh/ssh_host_rsa_key ] && ssh-keygen -A
/usr/sbin/sshd

ip addr flush dev ens3
ip link set ens3 up
ip addr add 172.16.10.3/24 dev ens3
ip route add 172.16.20.0/24 via 172.16.10.254 dev ens3
```
---

## 🔧 Multi-Site EVPN-VXLAN DCI Troubleshooting

### Overview

During the Multi-Site EVPN-VXLAN deployment, the eBGP EVPN sessions between Site1-BGW and Site2-BGW were established.

However, remote endpoint routes were initially unusable because the underlay could not resolve the remote VTEP next-hop addresses.

After restoring Layer 3 connectivity, Layer 2 stretching across the DCI still required additional VXLAN forwarding configuration.

Two key fixes resolved these issues.

---

### 1. Remote VTEP Loopback Reachability

#### Problem

Both sites operated independent OSPF underlay domains.

The EVPN sessions between Border Gateways used:

```eos
neighbor 10.255.2.12 next-hop-unchanged
```

This preserved the original leaf VTEP next-hop address in EVPN advertisements.

For example:

```text
Site1-Leaf VTEP: 10.255.11.11/32
Site2-Leaf VTEP: 10.255.22.11/32
```

Because these loopbacks were not initially reachable across the DCI underlay, remote EVPN next-hop resolution failed.

#### Resolution

The required VTEP loopback routes were exchanged using IPv4 eBGP across the DCI.

The received routes were then redistributed into each site's OSPF underlay.

##### Site1-BGW

Relevant BGP configuration:

```eos
router bgp 65001
   address-family ipv4
      neighbor 10.99.0.1 activate
      network 10.255.11.11/32
      network 10.255.11.12/32
```

OSPF redistribution:

```eos
router ospf 1
   redistribute bgp
```

##### Site2-BGW

Relevant BGP configuration:

```eos
router bgp 65002
   address-family ipv4
      neighbor 10.99.0.0 activate
      network 10.255.22.11/32
      network 10.255.22.12/32
```

OSPF redistribution:

```eos
router ospf 1
   redistribute bgp
```

> **Important:** The BGP `network` statements require matching routes to exist in the local routing table. In production, route redistribution should be controlled using appropriate filtering policies.

#### Verification

On Site1-Leaf:

```eos
show ip route 10.255.22.11
ping 10.255.22.11 source 10.255.11.11
```

On Site2-Leaf:

```eos
show ip route 10.255.11.11
ping 10.255.11.11 source 10.255.22.11
```

EVPN verification:

```eos
show bgp evpn summary
show bgp evpn route-type mac-ip
show bgp evpn route-type ip-prefix
show ip route vrf PROD
```

#### Result

The remote VTEP loopbacks became reachable through the underlay.

This allowed EVPN next-hop resolution and restored inter-site Layer 3 connectivity.

---

### 2. VXLAN-to-VXLAN Layer 2 Bridging

#### Problem

After restoring remote VTEP reachability, inter-site Layer 3 routing worked successfully.

However, Layer 2 stretching between Host-1 and Slax Linux remained unsuccessful.

Both endpoints belonged to VLAN 10:

| Endpoint | Site | IP Address | VLAN |
|---|---|---|---|
| Host-1 | Site 1 | 172.16.10.1/24 | 10 |
| Slax Linux | Site 2 | 172.16.10.3/24 | 10 |

The Border Gateways needed to forward Layer 2 traffic received from one VXLAN VTEP toward another VTEP.

#### Resolution

Enabled VXLAN-to-VXLAN bridging on both Border Gateways.

##### Site1-BGW

```eos
interface Vxlan1
   vxlan bridging vtep-to-vtep
```

##### Site2-BGW

```eos
interface Vxlan1
   vxlan bridging vtep-to-vtep
```

#### Verification

```eos
show interfaces Vxlan1
show vxlan vtep
show vxlan address-table
show vxlan counters software
```

Connectivity test from Host-1:

```text
VPCS> ping 172.16.10.3

84 bytes from 172.16.10.3 icmp_seq=1 ttl=64
84 bytes from 172.16.10.3 icmp_seq=2 ttl=64
```

#### Result

Layer 2 connectivity across the DCI was restored.

Traffic between Host-1 and Slax Linux successfully traversed VNI 10010.

---

## ✅ Final Connectivity Verification

### Test 1: Layer 2 Stretch

**Source:** Host-1  
**Destination:** Slax Linux  
**VLAN:** 10  
**L2 VNI:** 10010

```text
Source: 172.16.10.1
Destination: 172.16.10.3

Ping: Successful
TTL: 64
```

The observed TTL is consistent with Layer 2 bridging without an additional IP routing hop.

### Test 2: Inter-Site Layer 3 Routing

**Source:** Host-1  
**Destination:** Host-2  
**Tenant VRF:** PROD  
**L3 VNI:** 50000

```text
Source: 172.16.10.1
Destination: 172.16.20.2

Ping: Successful
TTL: 62
```

The result is consistent with Layer 3 forwarding through the EVPN-VXLAN fabric using symmetric IRB.

---

## 🧠 Key Lessons Learned

| Issue | Root Cause | Resolution |
|---|---|---|
| Remote EVPN next-hop unreachable | Missing remote VTEP `/32` underlay routes | Exchange VTEP loopbacks using IPv4 eBGP and redistribute into OSPF |
| Inter-site Layer 2 forwarding failure | VXLAN-to-VXLAN bridging not enabled on BGWs | Enable `vxlan bridging vtep-to-vtep` |
| BGP sessions established but traffic failed | Control-plane peering alone did not ensure forwarding | Verify underlay, EVPN next-hop resolution, and VXLAN data plane independently |

### Is `bgp redistribute-internal` Required?

No additional `bgp redistribute-internal` configuration was required in the final working lab.

Standard BGP can advertise iBGP-learned routes to eBGP peers, subject to normal BGP policies and route-selection rules.

This must not be confused with redistributing BGP routes into OSPF.

### Final Takeaway

> A healthy BGP EVPN session does not guarantee end-to-end connectivity.
>
> Successful Multi-Site EVPN-VXLAN requires three independently functioning components:
>
> 1. **Control Plane:** Correct EVPN route advertisements.
> 2. **Underlay:** Reachable remote VTEP next-hop addresses.
> 3. **Data Plane:** Correct VXLAN encapsulation and forwarding behavior.

---