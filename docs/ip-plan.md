# IP plan

## Devices

| Device | AS | `Loopback0` (router ID) | VTEP address |
|---|---|---|---|
| `SPINE1` | 65001 | `10.0.0.1/32` | None |
| `LEAF1` | 65011 | `10.0.0.10/32` | `10.0.0.10` (`Loopback0`) |
| `LEAF2` | 65012 | `10.0.0.20/32` | `10.0.0.23` (`Loopback1`, shared) |
| `LEAF3` | 65012 | `10.0.0.30/32` | `10.0.0.23` (`Loopback1`, shared) |
| `BORDER1` | 65013 | `10.0.10.1/32` | `10.0.10.1` (`Loopback0`) |

## Point-to-point links

| Subnet | Side A | Side B |
|---|---|---|
| `172.16.0.0/30` | `SPINE1` Et1 `.1` | `LEAF1` Et1 `.2` |
| `172.16.0.4/30` | `SPINE1` Et2 `.5` | `LEAF2` Et2 `.6` |
| `172.16.0.8/30` | `SPINE1` Et3 `.9` | `LEAF3` Et2 `.10` |
| `172.16.0.12/30` | `SPINE1` Et4 `.13` | `BORDER1` Et1 `.14` |
| `10.255.10.0/30`, VRF SERVERS | `BORDER1` Et2 `.1` | `FW1` Gi0/0 `.2` |
| `10.255.20.0/30`, VRF SECU | `BORDER1` Et3 `.1` | `FW1` Gi0/1 `.2` |

## MLAG pair

| Item | `LEAF2` | `LEAF3` |
|---|---|---|
| Peer link | Et1 | Et1 |
| VLAN 4094, MLAG | `1.1.1.1/30` | `1.1.1.2/30` |
| VLAN 4093, iBGP | `10.255.254.1/30` | `10.255.254.2/30` |
| `Port-Channel10`, MLAG 10 | Et5 | Et5 |

## VLANs and VNIs

| VLAN | Subnet | L2VNI | VRF | L3VNI |
|---|---|---|---|---|
| 10 | `192.168.10.0/24` | 10010 | `VRF-VLAN-SERVERS` | 50001 |
| 40 | `192.168.40.0/24` | 10040 | `VRF-VLAN-SERVERS` | 50001 |
| 20 | `192.168.20.0/24` | 10020 | `VRF-VLAN-SECU` | 50002 |

The gateway is `.1` in each subnet, with the virtual MAC `12:34:12:34:12:34`. VXLAN uses UDP port 1024 on every VTEP (the standard port is 4789).

## Hosts

| Host | Address | Port |
|---|---|---|
| `HOST1` | `192.168.10.10/24` | `LEAF1` Et5 |
| `HOST5` | `192.168.10.50/24` | `LEAF1` Et4 |
| `HOST2` | `192.168.10.20/24` on `bond0` | `eth0` to `LEAF2` Et5, `eth1` to `LEAF3` Et5 |
| `HOST3` | `192.168.20.30/24` | `LEAF2` Et4 |
| `HOST4` | `192.168.40.40/24` | `LEAF2` Et3 |

## Route distinguishers and route targets

| Scope | `LEAF1` | `LEAF2` | `LEAF3` | `BORDER1` | Route target |
|---|---|---|---|---|---|
| VLAN 10 | `1:10010` | `2:10010` | `3:10010` | | `10:10` |
| VLAN 40 | | `2:10040` | `3:10040` | | `40:40` |
| `VRF-VLAN-SERVERS` | `1:50001` | `2:50001` | `3:50001` | `4:50001` | `50001:50001` |
| `VRF-VLAN-SECU` | | `2:50002` | `3:50002` | `4:50002` | `50002:50002` |

VLAN 20 exists only on the MLAG pair, so it is not declared under `router bgp`. The other VTEPs reach it with the type 5 route of its subnet.
