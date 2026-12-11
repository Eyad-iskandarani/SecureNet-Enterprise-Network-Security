# Verification matrix

The submitted full project report records 23 successful verification cases: T1–T22 in Packet Tracer and T23 in a separate authentication lab. These are documented project results, not tests independently rerun by the repository editor.

| ID | Test | Reported result |
|---|---|---|
| T1 | IPv4 interface addressing | PASS |
| T2 | IPv6 global, link-local and ULA addressing | PASS |
| T3 | EUI-64 addressing | PASS |
| T4 | HQ SLAAC | PASS |
| T5 | Plant stateful DHCPv6 | PASS |
| T6 | Supplier stateless DHCPv6 | PASS |
| T7 | OSPF neighbor adjacencies | PASS |
| T8 | DR/BDR election | PASS |
| T9 | Router IDs and OSPF roles | PASS |
| T10 | Inter-area route summarization | PASS |
| T11 | OSPF link-state database | PASS |
| T12 | Default route and simulated ISP reachability | PASS |
| T13 | Floating static failover | PASS |
| T14 | ISP summary static route | PASS |
| T15 | PPP CHAP | PASS |
| T16 | Incorrect CHAP secret rejection | PASS |
| T17 | PAP educational test link | PASS |
| T18 | GRE and IPv6-in-IPv4 tunnel state | PASS |
| T19 | Plant-to-supplier IPv6 connectivity | PASS |
| T20 | OSPF MD5 authentication | PASS |
| T21 | SSH v2 access and Telnet rejection | PASS |
| T22 | OSPF reconvergence after link restoration | PASS |
| T23 | Kerberos, NTLM and TLS capture analysis | PASS |

## Verification commands

Use the relevant lab router or endpoint:

```text
show ip interface brief
show ipv6 interface brief
show ipv6 dhcp binding
show ip ospf neighbor
show ip ospf interface
show ip ospf database
show ip route
show ip route static
show interfaces tunnel0
show interfaces tunnel1
show ip ssh
```

Validate IPv6 connectivity from the plant office to the supplier using ping and traceroute. In an isolated simulation, test ISP failover by disabling the primary link, checking the alternate route and restoring the link.

## Evidence status

The original report contains screenshots and configuration excerpts. The [Packet Tracer simulation](../G01_PhaseII_SecureNet.pkt) is available in the repository. Sanitized screenshots and original report evidence have not yet been added.

Source: SecureNet full project report, sections 10–12.
