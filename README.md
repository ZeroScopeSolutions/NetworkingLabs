# ZeroScope Solutions | Networking Labs

![Networking](https://img.shields.io/badge/Networking-Labs-blue)
![Cisco](https://img.shields.io/badge/Reference-CCNA%20200--301-green)
![Versions](https://img.shields.io/badge/Blueprints-v1.1%20%7C%20v2.0-blueviolet)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

Welcome to **ZeroScope Solutions Networking Labs**: a hands-on networking portfolio aligned to two separately maintained Cisco CCNA exam blueprints.

## Choose your exam version

| Track | Blueprint | Domain structure | Lab roadmap |
|---|---|---|---|
| **[CCNA v1.1](CCNA-v1.1/README.md)** | 200-301 v1.1 | Six domains | [v1.1 labs](CCNA-v1.1/Labs/README.md) |
| **[CCNA v2.0](CCNA-v2.0/README.md)** | 200-301 v2.0 | Five domains | [v2.0 labs](CCNA-v2.0/Labs/README.md) |

**Do not mix objective numbering between versions.** Each track has its own objective map, domain weighting, and lab sequence. Shared foundation labs are linked from both tracks and are explicitly identified as shared.

## Official Cisco references

- [Cisco CCNA exam topics landing page](https://learningnetwork.cisco.com/s/ccna-exam-topics)
- [200-301 CCNA v1.1 official blueprint (PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301-CCNA-v1.1.pdf)
- [200-301 CCNA v2.0 official blueprint (PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf)
- [Cisco CCNA certification page and exam transition details](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html)

Cisco's published certification page states that v1.1 testing ends February 2, 2027, and v2.0 testing begins February 3, 2027. Always verify dates and objectives on Cisco's site before scheduling or studying for a specific exam version.

## Labs\n\nBrowse the central [Labs section](Labs/README.md) for the hands-on exercises, networking fundamentals, recommended order, and links to each lab guide.\n\n### Available labs

| Lab | Topic | Status |
|---|---|---|
| [01 — Basic LAN Configuration](BasicNetworkConfiguration/Lab-01-Basic-LAN-Configuration.md) | Switched LAN and endpoint IPv4 | Available |
| [02 — IPv4 Addressing and Subnetting](BasicNetworkConfiguration/Lab-02-IPv4-Addressing-and-Subnetting.md) | IPv4 subnetting and basic routing | Available |\n| [03 — VLANs and Router-on-a-Stick](VLANs-and-Router-on-a-Stick/Lab-03-VLANs-and-Router-on-a-Stick.md) | VLANs, 802.1Q trunking, and inter-VLAN routing | Available |

These labs are foundational and are mapped to relevant objectives in each version's lab roadmap. They do not constitute full coverage of any exam domain.

## Repository structure

```text
ZeroScopeSolutionsNetworkingLabs/
├── CCNA-v1.1/
│   ├── Objectives.md
│   ├── README.md
│   └── Labs/
│       └── README.md
├── CCNA-v2.0/
│   ├── Objectives.md
│   ├── README.md
│   └── Labs/
│       └── README.md
├── Labs/
│   └── README.md
├── BasicNetworkConfiguration/
│   ├── Basic.md
│   ├── Lab-01-Basic-LAN-Configuration.md
│   └── Lab-02-IPv4-Addressing-and-Subnetting.md
├── Resources/
├── Topologies/
└── README.md
```

## Lab documentation standard

Every completed lab should include:

1. Cisco exam version and objective IDs.
2. Scenario, objectives, prerequisites, and equipment.
3. Logical topology and device/interface map.
4. Addressing plan and configuration requirements.
5. Step-by-step build or troubleshooting tasks.
6. Verification commands, sample outputs, and expected results.
7. Troubleshooting notes and challenge questions.
8. Completion checklist and simulator limitations.

## Tools

| Tool | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation and configuration practice |
| Wireshark | Packet capture and protocol analysis |
| Cisco IOS/IOS XE CLI | Device configuration and verification |
| Linux and Windows clients | Endpoint configuration and troubleshooting |
| Python, JSON, REST tools | Automation and API exercises |

## Safety and scope

Use the labs only in Packet Tracer, your own lab, or a network you are explicitly authorized to administer. Use fictional addressing and practice credentials in examples. Treat configuration changes and AI-generated suggestions as untrusted until reviewed and validated.

---

**ZeroScope Solutions**  
*Stay Curious. Stay Sharp. Stay Secure.*

Website: https://zeroscopesolutions.com
