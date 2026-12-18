# IPv6

## Learning objectives
Read IPv6 addresses, understand prefix notation and address types, and explain Neighbor Discovery, SLAAC, DHCPv6, and dual-stack operation.

## 1. IPv6 address format
IPv6 uses 128-bit addresses written as eight groups of hexadecimal digits separated by colons. Leading zeros in a group may be omitted, and one consecutive run of zero groups may be compressed using `::` once.

Example: `2001:0db8:0000:0000:0000:0000:0000:0010` can be written as `2001:db8::10`.

The documentation prefix `2001:db8::/32` is reserved for examples and should not be used as a real public allocation.

## 2. Address types
- Global unicast: globally routable unicast space.
- Unique local: private-like addressing, commonly from `fc00::/7`.
- Link-local: `fe80::/10`, used on a local link.
- Multicast: `ff00::/8`.
- Loopback: `::1/128`.
- Unspecified: `::/128`.

IPv6 does not use broadcast addresses; multicast provides group delivery.

## 3. Prefixes
A prefix such as `2001:db8:10:1::/64` identifies the network portion. /64 is common for LAN subnets, although other prefix lengths are used for specific purposes. Follow the organization's address plan and provider allocation.

## 4. Neighbor Discovery
IPv6 Neighbor Discovery (ND), using ICMPv6, supports router discovery, address resolution, reachability detection, and related functions. Do not indiscriminately block ICMPv6; required messages support normal IPv6 operation.

## 5. SLAAC and DHCPv6
- SLAAC allows hosts to form addresses using router advertisements.
- Stateless DHCPv6 can provide additional configuration such as DNS.
- Stateful DHCPv6 can assign addresses and configuration information.

The exact combination depends on router advertisements and network policy.

## 6. Useful commands
Windows:
```powershell
ipconfig /all
ping -6 <ipv6-address>
tracert -6 <ipv6-address>
```
Linux:
```bash
ip -6 addr
ip -6 route
ping -6 <ipv6-address>
tracepath6 <ipv6-address>
```
Cisco IOS:
```text
show ipv6 interface brief
show ipv6 route
show ipv6 neighbors
```

## 7. Dual stack
Dual stack runs IPv4 and IPv6 together. Plan addressing, DNS, routing, security controls, monitoring, and troubleshooting for both protocol families. IPv6 should receive security policy equivalent to IPv4.

## Knowledge check
1. How many bits are in an IPv6 address?
2. What does `::` represent?
3. What is the purpose of a link-local address?
4. How does Neighbor Discovery differ from ARP?
5. Why should ICMPv6 not be blocked indiscriminately?

## Lab
See [Labs](Labs/README.md) for an IPv6 addressing and neighbor discovery exercise.
