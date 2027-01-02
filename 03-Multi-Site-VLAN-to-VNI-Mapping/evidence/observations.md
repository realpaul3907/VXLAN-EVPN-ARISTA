# Observed verification evidence

These are **transcriptions and summaries of user-provided screenshots**, not raw CLI captures.

## ICMP
- Host-3 (`172.16.30.101`) → Host-4 (`172.16.30.201`): 5 replies, TTL 64.
- Host-4 (`172.16.30.201`) → Host-3 (`172.16.30.101`): 5 replies, TTL 64.

## Site1-Leaf BGP EVPN Type-2
```text
RD: 10.255.1.11:46000 mac-ip 0050.7966.6809  (local)
RD: 10.255.2.11:46000 mac-ip 0050.7966.680a  (remote)
  Next Hop: 10.255.22.11  AS Path: 65002 i
```

## Type-3 IMET
Visible Type-3 entries for VNI 46000 include Site1-Leaf `10.255.11.11`, Site1-BGW `10.255.11.12`, and Site2-Leaf `10.255.22.11`.

## Site2-Leaf MAC address-table
```text
VLAN 1460  0050.7966.6809  DYNAMIC  Vx1
VLAN 1460  0050.7966.680a  DYNAMIC  Et2
```

Interpretation: Site2-Leaf bridges the remote Host-3 MAC into its **local VLAN 1460**, even though Host-3 belongs to **VLAN 460 at Site 1**.
