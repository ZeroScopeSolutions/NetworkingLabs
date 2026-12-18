# Lab: Create and Verify VLANs

## Objective
Create staff and guest VLANs, assign access ports, and verify Layer 2 isolation.

## Topology
Two PCs connected to one managed switch.

## Address plan
VLAN 10 STAFF: 192.168.10.0/24. VLAN 20 GUEST: 192.168.20.0/24.

## Tasks
1. Create VLANs 10 and 20 with descriptive names.
2. Assign one switch access port to each VLAN.
3. Connect one PC to each port and assign addresses in the corresponding subnet.
4. Verify VLAN membership and port status.
5. Test same-VLAN connectivity by adding a second host to VLAN 10.
6. Observe that VLAN 10 and VLAN 20 do not communicate at Layer 2 without routing.

## Verification
Use `show vlan brief`, `show interfaces status`, and `show mac address-table`.

## Deliverables
Sanitized switch configuration, VLAN table, topology, and test results.
