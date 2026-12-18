# Basic Routing

## Learning objectives
Understand how routers connect IP networks, read a routing table, configure basic interfaces, and test traffic between two subnets.

## 1. Routing overview
A router forwards IP packets between networks. It examines the destination IP address, finds the most specific matching route, and forwards the packet toward the next hop or outgoing interface.

A directly connected route appears when an interface is configured with an address and is operational. Static routes are manually configured; dynamic routing protocols exchange route information.

## 2. Example two-LAN topology
- R1 G0/0: 192.168.10.1/24
- R1 G0/1: 192.168.20.1/24
- PC-A: 192.168.10.10/24, gateway 192.168.10.1
- PC-B: 192.168.20.10/24, gateway 192.168.20.1

This is a single-router lab. Use a simulator or isolated equipment.

## 3. Generic Cisco IOS interface configuration
```text
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
 description LAN-10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
interface gigabitEthernet 0/1
 description LAN-20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
end
copy running-config startup-config
```

Interface names differ across platforms. Do not paste this into a live network without reviewing the design.

## 4. Verify routing
```text
show ip interface brief
show ip route
show interfaces
ping 192.168.20.10
```

Expected route table entries include connected (`C`) and local (`L`) routes for each active interface network.

## 5. Static route example
If R1 needs to reach a remote network 192.168.30.0/24 through next-hop 10.0.0.2:
```text
ip route 192.168.30.0 255.255.255.0 10.0.0.2
```
The next hop must be reachable. A route does not create connectivity if the physical path, return route, or security policy is missing.

## 6. Troubleshooting sequence
1. Check interface state and addressing.
2. Verify each host's IP, mask, and gateway.
3. Ping the local gateway.
4. Inspect the router routing table.
5. Check the remote host and its return path.
6. Check ACLs or firewall policy if routing is correct but traffic fails.

## Knowledge check
1. What is a directly connected route?
2. What is the purpose of a default gateway on a PC?
3. How does a router choose among overlapping routes?
4. Why is a return route important?

## Practice
Complete the [basic routing lab](Labs/README.md) and document the route table before and after adding a static route.
