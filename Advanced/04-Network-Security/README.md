# Network Security

## Learning objectives
Apply defense-in-depth to network design, protect management access, segment trust zones, and build a basic security review checklist.

## 1. Security principles
- Least privilege: allow only required access.
- Defense in depth: use multiple complementary controls.
- Segmentation: limit unnecessary communication between zones.
- Secure management: isolate and protect administrative interfaces.
- Visibility: collect logs and monitor meaningful events.
- Resilience: prepare for failures and recovery.

## 2. Segmentation
Common zones include user endpoints, servers, guests, management, voice, IoT, and externally exposed services. Define required flows between zones and deny unnecessary paths. VLANs provide Layer 2 separation; routing ACLs and firewalls enforce policy between zones.

## 3. Management-plane protection
- Use dedicated management networks where practical.
- Prefer SSH and secure management protocols over cleartext protocols.
- Use centralized AAA where available.
- Restrict management sources with explicit policy.
- Use unique administrator accounts and strong authentication.
- Keep device software and configuration backups current.
- Disable unused services and ports.

## 4. Logging and monitoring
Centralize relevant authentication, configuration, firewall, routing, and system events. Synchronize time using a trusted time source. Protect logs from unauthorized modification and define retention according to policy.

## 5. Secure configuration review
Review device inventory, firmware/software versions, exposed services, management access, ACLs, unused interfaces, SNMP configuration, backups, and administrative roles. Do not publish real secrets, private addresses that reveal sensitive topology, or production configuration details.

## 6. Incident response basics
Preserve relevant logs, identify affected systems, follow the organization's escalation process, contain only within authorized scope, and document actions. Avoid destructive changes before evidence and impact are understood.

## Knowledge check
1. Why is segmentation useful?
2. What is the management plane?
3. Why should device clocks be synchronized?
4. Why are VLANs not a complete security solution?

## Lab
See [Labs](Labs/README.md) for a segmented network policy review in a simulated environment.
