# Architecture

![Lab topology](images/topology.svg)

## 1. BGP design

- **Underlay:** eBGP IPv4 on the `/30` links, carrying only the loopbacks, with BFD.
- **Overlay:** eBGP EVPN between the `Loopback0` addresses. The spine is not a VTEP and keeps the next hop unchanged.

`LEAF2` and `LEAF3` share AS 65012 because they act as one VTEP. Each rejects the EVPN routes of the other, since its own AS is in the path. This is not a problem: MLAG already synchronizes their MAC addresses.

## 2. MLAG and VXLAN

The rest of the fabric must see one switch, so the pair shares two values:

| Shared value | Role |
|---|---|
| `Loopback1`, `10.0.0.23` | VTEP address of both leaves, next hop of all their EVPN routes |
| MLAG system ID, `02:00:9f:ae:a3:84` | Router MAC in the EVPN routes, so either leaf can route the traffic it receives |

`Loopback0` stays unique on each leaf, because BGP needs a different address per switch.

The peer link carries two dedicated VLANs, limited to this link by a trunk group:

- **VLAN 4094:** MLAG control traffic.
- **VLAN 4093:** iBGP session. A leaf that loses its spine link still reaches the fabric through its peer.

## 3. From one VRF to the other

`VRF-VLAN-SERVERS` and `VRF-VLAN-SECU` have different route targets, so no route goes from one to the other inside the fabric. The only path is the firewall:

1. `BORDER1` has one link to the firewall in each VRF.
2. In each VRF, static routes to the subnets of the other VRF point to the firewall.
3. `BORDER1` advertises these static routes in EVPN as type 5 routes, and the leaves install them.

For example, `HOST1` to `HOST3` goes through `LEAF1`, `BORDER1`, the firewall, `BORDER1` again in the other VRF, then the MLAG pair.

## 4. Firewall policy

| From | To | Allowed |
|---|---|---|
| SERVERS | `HOST3` | TCP 8080 |
| SERVERS | SECU | Ping |
| SECU | SERVERS | Ping |

Everything else between the two VRFs is denied and logged. Replies are allowed because the firewall tracks each connection, and `inspect icmp` does the same for ping.
