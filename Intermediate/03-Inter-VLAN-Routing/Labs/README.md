# Lab: Inter-VLAN Routing

## Objective
Allow selected traffic between two VLANs using router-on-a-stick or a Layer 3 switch.

## Address plan
VLAN 10: 192.168.10.0/24, gateway 192.168.10.1. VLAN 20: 192.168.20.0/24, gateway 192.168.20.1.

## Tasks
1. Create VLANs 10 and 20 and assign endpoint access ports.
2. Configure the trunk to the router or configure a Layer 3 switch.
3. Configure gateway subinterfaces or SVIs.
4. Set host IP addresses and default gateways.
5. Verify the Layer 3 interfaces and routing table.
6. Test connectivity between VLANs.
7. Add a narrowly scoped lab ACL and verify the intended permitted and denied traffic.

## Verification
Use `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, and `show ip route`.

## Deliverables
Topology, address plan, sanitized configs, verification output, and a traffic-flow explanation.
