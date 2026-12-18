# Advanced Networking Capstone Labs

## Purpose
Combine routing, switching, security, resiliency, IPv4/IPv6, and documentation into a complete simulated enterprise network project.

## Capstone project options
1. **Multi-site enterprise:** connect a headquarters and two branch sites using routed WAN links and documented routing policy.
2. **Redundant campus:** design redundant distribution, access uplinks, first-hop redundancy, and tested failover.
3. **Segmented enterprise:** create user, server, guest, and management zones with explicit inter-zone policy.
4. **Dual-stack network:** deploy IPv4 and IPv6 addressing, routing, DNS, and equivalent security controls.

## Required deliverables
- Requirements brief and assumptions.
- Logical and physical topology.
- IPv4/IPv6 address plan.
- VLAN and security-zone table.
- Device configurations with secrets removed.
- Routing and redundancy explanation.
- Firewall/ACL traffic matrix.
- Verification plan with expected outputs.
- Failure scenarios and recovery notes.
- Troubleshooting log and final reflection.

## Suggested workflow
1. Define scope and success criteria.
2. Draw the topology and plan addressing.
3. Build the Layer 2 foundation.
4. Configure Layer 3 routing.
5. Add services such as DHCP and DNS.
6. Apply security policy.
7. Add resilience and test controlled failures.
8. Validate all required traffic paths.
9. Review documentation and sanitize files before publication.

## Evaluation rubric
| Area | Evidence |
|---|---|
| Design | Requirements, topology, addressing |
| Functionality | Required connectivity and services |
| Routing | Correct routes and documented path selection |
| Security | Least-privilege policy and segmentation |
| Resilience | Controlled failover and recovery |
| Troubleshooting | Clear evidence and method |
| Documentation | Reproducible steps and sanitized configs |

## Safety and scope
Build capstones in Packet Tracer, an isolated virtual lab, or equipment you own or are authorized to administer. Use documentation-only example IP ranges in public examples. Never publish real credentials, keys, customer data, or production network details.

## Submission checklist
- [ ] Topology included
- [ ] Address plan included
- [ ] Configurations sanitized
- [ ] Verification results recorded
- [ ] Failure tests documented
- [ ] Security policy explained
- [ ] README complete
