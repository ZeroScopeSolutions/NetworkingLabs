# CCNA 200-301 v2.0 — Official Objective Map

**Exam version:** Implementing and Administering Cisco Solutions (200-301 CCNA) v2.0  
**First testing date published by Cisco:** February 3, 2027  
**Official blueprint:** [Cisco CCNA v2.0 exam topics (PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf)  
**Cisco certification page:** https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html

> This document organizes Cisco's published v2.0 objectives for study and lab planning. The official Cisco PDF remains authoritative and may change. Do not assume that v1.1 topic numbering or domain structure carries over to v2.0.

## Domain weighting

| Domain | Weight |
|---|---:|
| 1. Network Infrastructure and Connectivity | 25% |
| 2. Switching and Network Access | 25% |
| 3. IP Routing | 20% |
| 4. Network Services and Security | 20% |
| 5. AI, Network Operations and Management | 10% |

## 1.0 Network Infrastructure and Connectivity — 25%

- **1.1** Diagnose copper/fiber interface and cable issues: collisions, errors, duplex/speed mismatch, distance, interface, signal levels, pinout, and cable types.
- **1.2** Describe hypervisors, virtual machines, and containers.
- **1.3** Troubleshoot IPv4 address configuration, assignment, and public/private subnetting.
- **1.4** Troubleshoot IPv6 address configuration, assignment, and prefix sizing, including unicast and modified EUI-64.
- **1.5** Describe wireless band/channel selection, RF characteristics, security protocols, and interference.
- **1.6** Troubleshoot wired/wireless client connectivity across Windows, macOS, and Linux, including IP settings, reachability, and wireless security parameters.
- **1.7** Troubleshoot DHCPv4 client, server, and relay on IOS devices.

## 2.0 Switching and Network Access — 25%

- **2.1** Configure network infrastructure connectivity: switch-to-switch and switch-to-router; Layer 2/Layer 3 physical interfaces; 802.1Q trunks; Layer 2/Layer 3 LACP EtherChannel; SVIs.
- **2.2** Configure Layer 2 edge-port attributes for desktops, printers, IoT devices, standalone/controller-based APs, VoIP phones, virtualized hosts, and network appliances; include VLAN, PoE, port-channel, and LACP concepts.
- **2.3** Validate network documentation using CDP and LLDP.
- **2.4** Troubleshoot Layer 2/Layer 3 connectivity and device operations using show commands (including show logs), ping, extended ping, traceroute, and packet-capture output.
- **2.5** Configure Rapid PVST+: root bridge/ports, port states and roles, PortFast, root guard, loop guard, and BPDU guard.

## 3.0 IP Routing — 20%

- **3.1** Interpret a routing table to identify a packet's next hop: protocol, prefix/mask, administrative distance, metric, and default route.
- **3.2** Troubleshoot IPv4/IPv6 static routes: default, network, host, and floating static.
- **3.3** Configure single-area OSPFv2 for IPv4 and OSPFv3 for IPv6: neighbor adjacencies (excluding authentication), point-to-point, broadcast DR/BDR, and router ID.
- **3.4** Interpret operational status of HSRP and VRRP.

## 4.0 Network Services and Security — 20%

- **4.1** Configure network devices with local usernames and as AAA clients using TACACS+ and RADIUS for management.
- **4.2** Manage device configuration and software files using secure SFTP/SCP transfers.
- **4.3** Configure NAT/PAT on IOS XE routers.
- **4.4** Diagnose DNS record issues involving A, AAAA, CNAME, MX, NS, and PTR records.
- **4.5** Describe IPsec remote-access and site-to-site VPNs, protocols, and transport modes.
- **4.6** Configure IPv4 standard/extended, numbered/named ACLs.
- **4.7** Configure Layer 2 security: DHCP snooping, Dynamic ARP Inspection, storm control, RA guard, and port security.

## 5.0 AI, Network Operations and Management — 10%

- **5.1** Describe agentic AI in network operations.
- **5.2** Select prompts for generative AI network-operations tasks, considering data classification, output format, persona, and instructions.
- **5.3** Describe device-based, cloud-based, controller-based, automation-based, and infrastructure-as-code network management.
- **5.4** Describe SNMP in network operations.
- **5.5** Use configuration-management mechanisms such as Ansible to execute commands.
- **5.6** Interpret syslog message content, severity levels, and facilities.

## Lab coverage policy

The v2.0 lab roadmap uses Cisco's v2.0 objective IDs and domain structure. It emphasizes troubleshooting and operational validation, not only initial configuration. A lab is marked **Available** only when its guide exists and contains a reproducible exercise.
