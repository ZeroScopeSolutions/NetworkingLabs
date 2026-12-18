# Enterprise Network Design

## Learning objectives
Develop a requirements-driven network design, understand hierarchical architecture, and document addressing, resilience, security, and operations.

## 1. Start with requirements
Gather user count, applications, traffic patterns, availability needs, physical locations, wireless coverage, compliance constraints, growth expectations, budget, and support capabilities. Separate mandatory requirements from preferences.

## 2. Hierarchical campus model
A common campus design separates:
- Access: endpoint connectivity and edge policy.
- Distribution: aggregation, Layer 3 boundaries, policy, and resiliency.
- Core: high-speed transport between distribution blocks.

Smaller environments may use a collapsed core. The correct design depends on scale, failure domains, and operational needs.

## 3. Addressing and segmentation
Create a documented IPv4/IPv6 plan. Allocate prefixes by site, function, and growth requirements. Define VLANs and security zones for users, servers, voice, guests, IoT, and management. Avoid overlapping subnets and keep routing summaries aligned with actual reachability.

## 4. Resilience
Consider redundant switches, links, power, routing paths, and provider circuits. Identify shared failure domains. Define expected failover behavior and test it in a controlled environment.

## 5. Security architecture
Use segmentation, least-privilege access, secure management, centralized identity, firewall policy, monitoring, patching, and configuration backups. Document permitted flows between zones.

## 6. Operations
Design for monitoring, logging, time synchronization, configuration management, asset inventory, change control, capacity planning, and incident response. A network that cannot be monitored or safely changed is difficult to operate.

## 7. Design deliverables
- Requirements and assumptions.
- Logical and physical diagrams.
- Addressing and VLAN tables.
- Routing and redundancy design.
- Security zones and traffic matrix.
- Hardware/interface inventory.
- Implementation phases and rollback plan.
- Verification and acceptance tests.
- Operational runbook.

## Knowledge check
1. What are the roles of access, distribution, and core?
2. Why document assumptions?
3. What is a shared failure domain?
4. Why include rollback and acceptance tests?

## Lab
See [Labs](Labs/README.md) for a small enterprise campus design project.
