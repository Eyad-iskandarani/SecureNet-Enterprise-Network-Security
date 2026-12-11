# Security controls and limitations

## Implemented in the simulation

- PPP CHAP authentication for the primary WAN links.
- OSPFv2 message-digest authentication and passive user-facing interfaces.
- SSH v2-only router management using local accounts and lab hardening settings.
- Redundant simulated ISP connectivity.

PAP is deliberately retained on a test backup link for educational comparison; it is not a recommended production authentication method.

## Separate authentication lab

The project report describes Wireshark analysis of Kerberos exchanges, NTLM challenge-response and TLS 1.2 negotiation, including lab replay rejection tests. The Kerberos and NTLM endpoints were minimal test implementations, not a production Active Directory environment.

## Limitations and future work

| Limitation | Proposed enhancement |
|---|---|
| OSPF areas and ULA addressing do not block IT-to-OT traffic | ACLs or firewall-enforced segmentation |
| GRE and IPv6-in-IPv4 tunnels lack encryption | IPsec |
| MD5-based routing and CHAP authentication are legacy mechanisms | Modern authentication appropriate to the platform |
| Private IPv4 routes are used by the simulated ISP | NAT/PAT at the edge |
| IPv6 uses static routing between selected networks | OSPFv3 |
| Branch WAN paths are single links | Additional resilient paths |
| Packet Tracer does not forward IPv6 inside GRE in this lab | Separate IPv6-in-IPv4 tunnel workaround |

Do not treat the simulated network as production hardened. Router credentials, packet captures, university identifiers and screenshots must be reviewed before public distribution.

Source: SecureNet full project report, sections 8, 9, 11–13.
