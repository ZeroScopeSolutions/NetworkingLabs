# High Availability

## Learning objectives
Understand gateway, link, and device redundancy; compare first-hop redundancy protocols; and plan safe failover tests.

## 1. Availability concepts
High availability reduces service interruption through redundancy, fault detection, and recovery. Redundancy alone does not guarantee availability: shared power, shared upstream links, configuration errors, and common failure domains can still cause outages.

## 2. First-hop redundancy
HSRP, VRRP, and GLBP provide gateway redundancy concepts:
- HSRP: Cisco-developed first-hop redundancy protocol.
- VRRP: standards-based virtual router redundancy protocol.
- GLBP: gateway load-balancing protocol associated with Cisco environments.

A virtual gateway address is shared by participating routers. Hosts use the virtual address as their default gateway.

## 3. HSRP concept example
Cisco IOS-style syntax varies by release:
```text
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
```
Configure a compatible peer with the same group and virtual IP, a unique real interface IP, and an appropriate priority. Validate preemption and tracking behavior for the selected platform.

## 4. Link and device resilience
- Use redundant uplinks with a loop-prevention design.
- Consider LACP EtherChannel where supported and appropriate.
- Separate redundant devices across power and physical failure domains.
- Monitor interface health and upstream reachability.
- Document routing and gateway failover dependencies.

## 5. Verification and testing
```text
show standby brief
show interfaces status
show etherchannel summary
show spanning-tree
show ip route
```
In an isolated lab, test loss and restoration of a member link or active gateway. Record convergence time and packet impact. Do not simulate outages on production infrastructure without an approved test plan.

## Knowledge check
1. What problem does a first-hop redundancy protocol solve?
2. Why is physical diversity important?
3. What is preemption?
4. Why should failover be tested in both directions?

## Lab
See [Labs](Labs/README.md) for a dual-gateway failover exercise.
