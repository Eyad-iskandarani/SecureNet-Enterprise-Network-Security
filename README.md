# SecureNet | Enterprise Network Design & Security

An individual academic engineering project by **Eyad Mahmoud Iskandarani** (2026), simulating a multi-site smart manufacturing enterprise in Cisco Packet Tracer.

## Project overview

SecureNet connects a headquarters, a production plant and a supplier site using dual-stack IPv4/IPv6 networking, hierarchical routing, WAN authentication and redundant simulated internet connectivity. The project covers requirements analysis, network design, implementation, troubleshooting and verification.

| Scope | Result |
| --- | --- |
| Enterprise sites | 3 |
| Routers | 7 Cisco 2911 |
| Switches | 7 Cisco 2960 |
| OSPF areas | 0, 10, 20 |
| Documented verification cases | 23/23 reported passed (22 simulation tests + 1 protocol analysis case) |
| Contribution | Individual academic project |

## Architecture

### Packet Tracer implementation

![SecureNet three-site network topology](SecureNet-Topology.png)

### Logical topology

```mermaid
flowchart TD
    ISP[Simulated ISP]
    EDGE[HQ Edge / ASBR]
    CORE[HQ Core]
    HQSW[HQ transit switch]
    ISP ---|Primary PPP CHAP| EDGE
    ISP ---|Backup PPP PAP test| EDGE
    EDGE --- HQSW --- CORE
    CORE --- STAFF[HQ staff LAN]
    CORE --- SERVER[HQ server LAN]
    CORE ---|PPP CHAP| PL[Plant ABR]
    CORE ---|PPP CHAP| SUP[Supplier ABR]
    PL --- OFFICE[Plant office LAN]
    PL --- OT[OT router]
    OT --- PROD[Production LAN]
    OT --- SCADA[SCADA LAN]
    SUP --- SR2[Supplier internal router]
    SR2 --- SLAN[Supplier LAN]
    PL -. GRE and IPv6-in-IPv4 tunnels .- SR2
```

Logical overview; access switches omitted for readability.

## Technical highlights

- IPv4 VLSM, IPv6 global and unique local addressing, SLAAC, stateful/stateless DHCPv6 and EUI-64.
- Multi-area OSPFv2, ABR summarisation, DR/BDR election and authenticated adjacencies.
- Floating static default routes and simulated ISP failover.
- PPP CHAP WAN authentication; PAP retained only for educational comparison.
- GRE for IPv4 and a separate IPv6-in-IPv4 tunnel as a Packet Tracer workaround.
- SSH v2-only router management and lab router hardening.
- Wireshark analysis of Kerberos, NTLM, TLS and replay protection in a separate laboratory.

## Documentation

- [Technical project report (portfolio edition)](docs/project-report.md)
- [Architecture and addressing](docs/architecture.md)
- [Verification matrix](docs/verification.md)
- [Security controls and limitations](docs/security.md)

- [Packet Tracer simulation (.pkt)](G01_PhaseII_SecureNet.pkt)

The simulation and a privacy-conscious technical report are included. The original academic report and raw credential-bearing evidence are retained separately. The Packet Tracer topology screenshot is embedded above. The documentation summarizes the submitted project; it is not an independently rerun test.

## Reproduce the lab

1. Download [G01_PhaseII_SecureNet.pkt](G01_PhaseII_SecureNet.pkt) from the repository using GitHub's download option.
2. Open the downloaded file in Cisco Packet Tracer 8.x.
3. Inspect the topology, interfaces and routing tables.
4. Follow the [verification matrix](docs/verification.md) to reproduce the simulation checks.
5. Use a separate isolated lab for authentication captures, since Packet Tracer does not generate the required Kerberos/NTLM/TLS exchanges.

Before public distribution, verify that the simulation contains only disposable lab credentials.

## Scope and limitations

This is a simulation for a fictional company, not a production deployment. OSPF areas and ULA addressing are not security boundaries. ACL enforcement, IPsec, NAT/PAT and OSPFv3 are future enhancements. The separate authentication lab used minimal test implementations rather than a production Windows Active Directory deployment.

## Tools

Cisco Packet Tracer · Cisco IOS · Wireshark · OSPF · IPv4/IPv6 · DHCPv6 · GRE · PPP · CHAP · SSH

## Author

Eyad Mahmoud Iskandarani — Networks and Cybersecurity student.

Academic work; public distribution is subject to university sharing requirements.
