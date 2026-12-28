
# BGP EVPN-VXLAN Hands-On Lab Series (Arista vEOS)

A complete, end-to-end engineering lab series built on **EVE-NG** using **Arista vEOS (`4.29.2F`)**, covering modern data center fabric architecture from single-site VXLAN overlays to multi-site Data Center Interconnect (DCI).

---

## Repository Structure
* **[01-Single-Site-EVPN-VXLAN](./01-Single-Site-EVPN-VXLAN/)** — 2-Spine, 3-Leaf fabric (`AS 65000`) featuring OSPF underlay, iBGP EVPN Route Reflectors, Peer-Linkless Active-Active Multihoming (ESI), Distributed Anycast Gateway, Symmetric IRB (`L3 VNI 50000`), and External Type-5 Prefix routing.
* **[02-Multi-Site-EVPN-DCI](./02-Multi-Site-EVPN-DCI/)** — Dual-fabric DCI connecting **Site-1 (`AS 65001`)** and **Site-2 (`AS 65002`)** across Border Gateways with stretched Layer 2 (`VNI 10010`) and inter-VLAN Layer 3 Symmetric IRB (`VNI 50000`).

---

## BGP EVPN Route Types Quick Reference

| Route Type | Name | Purpose in Fabric |
| :--- | :--- | :--- |
| **Type-1** | Ethernet Auto-Discovery (A-D) | **Aliasing** (ECMP load-balancing across multihomed VTEPs) & **Mass Withdrawal** |
| **Type-2** | MAC / IP Advertisement | Advertises endpoint MACs and `/32` host IPs (`redistribute learned`) |
| **Type-3** | Inclusive Multicast (IMET) | Builds VXLAN Head-End Replication (BUM) flood lists per VNI |
| **Type-4** | Ethernet Segment (ES) | Discovers shared-ESI peers and runs **Designated Forwarder (DF)** election |
| **Type-5** | IP Prefix Route | Advertises external or internal IP subnets (`/24`, `0.0.0.0/0`) across VRFs |

---

## Essential Verification Commands (Arista EOS)
```eos
show ip ospf neighbor                           # Verify underlay adjacencies
show bgp evpn summary                           # Verify EVPN control-plane sessions
show bgp evpn                                   # View all Type-1 through Type-5 EVPN routes
show bgp evpn instance                          # Verify Designated Forwarder (DF) election
show vxlan address-table                        # Verify hardware VTEP & ECMP next-hops
show vxlan flood vtep                           # Verify BUM flood list per VNI
show ip route vrf PROD                          # Verify L3 VNI 50000 & router-mac routes
```

