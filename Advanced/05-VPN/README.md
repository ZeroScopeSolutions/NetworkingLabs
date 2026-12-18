# Virtual Private Networks (VPNs)

## Learning objectives
Explain VPN tunneling, compare common VPN types, understand IPsec building blocks, and document a safe site-to-site design.

## 1. VPN concept
A Virtual Private Network creates a protected logical connection across an underlying network. VPNs can provide confidentiality, integrity, peer authentication, and traffic protection depending on protocol and configuration.

## 2. Common VPN types
- Site-to-site: connects networks through gateways.
- Remote access: connects an individual device to an organization.
- Clientless access: provides controlled application access through a gateway or portal.

## 3. IPsec building blocks
IPsec can use IKE for peer negotiation and key management, and ESP to protect IP traffic. Security associations define negotiated parameters. Modern deployments should use current secure algorithms and vendor recommendations; avoid obsolete or weak cryptographic settings.

## 4. Site-to-site planning
Document:
- Peer identities and public endpoint addresses.
- Local and remote protected subnets.
- Routing method (policy-based or route-based).
- Authentication and approved cryptographic suites.
- NAT traversal requirements.
- Firewall rules and expected traffic.
- Monitoring, key rotation, and recovery procedures.

Use documentation-only example networks in public material. Never publish pre-shared keys, certificates with private keys, or real tunnel secrets.

## 5. Troubleshooting concepts
Check peer reachability, time and certificate validity, IKE negotiation, matching traffic selectors, routing, NAT traversal, firewall policy, and return paths. Use vendor diagnostics and sanitized logs.

## Knowledge check
1. What is the difference between site-to-site and remote-access VPN?
2. What roles do IKE and ESP play?
3. Why must protected subnet definitions match?
4. What sensitive information must never be committed to a repository?

## Lab
See [Labs](Labs/README.md) for a conceptual site-to-site VPN design worksheet. Use only simulated or authorized endpoints.
