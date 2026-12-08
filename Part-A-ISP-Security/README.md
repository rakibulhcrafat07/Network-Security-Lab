# ISP Security

Protect the provider network, its routing, its subscribers and the internet from abuse.

| Area | Focus | Labs |
|---|---|---|
| [A01-Edge-Router-Hardening](A01-Edge-Router-Hardening/) | Hardening the routers that face the internet | MikroTik-Hardening-Baseline, Management-Plane-Protection, Control-Plane-Protection |
| [A02-BGP-Security](A02-BGP-Security/) | Securing inter-domain routing | Prefix-Filtering-Bogons, RPKI-Route-Origin-Validation, BGP-Session-Protection, Route-Leak-Prevention |
| [A03-DDoS-Mitigation](A03-DDoS-Mitigation/) | Detecting and stopping volumetric attacks | RTBH-Blackholing, BGP-FlowSpec, Raw-Table-Early-Drop, Amplification-Attack-Defense, Flow-Based-DDoS-Detection |
| [A04-Anti-Spoofing](A04-Anti-Spoofing/) | Stopping forged source addresses | BCP38-Ingress-Filtering, uRPF-Source-Validation |
| [A05-Subscriber-Security](A05-Subscriber-Security/) | Protecting and separating customers | PPPoE-RADIUS-Hardening, CGNAT-Security-Logging, Client-Isolation-L2-Security, CPE-Security |
| [A06-DNS-Security](A06-DNS-Security/) | Safe DNS for subscribers | Open-Resolver-Prevention, DNS-RPZ-Filtering, DNSSEC-Validation |
| [A07-Abuse-Handling](A07-Abuse-Handling/) | Dealing with abuse from and to the network | Abuse-Desk-Workflow, Outbound-SMTP-Control, Infected-Subscriber-Detection |
| [A08-Access-Network-Security](A08-Access-Network-Security/) | Last-mile infrastructure security | GPON-OLT-Security, Wireless-PtP-Security |
| [A09-ISP-Compliance-Bangladesh](A09-ISP-Compliance-Bangladesh/) | Regulatory security requirements (BTRC) | BTRC-Log-Retention, Lawful-Interception-Architecture, Incident-Reporting |
