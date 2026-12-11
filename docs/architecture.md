# Architecture and addressing

SecureNet models three sites: headquarters (area 0), plant (area 10), and supplier (area 20), with six internal Cisco routers and a seventh router acting as the simulated ISP.

## IPv4 site allocation

| Site | Network |
|---|---|
| Headquarters | 10.20.0.0/20 |
| Plant | 10.20.16.0/20 |
| Supplier | 10.20.32.0/22 |
| Backbone loopbacks | 10.20.254.0/24 |
| WAN and GRE transit allocation | 10.20.255.0/24 |

## LAN addressing

| LAN | IPv4 subnet | IPv6 subnet | IPv6 allocation |
|---|---|---|---|
| HQ staff | 10.20.0.0/24 | 2001:db8:acad:1::/64 | SLAAC |
| HQ servers | 10.20.1.0/26 | 2001:db8:acad:2::/64 | Static |
| Plant production | 10.20.16.0/23 | fd20:acad:10:1::/64 | SLAAC |
| Plant SCADA | 10.20.18.0/26 | fd20:acad:10:2::/64 | Static |
| Plant office | 10.20.20.0/25 | 2001:db8:acad:20::/64 | Stateful DHCPv6 |
| Supplier | 10.20.32.0/26 | 2001:db8:acad:30::/64 | Stateless DHCPv6 |

These are lab addresses, not public production assignments. The supplier LAN will require a larger subnet or an additional subnet to accommodate the full projected growth.

## Routing

- HQ edge originates the default route into OSPF.
- HQ core is the preferred DR on the shared Ethernet transit segment.
- Plant ABR advertises 10.20.16.0/20; supplier ABR advertises 10.20.32.0/22.
- The primary static default has administrative distance 1; the backup has distance 10. A corresponding floating return route exists on the simulated ISP.
- Plant-to-supplier IPv4 GRE and IPv6-in-IPv4 tunnels run between the plant ABR and supplier internal router. Tunnel networks are excluded from OSPF to avoid recursive routing.

## Implementation sequence

1. Configure IPv4 interfaces, loopbacks, OSPF and static routes.
2. Configure IPv6 interfaces, address allocation and tunnels.
3. Configure PPP authentication, OSPF authentication and SSH management.
4. Verify each stage and record troubleshooting results.

Source: SecureNet full project report, sections 4–9. This document summarizes the lab and does not contain complete router configurations.
