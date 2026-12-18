# Lab: Configure PAT for a Private LAN

## Objective
Observe address translation for multiple private lab hosts sharing one simulated outside IPv4 address.

## Scope
Use Packet Tracer or an isolated virtual topology with documentation/example addresses only.

## Tasks
1. Create an inside LAN and an upstream simulated network.
2. Configure the router's inside and outside interfaces.
3. Create a standard ACL matching only the lab's inside subnet.
4. Configure PAT overload using the outside interface.
5. Generate traffic from two inside hosts.
6. Inspect translations and counters.
7. Remove or correct one ACL match in the lab and observe the effect, then restore the intended policy.

## Verification
Use `show ip nat translations`, `show ip nat statistics`, and `show access-lists`.

## Deliverables
Topology, sanitized config, translation output, and explanation of how PAT distinguishes sessions.
