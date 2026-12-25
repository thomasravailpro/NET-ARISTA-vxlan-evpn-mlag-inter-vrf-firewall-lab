# Arista VXLAN EVPN MLAG and Inter-VRF Leaking with Firewall Lab

A VXLAN BGP EVPN fabric with two common enterprise needs, on Arista vEOS-lab in Cisco Modeling Labs (CML):

- **High availability:** `LEAF2` and `LEAF3` form an MLAG pair and act as a single VTEP.
- **Security:** the two VRFs can only talk to each other through a Cisco ASAv firewall, connected to a border leaf.

![Lab topology](docs/images/topology.svg)

## Features

- eBGP underlay and eBGP EVPN overlay
- MLAG pair with a shared VTEP address and a shared router MAC
- Dual-homed server with LACP, and link failure recovery in about 3 seconds
- iBGP between the MLAG peers as a backup path
- Two VRFs with symmetric IRB and an anycast gateway
- Traffic between the VRFs filtered by a firewall, with static routes advertised in EVPN
- BFD on the underlay and between the MLAG peers

## Documentation

| Page | Content |
|---|---|
| [Architecture](docs/architecture.md) | Design choices, MLAG with VXLAN, path through the firewall |
| [IP plan](docs/ip-plan.md) | Addresses, AS numbers, VNIs, RDs and RTs |
| [Build guide](docs/build-guide.md) | Step-by-step build, with checks |
| [Validation](docs/validation.md) | Outputs from the running lab |
| [Configurations](configs/) | The five switches and the firewall |

Built on CML 2.10 with EOS 4.33.1.1F and ASAv 9.23(1). The [CML topology](topology/mlag-firewall-lab.yaml) is included, the Arista and Cisco images are not. This is a learning lab: single spine, single border leaf, single firewall and no BGP authentication.
