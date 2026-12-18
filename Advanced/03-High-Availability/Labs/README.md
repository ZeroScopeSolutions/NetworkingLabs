# Lab: First-Hop Gateway Failover

## Objective
Configure two simulated gateways to provide a virtual default gateway and test controlled failover.

## Requirements
Packet Tracer or isolated Cisco-compatible devices that support HSRP or VRRP.

## Tasks
1. Build a LAN with two gateway devices and one client.
2. Assign unique interface IPs and a shared virtual gateway address.
3. Configure the selected first-hop redundancy protocol on both peers.
4. Set and document priority/preemption behavior.
5. Verify active/standby or master/backup state.
6. Run a continuous lab ping, then disable the active peer's LAN interface in the simulator.
7. Record packet impact and recovery behavior.
8. Restore the interface and observe role recovery.

## Verification
Use platform-specific redundancy status commands and client connectivity tests.

## Deliverables
Topology, sanitized configs, state outputs, failover timeline, and analysis of shared failure domains.
