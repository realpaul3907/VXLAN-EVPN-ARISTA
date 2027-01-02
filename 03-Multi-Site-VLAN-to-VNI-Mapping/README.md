# Lab 03: Multi-Site VLAN-to-VNI Mapping and Layer 2 Extension

**Platform:** EVE-NG / Arista vEOS 4.29.2F  
**Base topology:** Lab 02 Multi-Site EVPN DCI (AS 65001 ↔ AS 65002)  
**Status:** Verified using bidirectional ICMP and EVPN/MAC-table outputs.

## Objective
Demonstrate that **different local VLAN IDs** can represent **one Layer 2 overlay service** when mapped to the **same VXLAN VNI**. This is a new L2-only service, separate from existing VLANs 10/20 and VRF PROD.

| Item | Site 1 | Site 2 |
|---|---|---|
| Leaf | Site1-Leaf | Site2-Leaf |
| AS | 65001 | 65002 |
| Endpoint | Host-3 | Host-4 |
| Access port | Ethernet2 | Ethernet2 |
| IP / mask | 172.16.30.101/24 | 172.16.30.201/24 |
| Local VLAN | 460 | 1460 |
| L2 VNI | 46000 | 46000 |
| Leaf VTEP | 10.255.11.11 | 10.255.22.11 |
| Host MAC (observed) | 0050.7966.6809 | 0050.7966.680a |

Both hosts are on the same IP subnet and do not need a default gateway for this test.

## Logical flow

```mermaid
flowchart LR
  H3["Host-3<br/>172.16.30.101/24"] --> L1["Site1-Leaf<br/>VLAN 460"]
  L1 -->|"Map VLAN 460 to VNI 46000"| VX["VXLAN overlay / DCI<br/>VNI 46000"]
  VX -->|"Map VNI 46000 to VLAN 1460"| L2["Site2-Leaf<br/>VLAN 1460"]
  L2 --> H4["Host-4<br/>172.16.30.201/24"]
```

ARP is flooded within the logical L2 service when necessary. EVPN Type-2 distributes MAC reachability, and Type-3 IMET advertises participation for BUM handling. The local 802.1Q VLAN ID does not have to travel unchanged across the VXLAN overlay.

## Configuration additions

Files in `configs/` are **illustrative incremental configuration snippets**, reconstructed from the lab plan and observed outputs. They are **not full exported running-configs**. Check existing BGP and VXLAN configuration before applying, and do not replace the original Lab 02 configuration.

- `configs/Site1-Leaf-additions.eos`: VLAN 460, Ethernet2, VNI 46000, EVPN service.
- `configs/Site2-Leaf-additions.eos`: VLAN 1460, Ethernet2, VNI 46000, EVPN service.
- `configs/Site1-BGW-additions.eos` and `configs/Site2-BGW-additions.eos`: corresponding service additions on border gateways. Existing DCI sessions, underlay reachability, and `vxlan bridging vtep-to-vtep` are retained.
- `configs/hosts.txt`: VPCS IP assignments.

The route target is `65000:46000` on both sites; route distinguishers remain unique per VTEP. No SVI or L3 VNI is added for this service.

## Verification commands

```text
show vlan 460                   ! Site1-Leaf
show vlan 1460                  ! Site2-Leaf
show interfaces Vxlan1
show bgp evpn route-type imet
show bgp evpn route-type mac-ip
show vxlan address-table
show mac address-table
show vxlan flood vtep
show ip route 10.255.22.11       ! Site1 underlay reachability
show ip route 10.255.11.11       ! Site2 underlay reachability
```

Host-3: `ping 172.16.30.201`  
Host-4: `ping 172.16.30.101`

## Observed results (from console screenshots)

- **Host-3 → Host-4:** five successful ICMP replies, TTL 64.
- **Host-4 → Host-3:** five successful ICMP replies, TTL 64.
- **Site1-Leaf Type-2:** local MAC `0050.7966.6809` with RD `10.255.1.11:46000`; remote MAC `0050.7966.680a` with RD `10.255.2.11:46000`, next hop `10.255.22.11`.
- **Type-3 IMET:** VNI 46000 participation visible for Site1-Leaf, Site1-BGW, and Site2-Leaf in supplied output; Site2-BGW entries also appear in the Site1 screenshot beyond the visible VNI 46000 row, so do not claim its exact row was verified there.
- **Site2-Leaf MAC table, VLAN 1460:** remote `0050.7966.6809` via `Vx1`; local `0050.7966.680a` via `Et2`.

The unchanged TTL is **consistent with** L2 forwarding; it is not by itself a packet-capture proof. The remote MAC under **local VLAN 1460** via `Vx1`, combined with EVPN routes and successful bidirectional pings, is the strongest available evidence.

## Lessons learned

1. Local VLAN IDs are independent across VTEPs: VLAN 460 and VLAN 1460 can map to VNI 46000.
2. The 24-bit VXLAN VNI space is much larger than the 12-bit 802.1Q VLAN ID space, but **does not increase the per-switch VLAN limit**.
3. Matching service RTs and working VTEP reachability remain necessary.
4. This is **L2 extension**, not inter-VLAN routing; no new SVI or tenant L3 VNI is required.
5. Preserve existing Lab 02 DCI settings, including underlay routes and BGW VXLAN-to-VXLAN bridging.

## Evidence and assets

- `evidence/observations.md`: transcribed observed data (not raw CLI exports).
- `assets/`: topology screenshot and animated conceptual packet flow, when included.

> **Visual attribution:** Visual in this file was generated with Microsoft Copilot.
