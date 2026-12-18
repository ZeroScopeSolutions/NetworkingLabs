# Lab: Static and Default Routing

## Objective
Connect three routers using static routes and a default route in a simulated topology.

## Tasks
1. Build three routers in a line with one LAN behind each edge router.
2. Assign unique /30 point-to-point link subnets and unique LAN subnets.
3. Configure interface addresses and enable links.
4. Add static routes for remote LANs.
5. Configure a default route on an edge router toward its upstream neighbor where appropriate.
6. Verify routes and test end-to-end traffic.
7. Remove one route in the simulator and observe the impact, then restore it.

## Verification
Use `show ip route`, `show ip interface brief`, ping, and traceroute.

## Deliverables
Topology, addressing table, sanitized configs, route tables, and test results.
