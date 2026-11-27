# CCNA v2.0 Labs

This is the dedicated lab roadmap for **200-301 CCNA v2.0**. Objective IDs refer to [Objectives.md](../Objectives.md). Use the official [Cisco v2.0 exam topics PDF](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf) as the source of truth.

## Available shared foundation labs

These guides are reusable foundations. They are not a claim that all v2.0 objectives are covered.

| Lab | Topic | Related v2.0 objectives | Status |
|---|---|---|---|
| [01 — Basic LAN Configuration](../../BasicNetworkConfiguration/Lab-01-Basic-LAN-Configuration.md) | Switched LAN, endpoint IPv4, basic switch setup | 1.3, 2.1, 2.2 | Available |
| [02 — IPv4 Addressing and Subnetting](../../BasicNetworkConfiguration/Lab-02-IPv4-Addressing-and-Subnetting.md) | IPv4 subnetting and routed LANs | 1.3, 3.1–3.2 | Available |
| [03 — VLANs and Router-on-a-Stick](../../VLANs-and-Router-on-a-Stick/Lab-03-VLANs-and-Router-on-a-Stick.md) | VLANs, 802.1Q trunking, and inter-VLAN routing | 2.1–2.2, 3.1 | Available |

## Planned v2.0 lab sequence

| Lab | Topic | Objective tags | Status |
|---:|---|---|---|
| 04 | Physical interface, cabling, and link fault diagnosis | 1.1 | Planned |
| 05 | Hypervisors, VMs, and containers | 1.2 | Planned |
| 06 | IPv4/IPv6 addressing fault isolation | 1.3–1.4 | Planned |
| 07 | Wireless RF, bands, channels, and interference | 1.5 | Planned |
| 08 | Wired/wireless endpoint connectivity troubleshooting | 1.6 | Planned |
| 09 | DHCPv4 client/server/relay troubleshooting | 1.7 | Planned |
| 10 | Switch-to-switch and switch-to-router connectivity | 2.1 | Planned |
| 11 | Edge-port profiles: VLAN, PoE, voice, AP, IoT, and hosts | 2.2 | Planned |
| 12 | CDP/LLDP documentation validation | 2.3 | Planned |
| 13 | Layer 2/Layer 3 troubleshooting with show, logs, ping, trace, and captures | 2.4 | Planned |
| 14 | Rapid PVST+ operations and protection features | 2.5 | Planned |
| 15 | IPv4/IPv6 static routing troubleshooting | 3.1–3.2 | Planned |
| 16 | OSPFv2 and OSPFv3 single-area routing | 3.3 | Planned |
| 17 | HSRP and VRRP operational-state interpretation | 3.4 | Planned |
| 18 | Local users, AAA, TACACS+, and RADIUS | 4.1 | Planned |
| 19 | Secure configuration/file transfer with SFTP and SCP | 4.2 | Planned |
| 20 | IOS XE NAT/PAT | 4.3 | Planned |
| 21 | DNS record diagnosis | 4.4 | Planned |
| 22 | IPsec VPN concepts and ACL configuration | 4.5–4.6 | Planned |
| 23 | Layer 2 security: DHCP snooping, DAI, storm control, RA guard, port security | 4.7 | Planned |
| 24 | AI-assisted network operations and safe prompt evaluation | 5.1–5.2 | Planned |
| 25 | Network management models and infrastructure as code | 5.3 | Planned |
| 26 | SNMP, Ansible command execution, and syslog analysis | 5.4–5.6 | Planned |
| 27 | CCNA v2.0 integrated troubleshooting capstone | Cross-domain | Planned |

## v2.0 lab design emphasis

- Start with symptoms and evidence, then isolate the fault before changing configuration.
- Require students to interpret command output, logs, and packet captures.
- Include expected and unexpected outcomes, root-cause notes, and validation after remediation.
- Treat AI output as untrusted advice: validate commands, scope, assumptions, and proposed changes before use.
- Clearly label simulator limitations and provide an alternative analysis exercise where a feature is unavailable.
