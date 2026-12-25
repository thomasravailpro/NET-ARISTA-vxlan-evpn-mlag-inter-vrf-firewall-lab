# Build guide

The complete files are in [`configs/`](../configs/). All values are in the [IP plan](ip-plan.md).

## 1. Enable the multi-agent routing model

EVPN on EOS needs it, and it takes effect only after a reload.

```text
service routing protocols model multi-agent
```

## 2. Build the MLAG pair

On `LEAF2`. `LEAF3` is the mirror, with the `.1` and `.2` addresses swapped.

```text
no spanning-tree vlan-id 4093-4094
!
vlan 4093-4094
   trunk group MLAG
!
interface Ethernet1
   switchport mode trunk
   switchport trunk group MLAG
!
interface Vlan4094
   no autostate
   ip address 1.1.1.1/30
!
mlag configuration
   domain-id MLAG
   local-interface Vlan4094
   peer-address 1.1.1.2
   peer-link Ethernet1
```

**Check:** `show mlag` shows the state `Active` and the negotiation `Connected`.

Then the bundle to `HOST2`, the same on both leaves:

```text
vlan 10,20,40
!
interface Port-Channel10
   switchport access vlan 10
   mlag 10
!
interface Ethernet5
   switchport access vlan 10
   channel-group 10 mode active
   lacp timer fast
```

With `lacp timer fast`, a leaf removes a silent link after about 3 seconds instead of 90. This matters in a virtual lab, where a port stays up when the other end goes down.

On `HOST2`, `bond0` is created at boot by the script in the [CML topology](../topology/mlag-firewall-lab.yaml).

**Check:** `show mlag interfaces` shows MLAG 10 as `active-full`.

## 3. Underlay

One eBGP session to the spine, plus iBGP to the MLAG peer. Both loopbacks are advertised. On `LEAF2`:

```text
interface Ethernet2
   no switchport
   ip address 172.16.0.6/30
   bfd interval 250 min-rx 250 multiplier 3
!
interface Vlan4093
   ip address 10.255.254.1/30
   bfd interval 250 min-rx 250 multiplier 3
!
interface Loopback1
   ip address 10.0.0.23/32
!
route-map ANNOUNCE-LO0 permit 10
   match interface Loopback0
!
route-map ANNOUNCE-LO0 permit 20
   match interface Loopback1
!
router bgp 65012
   router-id 10.0.0.20
   neighbor 172.16.0.5 remote-as 65001
   neighbor 172.16.0.5 bfd
   neighbor 10.255.254.2 remote-as 65012
   neighbor 10.255.254.2 next-hop-self
   neighbor 10.255.254.2 bfd
   redistribute connected route-map ANNOUNCE-LO0
```

`SPINE1` needs `maximum-paths 2` to use both leaves towards `10.0.0.23`.

**Check:** `show ip bgp summary` shows both sessions as `Estab`.

## 4. EVPN overlay

On each leaf and on `BORDER1`:

```text
router bgp 65012
   neighbor 10.0.0.1 remote-as 65001
   neighbor 10.0.0.1 update-source Loopback0
   neighbor 10.0.0.1 ebgp-multihop 3
   neighbor 10.0.0.1 send-community extended
   !
   address-family evpn
      neighbor 10.0.0.1 activate
   !
   address-family ipv4
      no neighbor 10.0.0.1 activate
```

**Check:** `show bgp evpn summary` shows the session as `Estab`.

## 5. VXLAN with a shared VTEP

On `LEAF2` and `LEAF3`, the first two lines under `Vxlan1` make the pair look like one switch:

```text
interface Vxlan1
   vxlan source-interface Loopback1
   vxlan virtual-router encapsulation mac-address mlag-system-id
   vxlan udp-port 1024
   vxlan vlan 10 vni 10010
   vxlan vlan 20 vni 10020
   vxlan vlan 40 vni 10040
   vxlan vrf VRF-VLAN-SECU vni 50002
   vxlan vrf VRF-VLAN-SERVERS vni 50001
```

The VLANs, VRFs and gateways follow the same model on every leaf. For VLAN 10 on `LEAF2`:

```text
vrf instance VRF-VLAN-SERVERS
!
ip virtual-router mac-address 12:34:12:34:12:34
ip routing vrf VRF-VLAN-SERVERS
!
interface Vlan10
   vrf VRF-VLAN-SERVERS
   ip address virtual 192.168.10.1/24
!
router bgp 65012
   vlan 10
      rd 2:10010
      route-target both 10:10
      redistribute learned
   !
   vrf VRF-VLAN-SERVERS
      rd 2:50001
      route-target import evpn 50001:50001
      route-target export evpn 50001:50001
      redistribute connected
```

**Check:** `show vxlan vtep` on `LEAF1` lists `10.0.0.23`, and neither `10.0.0.20` nor `10.0.0.30`.

## 6. Border leaf

`BORDER1` has one routed link to the firewall in each VRF, and static routes that it advertises in EVPN:

```text
interface Ethernet2
   no switchport
   vrf VRF-VLAN-SERVERS
   ip address 10.255.10.1/30
!
interface Ethernet3
   no switchport
   vrf VRF-VLAN-SECU
   ip address 10.255.20.1/30
!
ip route vrf VRF-VLAN-SERVERS 192.168.20.0/24 10.255.10.2
ip route vrf VRF-VLAN-SECU 192.168.10.0/24 10.255.20.2
ip route vrf VRF-VLAN-SECU 192.168.40.0/24 10.255.20.2
!
router bgp 65013
   vrf VRF-VLAN-SERVERS
      rd 4:50001
      route-target import evpn 50001:50001
      route-target export evpn 50001:50001
      router-id 10.0.10.1
      redistribute static
```

`VRF-VLAN-SECU` follows the same model. The router ID is set in each VRF because BGP stays inactive in a VRF that has no router ID.

**Check:** `show ip route vrf VRF-VLAN-SERVERS` on `LEAF1` shows `192.168.20.0/24` via VTEP `10.0.10.1`.

## 7. Firewall

The interfaces, routes and access lists are in [`FW1-asa.cfg`](../configs/FW1-asa.cfg). Two points matter:

- `inspect icmp` under `policy-map global_policy` lets the ping replies come back.
- Each access list ends with a `deny ... log` line, which counts the blocked traffic.

**Check:** `HOST1` pings `HOST3`, and `show access-list` on the firewall shows the hit counts increase.

Save with `write memory` on the switches and on the firewall.
