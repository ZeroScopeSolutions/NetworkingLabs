# Lab: Single-Area OSPF

## Objective
Form OSPF adjacencies and exchange routes between two or three routers in Area 0.

## Tasks
1. Build a small routed topology with a LAN behind each router.
2. Assign unique router IDs and interface addresses.
3. Enable OSPF process 1 and advertise only the intended lab networks into Area 0.
4. Verify neighbor state and learned routes.
5. Test end-to-end reachability.
6. Change one lab parameter at a time (for example, area ID on one link) and observe adjacency behavior.
7. Restore the correct setting and confirm recovery.

## Verification
Use `show ip ospf neighbor`, `show ip route ospf`, and `show ip protocols`.

## Deliverables
Topology, addressing plan, sanitized configurations, neighbor output, route table, and troubleshooting notes.
