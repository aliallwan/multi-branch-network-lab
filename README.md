# Multi-Branch Network Lab (Cisco Packet Tracer)

[العربية](README.ar.md) | [Deutsch](README.de.md)

A company network with three sites (one headquarters and two branches), built and tested in Cisco Packet Tracer.

![Network topology](images/topology.png)

## Overview

- **Sites:** Headquarters (HQ), Branch 1 (BR1) and Branch 2 (BR2), connected in a star topology
- **WAN:** dedicated routed links between HQ and each branch
- **Routing:** OSPF, area 0
- **Inter-VLAN routing at HQ:** router-on-a-stick
- **Addressing policy:** `.1` to `.20` are static (gateways, servers, printers, management PC). `.21` and above are given by DHCP.

## Headquarters (R-HQ)

| VLAN | Name | Network | Gateway | Devices |
|------|------|---------|---------|---------|
| 10 | MGMT | 192.168.10.0/24 | 192.168.10.1 | PC-HQ-MGMT (192.168.10.10, static) |
| 20 | EMPL | 192.168.20.0/24 | 192.168.20.1 | PC-HQ-EMP01 (.21), PC-HQ-EMP02 (.22), from DHCP pool `POOL-EMPL` |
| 30 | SRVs | 192.168.30.0/24 | 192.168.30.1 | SRV-HQ (192.168.30.10, static) |

- Switches: `SW-HQ-Core` and `SW-HQ-Access`, with 802.1Q trunks on Gig0/1 and Gig0/2
- Router `R-HQ` uses sub-interfaces `Gig0/0.10`, `Gig0/0.20` and `Gig0/0.30` (router-on-a-stick)

## Branches

| Site | Router | LAN | Gateway | Notes |
|------|--------|-----|---------|-------|
| Branch 1 | R-BR1 | 192.168.40.0/24 | 192.168.40.1 | Printer `.13` (static), other devices from DHCP on R-BR1 |
| Branch 2 | R-BR2 | 192.168.50.0/24 | 192.168.50.1 | Printer `.13` (static), other devices from DHCP on R-BR2 |

## WAN links

| Network | HQ side | Branch side |
|---------|---------|-------------|
| 10.0.12.0/30 | R-HQ Gig0/1 - 10.0.12.1 | R-BR1 Gig0/1 - 10.0.12.2 |
| 10.0.13.0/30 | R-HQ Gig0/2 - 10.0.13.1 | R-BR2 Gig0/1 - 10.0.13.2 |

A `/30` network has exactly two usable addresses, so it fits a link between two routers without wasting addresses.

## Routing (OSPF)

| Router | Router ID |
|--------|-----------|
| R-HQ | 1.1.1.1 |
| R-BR1 | 2.2.2.2 |
| R-BR2 | 3.3.3.3 |

All routers are in area 0. The branches learn the HQ networks and each other's networks automatically through HQ.

## How I tested it

- Ping between all VLANs at HQ (inter-VLAN routing works)
- `show ip ospf neighbor` on R-HQ: two neighbors in `FULL` state
- `show ip route` on the branch routers: OSPF routes (`O`) to the other sites
- Ping from Laptop-BR1 (Branch 1) to a device in Branch 2. The reply has `TTL=125`, which shows the packet passed through three routers (R-BR1, R-HQ, R-BR2).

Screenshots are in the `images/` folder.

## Files in this repository

- `network.pkt` - the Packet Tracer project
- `configs/` - the configuration of each device
- `images/` - screenshots of the topology and the tests

## What I learned

Testing step by step (`ping`, `show ip route`, `show ip ospf neighbor`) helps to find mistakes fast. For example, one failed ping looked like a network problem, but it was only a typing mistake in an IP address.

## Next step

Add ACLs to protect the management VLAN (VLAN 10) from the branch networks.

---

This is an educational lab project, not a production network.
