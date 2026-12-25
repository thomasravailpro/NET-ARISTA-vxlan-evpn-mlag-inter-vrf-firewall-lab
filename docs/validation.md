# Validation

Captured on the running lab, on EOS 4.33.1.1F and ASAv 9.23(1). Outputs are shortened.

## 1. MLAG is active

```text
LEAF2#show mlag detail
peer-config                        :          consistent
state                              :              Active
negotiation status                 :           Connected
peer-link status                   :                  Up
system-id                          :   02:00:9f:ae:a3:84

LEAF2#show mlag interfaces detail
 mlag         state   local   remote    oper    config    last change   changes
------ ------------- ------- -------- ------- ---------- -------------- -------
   10   active-full    Po10     Po10   up/up   ena/ena    0:11:42 ago         4
```

`HOST2` sees one LACP partner, the MLAG system ID:

```text
HOST2:~$ sudo cat /proc/net/bonding/bond0
Active Aggregator Info:
        Aggregator ID: 1
        Number of ports: 2
        Partner Mac Address: 02:00:9f:ae:a3:84
```

## 2. The pair is one VTEP

```text
LEAF1#show vxlan vtep
VTEP            Tunnel Type(s)
--------------- --------------
10.0.0.23       unicast, flood

LEAF1#show vxlan address-table
VLAN  Mac Address     Type      Prt  VTEP             Moves   Last Move
----  -----------     ----      ---  ----             -----   ---------
  10  5254.00cf.debf  EVPN      Vx1  10.0.0.23        1       0:06:18 ago
```

## 3. The other VRF is behind the border leaf

`LEAF1` reaches VLAN 40 directly, and VLAN 20 through `BORDER1`:

```text
LEAF1#show ip route vrf VRF-VLAN-SERVERS
 C        192.168.10.0/24
           directly connected, Vlan10
 B E      192.168.20.0/24 [200/0]
           via VTEP 10.0.10.1 VNI 50001 router-mac 52:54:00:dc:27:ab local-interface Vxlan1
 B E      192.168.40.0/24 [200/0]
           via VTEP 10.0.0.23 VNI 50001 router-mac 02:00:9f:ae:a3:84 local-interface Vxlan1
```

`BORDER1` sends it to the firewall:

```text
BORDER1#show ip route vrf VRF-VLAN-SERVERS
 S        192.168.20.0/24 [1/0]
           via 10.255.10.2, Ethernet2
```

## 4. Host tests

| Test | Path | Result |
|---|---|---|
| `HOST1` pings `HOST2` | VLAN 10, VXLAN | 5 of 5 |
| `HOST1` pings `HOST4` | VLAN 10 to VLAN 40, same VRF | 5 of 5 |
| `HOST1` pings `HOST3` | Through the firewall | 5 of 5 |
| `HOST3` pings `HOST1` and `HOST4` | Through the firewall | 5 of 5 each |
| `HOST1` to `HOST3`, TCP 8080 | Allowed by the firewall | Connected |
| `HOST1` to `HOST3`, TCP 9090 | Denied by the firewall | Blocked |

The firewall counts the same traffic:

```text
FW1# show access-list
access-list SERVERS_IN line 1 extended permit tcp object-group NET-SERVERS host 192.168.20.30 eq 8080 (hitcnt=1)
access-list SERVERS_IN line 2 extended permit icmp object-group NET-SERVERS 192.168.20.0 255.255.255.0 echo (hitcnt=5)
access-list SERVERS_IN line 3 extended deny ip any 192.168.20.0 255.255.255.0 log informational interval 300 (hitcnt=4)
```

## 5. Link failure

Two continuous pings run from `HOST2`, to `HOST1` and to `HOST5`, one packet per second. The bundle sends each of them through a different leaf. Then one link of `HOST2` is shut. Packets lost by the ping that used this link:

| Link shut | Default LACP timers | `lacp timer fast` |
|---|---|---|
| `eth0`, to `LEAF2` | 78 | 3 |
| `eth1`, to `LEAF3` | 90 | 2 to 3 |

The ping that uses the other link loses nothing during the failure. When a link comes back, up to 3 packets can be lost.
