# Lab: IPv6 Addressing and Neighbor Discovery

## Objective
Configure IPv6 addresses in a simulated LAN, inspect neighbor discovery, and verify IPv6 routing.

## Tasks
1. Build two IPv6-capable hosts connected to a switch and router.
2. Use a documentation prefix such as 2001:db8:10::/64 for the lab LAN.
3. Configure router and host addresses, or enable SLAAC if supported.
4. Verify link-local and global addresses.
5. Ping between hosts and inspect the IPv6 neighbor table.
6. Inspect router advertisements and Neighbor Solicitation/Advertisement messages where the simulator supports them.
7. Add a second routed subnet and verify IPv6 routing.
8. Confirm ICMPv6 required for normal operation is not indiscriminately blocked.

## Verification
Use `ip -6 addr`, `ip -6 route`, `ping -6`, and platform-specific IPv6 neighbor commands.

## Deliverables
Address plan, topology, neighbor table, route table, and explanation of SLAAC and Neighbor Discovery.
