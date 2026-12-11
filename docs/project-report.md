# SecureNet — Technical project report

**Eyad Mahmoud Iskandarani | Individual academic engineering project | 2026**

This portfolio edition summarizes the original Phase I/II report. It excludes university identifiers, credential-bearing configuration extracts and raw authentication captures. The original report is retained separately.

## Objective and scope

Design and implement a simulated enterprise network connecting a head office, a production plant and a supplier for a fictional smart manufacturing business. The network uses seven Cisco 2911 routers (six enterprise routers and a simulated ISP), seven Cisco 2960 switches, six representative LANs, and redundant ISP links.

## Design and implementation

The work was organized into three stages: IPv4 routing, IPv6 addressing and tunnelling, followed by authentication and management hardening. IPv4 VLSM and IPv6 addressing plans are documented in [Architecture](architecture.md).

OSPFv2 uses areas 0, 10 and 20. The HQ edge acts as the ASBR, originates the default route and uses a primary static route with administrative distance 1 and a floating backup with distance 10. The plant and supplier ABRs advertise the respective /20 and /22 summaries. The HQ transit Ethernet segment demonstrates controlled DR/BDR selection.

LANs demonstrate SLAAC, EUI-64, stateful and stateless DHCPv6, and ULA addresses for OT networks. The IPv4-only simulated WAN carries IPv4 GRE and a separate manual IPv6-in-IPv4 tunnel. PPP CHAP protects WAN peer authentication, with a deliberately insecure PAP test link for comparison. OSPF message-digest authentication and SSH v2-only administration are configured as lab controls.

## Troubleshooting

| Observed fault | Investigation and resolution |
|---|---|
| Unexpected OSPF DR | Identified the non-preemptive election behavior; re-ran the election to obtain the intended DR and BDR. |
| Plant PC had no IPv6 gateway | Inspected endpoint configuration, assigned a manual router link-local address and renewed the endpoint configuration. |
| GRE tunnel up/up but no traffic | Identified the simulator's loopback-source forwarding issue and used physical interface endpoints. |
| IPv6 did not traverse GRE | Configured a separate IPv6-in-IPv4 tunnel and next-hop IPv6 static routes. |
| Invalid endpoint address settings | Corrected whitespace and separated the IPv6 address from the prefix length. |

## Verification and outcomes

The original report records 23/23 successful verification cases (22 Packet Tracer checks and one separate protocol-analysis case). These include OSPF neighbor formation and summaries, IPv6 addressing, simulated internet reachability, PPP authentication, tunnelling, SSH access, Telnet rejection and routing reconvergence. See the complete [verification matrix](verification.md).

The reported failover test shows that shutting the primary ISP link replaced the primary static default with the floating backup; simulated internet reachability remained available, and restoring the link reinstated the preferred route.

In a separate isolated Linux-based lab, Wireshark analysis covered Kerberos ticket exchanges, NTLM challenge-response, TLS 1.2 negotiation and replay rejection. The report describes minimal test implementations rather than production Active Directory services. The raw captures are excluded from this portfolio edition.

## Limitations and future work

This is a simulation, not a production deployment. OSPF route summarization and ULA addressing do not provide enforced IT/OT traffic isolation. GRE is not encryption. ACLs or firewall segmentation, IPsec, NAT/PAT, OSPFv3 and additional branch path redundancy are future work. CHAP and OSPF MD5 are legacy mechanisms used for educational purposes. See [Security controls and limitations](security.md).

## Reproduction

Download the [Packet Tracer simulation](../G01_PhaseII_SecureNet.pkt), open it in Cisco Packet Tracer 8.x, and follow the verification matrix. The published results summarize the original project documentation and have not been independently rerun by the portfolio editor.

## Technical references

- [RFC 2328 — OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328)
- [RFC 1994 — PPP CHAP](https://www.rfc-editor.org/rfc/rfc1994)
- [RFC 4862 — IPv6 Stateless Address Autoconfiguration](https://www.rfc-editor.org/rfc/rfc4862)
- [RFC 8415 — DHCPv6](https://www.rfc-editor.org/rfc/rfc8415)
- [RFC 2784 — GRE](https://www.rfc-editor.org/rfc/rfc2784)
- [RFC 4213 — IPv6 Transition Mechanisms](https://www.rfc-editor.org/rfc/rfc4213)
- [RFC 4120 — Kerberos V5](https://www.rfc-editor.org/rfc/rfc4120)
- [RFC 4253 — SSH Transport Layer](https://www.rfc-editor.org/rfc/rfc4253)
