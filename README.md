# Network Security Lab

Network security labs in **two parts**:

- **Part A — ISP Security:** securing a service provider network: edge routers, BGP, DDoS, anti-spoofing, subscribers, DNS, abuse handling, access network and Bangladesh (BTRC) compliance.
- **Part B — Core Network Security:** security controls for any network: firewalls, NGFW, IDS/IPS, VPN, NAC, segmentation / zero trust, monitoring, attacks and defenses, VAPT, wireless, incident response and standards.

Each lab explains the concepts in simple English, then gives the topology, step-by-step config, verification, troubleshooting and lessons learned.

Related repos:
- [ISP-Network-Operations-Lab](https://github.com/rakibulhcrafat07/ISP-Network-Operations-Lab) — core ISP operations
- [Advanced-Networking-Lab](https://github.com/rakibulhcrafat07/Advanced-Networking-Lab) — advanced routing, switching and services

## Structure

### ISP Security — [`Part-A-ISP-Security/`](Part-A-ISP-Security/)

Protect the provider network, its routing, its subscribers and the internet from abuse.

| Area | Focus | Labs |
|---|---|---|
| [A01-Edge-Router-Hardening](Part-A-ISP-Security/A01-Edge-Router-Hardening/) | Hardening the routers that face the internet | MikroTik-Hardening-Baseline, Management-Plane-Protection, Control-Plane-Protection |
| [A02-BGP-Security](Part-A-ISP-Security/A02-BGP-Security/) | Securing inter-domain routing | Prefix-Filtering-Bogons, RPKI-Route-Origin-Validation, BGP-Session-Protection, Route-Leak-Prevention |
| [A03-DDoS-Mitigation](Part-A-ISP-Security/A03-DDoS-Mitigation/) | Detecting and stopping volumetric attacks | RTBH-Blackholing, BGP-FlowSpec, Raw-Table-Early-Drop, Amplification-Attack-Defense, Flow-Based-DDoS-Detection |
| [A04-Anti-Spoofing](Part-A-ISP-Security/A04-Anti-Spoofing/) | Stopping forged source addresses | BCP38-Ingress-Filtering, uRPF-Source-Validation |
| [A05-Subscriber-Security](Part-A-ISP-Security/A05-Subscriber-Security/) | Protecting and separating customers | PPPoE-RADIUS-Hardening, CGNAT-Security-Logging, Client-Isolation-L2-Security, CPE-Security |
| [A06-DNS-Security](Part-A-ISP-Security/A06-DNS-Security/) | Safe DNS for subscribers | Open-Resolver-Prevention, DNS-RPZ-Filtering, DNSSEC-Validation |
| [A07-Abuse-Handling](Part-A-ISP-Security/A07-Abuse-Handling/) | Dealing with abuse from and to the network | Abuse-Desk-Workflow, Outbound-SMTP-Control, Infected-Subscriber-Detection |
| [A08-Access-Network-Security](Part-A-ISP-Security/A08-Access-Network-Security/) | Last-mile infrastructure security | GPON-OLT-Security, Wireless-PtP-Security |
| [A09-ISP-Compliance-Bangladesh](Part-A-ISP-Security/A09-ISP-Compliance-Bangladesh/) | Regulatory security requirements (BTRC) | BTRC-Log-Retention, Lawful-Interception-Architecture, Incident-Reporting |

### Core Network Security — [`Part-B-Core-Network-Security/`](Part-B-Core-Network-Security/)

Security controls for enterprise and general networks: prevent, detect, respond.

| Area | Focus | Labs |
|---|---|---|
| [B01-Firewall-Fundamentals](Part-B-Core-Network-Security/B01-Firewall-Fundamentals/) | Packet filtering and policy design | Stateful-Firewall-Design, Zone-Based-Policy, NAT-and-Port-Forwarding-Security |
| [B02-NGFW-Platforms](Part-B-Core-Network-Security/B02-NGFW-Platforms/) | Next-generation firewalls | pfSense-OPNsense, FortiGate, Sophos-Firewall |
| [B03-IDS-IPS](Part-B-Core-Network-Security/B03-IDS-IPS/) | Intrusion detection and prevention | Suricata, Snort, Zeek |
| [B04-VPN-Security](Part-B-Core-Network-Security/B04-VPN-Security/) | Secure remote and site connectivity | IPsec-Hardening, WireGuard, Remote-Access-MFA |
| [B05-NAC-8021X](Part-B-Core-Network-Security/B05-NAC-8021X/) | Network access control | 8021X-RADIUS, MAB-and-Guest-VLAN |
| [B06-Segmentation-Zero-Trust](Part-B-Core-Network-Security/B06-Segmentation-Zero-Trust/) | Limiting lateral movement | VLAN-Segmentation, Microsegmentation, ZTNA-Concepts |
| [B07-Network-Security-Monitoring](Part-B-Core-Network-Security/B07-Network-Security-Monitoring/) | Visibility and detection | Syslog-to-Wazuh-SIEM, NetFlow-Analysis, Packet-Capture-Wireshark, Security-Onion |
| [B08-Network-Attacks-and-Defense](Part-B-Core-Network-Security/B08-Network-Attacks-and-Defense/) | Common L2/L3 attacks: how they work and how to stop them | ARP-Spoofing-MITM, VLAN-Hopping, Rogue-DHCP, DNS-Spoofing, Port-Scan-Brute-Force-Detection |
| [B09-Network-VAPT](Part-B-Core-Network-Security/B09-Network-VAPT/) | Assessing network security | Nmap-Reconnaissance, Vulnerability-Scanning, Router-Firewall-Config-Audit |
| [B10-Wireless-Security](Part-B-Core-Network-Security/B10-Wireless-Security/) | Wi-Fi security | WPA3-Enterprise, Rogue-AP-Detection |
| [B11-Network-Incident-Response](Part-B-Core-Network-Security/B11-Network-Incident-Response/) | Responding to network incidents | DDoS-Response-Playbook, Compromised-Router-Playbook, Network-Forensics |
| [B12-Standards-and-Hardening](Part-B-Core-Network-Security/B12-Standards-and-Hardening/) | Frameworks and baselines | CIS-Benchmarks-Network, NIST-CSF-Network-Controls, Config-Backup-Change-Management |

## Lab Template

Every lab folder contains `README.md` (objective, concepts, topology, steps, config, verification, troubleshooting, lessons learned) and `configs/`. Screenshots are added when a lab is done on real hardware.

## Status Legend

| Mark | Meaning |
| --- | --- |
| ⬜ Planned | Folder and template only |
| 📘 Reference | Written and reviewed config, not tested on hardware |
| ✅ Lab-tested | Built on real hardware, with screenshots |

## Roadmap

| Lab | Topic | Status |
| --- | --- | --- |
| `Part-A-ISP-Security/A01-Edge-Router-Hardening/MikroTik-Hardening-Baseline` | Users, services, MAC server, discovery, firmware, backups | ⬜ Planned |
| `Part-A-ISP-Security/A01-Edge-Router-Hardening/Management-Plane-Protection` | Out-of-band / management VRF, allow-listed admin access, jump host | ⬜ Planned |
| `Part-A-ISP-Security/A01-Edge-Router-Hardening/Control-Plane-Protection` | Protect the router CPU: raw table, rate limits for ICMP/BGP/OSPF | ⬜ Planned |
| `Part-A-ISP-Security/A02-BGP-Security/Prefix-Filtering-Bogons` | Accept and announce only what is valid; drop bogons and martians | ⬜ Planned |
| `Part-A-ISP-Security/A02-BGP-Security/RPKI-Route-Origin-Validation` | ROA creation and route origin validation | ⬜ Planned |
| `Part-A-ISP-Security/A02-BGP-Security/BGP-Session-Protection` | TCP-MD5 / TCP-AO, GTSM (TTL security), max-prefix limits | ⬜ Planned |
| `Part-A-ISP-Security/A02-BGP-Security/Route-Leak-Prevention` | Customer/peer/upstream roles, no-export, BGP roles (RFC 9234) | ⬜ Planned |
| `Part-A-ISP-Security/A03-DDoS-Mitigation/RTBH-Blackholing` | Remote triggered blackhole with upstream communities | ⬜ Planned |
| `Part-A-ISP-Security/A03-DDoS-Mitigation/BGP-FlowSpec` | Fine-grained traffic filtering pushed over BGP | ⬜ Planned |
| `Part-A-ISP-Security/A03-DDoS-Mitigation/Raw-Table-Early-Drop` | Drop attack traffic before connection tracking | ⬜ Planned |
| `Part-A-ISP-Security/A03-DDoS-Mitigation/Amplification-Attack-Defense` | DNS / NTP / SSDP / memcached amplification: detection and blocking | ⬜ Planned |
| `Part-A-ISP-Security/A03-DDoS-Mitigation/Flow-Based-DDoS-Detection` | NetFlow/sFlow thresholds and automated alerts | ⬜ Planned |
| `Part-A-ISP-Security/A04-Anti-Spoofing/BCP38-Ingress-Filtering` | Only allow customer source prefixes (BCP38 / BCP84) | ⬜ Planned |
| `Part-A-ISP-Security/A04-Anti-Spoofing/uRPF-Source-Validation` | Reverse path filtering on access and edge interfaces | ⬜ Planned |
| `Part-A-ISP-Security/A05-Subscriber-Security/PPPoE-RADIUS-Hardening` | Secure AAA: RADIUS secrets, accounting, session limits | ⬜ Planned |
| `Part-A-ISP-Security/A05-Subscriber-Security/CGNAT-Security-Logging` | Port-block allocation and logging for traceability | ⬜ Planned |
| `Part-A-ISP-Security/A05-Subscriber-Security/Client-Isolation-L2-Security` | Port isolation, DHCP snooping, ARP inspection on access | ⬜ Planned |
| `Part-A-ISP-Security/A05-Subscriber-Security/CPE-Security` | Customer router hardening, default credentials, TR-069 exposure | ⬜ Planned |
| `Part-A-ISP-Security/A06-DNS-Security/Open-Resolver-Prevention` | Resolver answers only own customers | ⬜ Planned |
| `Part-A-ISP-Security/A06-DNS-Security/DNS-RPZ-Filtering` | Response policy zones for malware and regulatory blocks | ⬜ Planned |
| `Part-A-ISP-Security/A06-DNS-Security/DNSSEC-Validation` | Validating resolver setup | ⬜ Planned |
| `Part-A-ISP-Security/A07-Abuse-Handling/Abuse-Desk-Workflow` | Handling abuse reports, evidence, customer notification | ⬜ Planned |
| `Part-A-ISP-Security/A07-Abuse-Handling/Outbound-SMTP-Control` | Port 25 policy for subscribers, spam prevention | ⬜ Planned |
| `Part-A-ISP-Security/A07-Abuse-Handling/Infected-Subscriber-Detection` | Botnet / C2 detection with flow data and threat intel | ⬜ Planned |
| `Part-A-ISP-Security/A08-Access-Network-Security/GPON-OLT-Security` | OLT management, ONU authentication, VLAN separation | ⬜ Planned |
| `Part-A-ISP-Security/A08-Access-Network-Security/Wireless-PtP-Security` | Radio link encryption and management access | ⬜ Planned |
| `Part-A-ISP-Security/A09-ISP-Compliance-Bangladesh/BTRC-Log-Retention` | User history, SNMP and bandwidth logs: collection and retention | ⬜ Planned |
| `Part-A-ISP-Security/A09-ISP-Compliance-Bangladesh/Lawful-Interception-Architecture` | High-level LI-ready design and access control | ⬜ Planned |
| `Part-A-ISP-Security/A09-ISP-Compliance-Bangladesh/Incident-Reporting` | Outage and cyber incident reporting workflow | ⬜ Planned |
| `Part-B-Core-Network-Security/B01-Firewall-Fundamentals/Stateful-Firewall-Design` | Chains, states, default deny, rule ordering | ⬜ Planned |
| `Part-B-Core-Network-Security/B01-Firewall-Fundamentals/Zone-Based-Policy` | Trust zones, DMZ design, inter-zone rules | ⬜ Planned |
| `Part-B-Core-Network-Security/B01-Firewall-Fundamentals/NAT-and-Port-Forwarding-Security` | Safe exposure of services, hairpin NAT | ⬜ Planned |
| `Part-B-Core-Network-Security/B02-NGFW-Platforms/pfSense-OPNsense` | Open-source firewall: rules, VPN, packages | ⬜ Planned |
| `Part-B-Core-Network-Security/B02-NGFW-Platforms/FortiGate` | Policies, UTM profiles, SSL inspection | ⬜ Planned |
| `Part-B-Core-Network-Security/B02-NGFW-Platforms/Sophos-Firewall` | Policies, web filtering, IPS | ⬜ Planned |
| `Part-B-Core-Network-Security/B03-IDS-IPS/Suricata` | Inline IPS / IDS with ET Open rules | ⬜ Planned |
| `Part-B-Core-Network-Security/B03-IDS-IPS/Snort` | Signature-based detection | ⬜ Planned |
| `Part-B-Core-Network-Security/B03-IDS-IPS/Zeek` | Network security monitoring and logs | ⬜ Planned |
| `Part-B-Core-Network-Security/B04-VPN-Security/IPsec-Hardening` | Strong IKEv2 crypto, PFS, certificates | ⬜ Planned |
| `Part-B-Core-Network-Security/B04-VPN-Security/WireGuard` | Modern VPN: keys, peers, routing | ⬜ Planned |
| `Part-B-Core-Network-Security/B04-VPN-Security/Remote-Access-MFA` | VPN with RADIUS and multi-factor authentication | ⬜ Planned |
| `Part-B-Core-Network-Security/B05-NAC-8021X/8021X-RADIUS` | Port-based authentication with RADIUS | ⬜ Planned |
| `Part-B-Core-Network-Security/B05-NAC-8021X/MAB-and-Guest-VLAN` | MAC authentication bypass, guest network | ⬜ Planned |
| `Part-B-Core-Network-Security/B06-Segmentation-Zero-Trust/VLAN-Segmentation` | Separate user, server, management, IoT networks | ⬜ Planned |
| `Part-B-Core-Network-Security/B06-Segmentation-Zero-Trust/Microsegmentation` | Host and workload level policies | ⬜ Planned |
| `Part-B-Core-Network-Security/B06-Segmentation-Zero-Trust/ZTNA-Concepts` | Zero trust network access design | ⬜ Planned |
| `Part-B-Core-Network-Security/B07-Network-Security-Monitoring/Syslog-to-Wazuh-SIEM` | Network device logs into Wazuh with alert rules | ⬜ Planned |
| `Part-B-Core-Network-Security/B07-Network-Security-Monitoring/NetFlow-Analysis` | Flow-based anomaly detection | ⬜ Planned |
| `Part-B-Core-Network-Security/B07-Network-Security-Monitoring/Packet-Capture-Wireshark` | Capture strategy and analysis for investigations | ⬜ Planned |
| `Part-B-Core-Network-Security/B07-Network-Security-Monitoring/Security-Onion` | Full NSM stack | ⬜ Planned |
| `Part-B-Core-Network-Security/B08-Network-Attacks-and-Defense/ARP-Spoofing-MITM` | Attack and defense (DAI, static ARP, monitoring) | ⬜ Planned |
| `Part-B-Core-Network-Security/B08-Network-Attacks-and-Defense/VLAN-Hopping` | Switch spoofing and double tagging; defenses | ⬜ Planned |
| `Part-B-Core-Network-Security/B08-Network-Attacks-and-Defense/Rogue-DHCP` | Detection and DHCP snooping | ⬜ Planned |
| `Part-B-Core-Network-Security/B08-Network-Attacks-and-Defense/DNS-Spoofing` | Cache poisoning and spoofing; DNSSEC, DoT/DoH | ⬜ Planned |
| `Part-B-Core-Network-Security/B08-Network-Attacks-and-Defense/Port-Scan-Brute-Force-Detection` | Detect and block scanning and login attacks | ⬜ Planned |
| `Part-B-Core-Network-Security/B09-Network-VAPT/Nmap-Reconnaissance` | Discovery, service and version scanning | ⬜ Planned |
| `Part-B-Core-Network-Security/B09-Network-VAPT/Vulnerability-Scanning` | Nessus / OpenVAS on network devices | ⬜ Planned |
| `Part-B-Core-Network-Security/B09-Network-VAPT/Router-Firewall-Config-Audit` | Review configs against a baseline | ⬜ Planned |
| `Part-B-Core-Network-Security/B10-Wireless-Security/WPA3-Enterprise` | 802.1X Wi-Fi with RADIUS | ⬜ Planned |
| `Part-B-Core-Network-Security/B10-Wireless-Security/Rogue-AP-Detection` | Find and contain unauthorized access points | ⬜ Planned |
| `Part-B-Core-Network-Security/B11-Network-Incident-Response/DDoS-Response-Playbook` | Step-by-step response during an attack | ⬜ Planned |
| `Part-B-Core-Network-Security/B11-Network-Incident-Response/Compromised-Router-Playbook` | Investigate and recover a hacked router | ⬜ Planned |
| `Part-B-Core-Network-Security/B11-Network-Incident-Response/Network-Forensics` | Evidence from logs, flows and packet captures | ⬜ Planned |
| `Part-B-Core-Network-Security/B12-Standards-and-Hardening/CIS-Benchmarks-Network` | Apply CIS controls to network devices | ⬜ Planned |
| `Part-B-Core-Network-Security/B12-Standards-and-Hardening/NIST-CSF-Network-Controls` | Map network controls to NIST CSF | ⬜ Planned |
| `Part-B-Core-Network-Security/B12-Standards-and-Hardening/Config-Backup-Change-Management` | Versioned backups, change control, drift detection | ⬜ Planned |

## Ethics and Scope

Attack labs (Part B, B08 and B09) are for **learning defense in an isolated lab** or on systems you are **authorized** to test. Never run them against networks you do not own or have written permission to assess.

## Sanitization Rule

Use documentation values only (RFC 5737 IPs, RFC 5398 / private ASNs, `2001:db8::/32`). Remove client names, real public IPs, ASNs, MACs, serial numbers, passwords, keys and secrets before committing.

## License

MIT
