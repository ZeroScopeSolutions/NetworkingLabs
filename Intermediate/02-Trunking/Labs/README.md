# Lab: Configure an 802.1Q Trunk

## Objective
Carry multiple VLANs between two switches using an 802.1Q trunk.

## Requirements
Two managed switches and two or more hosts in Packet Tracer or an isolated lab.

## Tasks
1. Create VLANs 10 and 20 on both switches.
2. Assign one endpoint port on each switch to VLAN 10 and another to VLAN 20.
3. Connect the switches and configure the inter-switch link as a trunk.
4. Explicitly allow VLANs 10 and 20.
5. Configure a consistent native VLAN on both ends if the platform requires it.
6. Verify trunk status and VLAN propagation.
7. Test same-VLAN connectivity across the trunk.

## Verification
Use `show interfaces trunk`, `show vlan brief`, and `show interfaces <interface> switchport`.

## Deliverables
Topology, sanitized configs, trunk output, and successful/failed connectivity observations.
