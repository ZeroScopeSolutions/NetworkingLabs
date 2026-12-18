# Lab: Site-to-Site VPN Design Worksheet

## Objective
Plan a site-to-site VPN between two simulated sites and document the security and routing requirements.

## Tasks
1. Draw two sites with non-overlapping LAN subnets and an untrusted transit network.
2. Identify peer addresses and protected subnets using documentation-only example values.
3. Choose a supported VPN type and describe the roles of IKE and ESP.
4. Select modern algorithms based on current vendor recommendations; do not use obsolete settings.
5. Document authentication method, traffic selectors, routing, NAT traversal, and firewall requirements.
6. If the simulator supports IPsec, configure the tunnel using its current lab guidance.
7. Verify peer status and protected-subnet reachability.
8. Write a troubleshooting checklist for negotiation, selectors, routes, and policy.

## Safety
Use simulated or authorized endpoints only. Never place real pre-shared keys, private keys, certificates, or credentials in the repository.

## Deliverables
Topology, parameter worksheet with secrets omitted, sanitized configs if applicable, verification output, and troubleshooting notes.
