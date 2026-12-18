# OSPF

## Learning objectives
Describe link-state routing, understand OSPF neighbor formation, configure a basic single-area OSPF lab, and verify learned routes.

## 1. OSPF overview
Open Shortest Path First (OSPF) is a link-state interior gateway protocol. Routers exchange link-state information, build a link-state database, and run the Shortest Path First algorithm to calculate routes.

OSPF uses areas to support hierarchical design. Area 0 is the backbone area. This lesson focuses on a small single-area lab.

## 2. Neighbor requirements
Common requirements for adjacency include compatible area, matching network type and timers, compatible authentication settings, and valid IP connectivity. Hello/dead timers and other details depend on network type and configuration.

## 3. Example Cisco IOS configuration
```text
router ospf 1
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
```
On another router, use a unique router ID and its connected network statements. The process ID is locally significant on Cisco IOS. The wildcard mask is the inverse of the subnet mask.

Alternative interface-based OSPF configuration is available on many platforms and may be preferred for clarity.

## 4. Verify
```text
show ip ospf neighbor
show ip ospf interface brief
show ip route ospf
show ip protocols
show ip ospf database
```
A neighbor state of FULL generally indicates database synchronization is complete for that adjacency type.

## 5. Troubleshooting
- Confirm IP connectivity on the link.
- Check OSPF is enabled on the intended interface.
- Verify area and network type.
- Check duplicate router IDs.
- Review timers, MTU, authentication, and passive-interface settings.
- Confirm the expected route is present and the remote network has a return path.

## Knowledge check
1. What type of routing protocol is OSPF?
2. What is the purpose of Area 0?
3. What does a router ID identify?
4. Which command displays OSPF neighbors?

## Lab
See [Labs](Labs/README.md) for a two-router single-area OSPF exercise.
