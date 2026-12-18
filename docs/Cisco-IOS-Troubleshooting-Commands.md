# Cisco IOS / IOS XE Troubleshooting Command Reference

A practical command library for Cisco-style Layer 2 and Layer 3 switches and routers. Most commands below are read-only show commands. Exact availability and output vary by model, software release, and license.

**Shortcut:** IOS accepts unambiguous command abbreviations. For example, `sh ip int brief` is commonly accepted as `show ip interface brief`. Learn the full command so its purpose is clear.

## 1. Quick health check

Run these first and save the output before changing configuration:

    show version
    show inventory
    show running-config
    show startup-config
    show interfaces status
    show interfaces counters errors
    show ip interface brief
    show vlan brief
    show interfaces trunk
    show mac address-table
    show spanning-tree
    show etherchannel summary
    show ip route
    show arp
    show logging

Not every command applies to every device. An L2-only switch may not have an IP routing table.

## 2. Device, software, and configuration

| Command | What it helps verify |
|---|---|
| show version | Model, IOS/IOS XE version, uptime, image, memory, reload reason |
| show inventory | Hardware modules and product identifiers |
| show running-config | Active configuration |
| show startup-config | Configuration saved for next boot |
| show boot | Boot variables and image selection, where supported |
| show clock | Device clock |
| show logging | System messages, link changes, errors, recent events |
| show users | Active terminal sessions |
| show processes cpu | CPU utilization and processes |
| show memory | Memory use, where supported |
| show license summary | License state and feature entitlements on supported platforms |

**Troubleshooting use:** Check uptime and reload reason if the device restarted. Compare running and startup configuration if changes appear lost. Review logs around the time the issue began.

## 3. Layer 1: physical interface checks

| Command | What it helps verify |
|---|---|
| show interfaces status | Port status, VLAN, duplex, speed, port type |
| show interfaces | Link state, line protocol, speed/duplex, counters, errors |
| show interfaces [interface] | Details and counters for one interface |
| show interfaces counters errors | CRC, input, output, and other interface errors |
| show power inline | PoE state and power draw on PoE-capable switches |
| show environment all | Fans, temperature, and power on supported hardware |

Look for interface down/down, err-disabled, frequent flaps, CRC/input errors, output drops, speed/duplex mismatch, or PoE faults.

Next steps: Check cable, transceiver, patch panel, endpoint power, interface configuration, and peer port. Do not assume a shutdown interface is a hardware fault; inspect its configuration and change history.

## 4. Layer 2: VLANs, MAC learning, trunks, and loops

| Command | What it helps verify |
|---|---|
| show vlan brief | VLAN existence, status, access-port membership |
| show vlan id [vlan-id] | Details for one VLAN, where supported |
| show interfaces switchport | Administrative and operational switchport mode |
| show interfaces [interface] switchport | Access VLAN, trunk mode, native VLAN |
| show interfaces trunk | Active trunks, native VLAN, allowed and forwarding VLANs |
| show mac address-table | Learned MAC addresses and associated VLAN/port |
| show mac address-table dynamic | Dynamically learned MAC entries |
| show spanning-tree | STP root, roles, states, timers |
| show spanning-tree vlan [vlan-id] | STP state for one VLAN |
| show spanning-tree blockedports | STP-blocked ports, where supported |
| show etherchannel summary | Port-channel state and bundled member ports |
| show lacp neighbor | LACP peer information, where supported |
| show cdp neighbors | Cisco neighbor discovery |
| show cdp neighbors detail | Neighbor platform, management address, and port |
| show lldp neighbors | LLDP neighbor discovery |
| show lldp neighbors detail | Detailed LLDP neighbor information |

Look for a VLAN missing on one switch, access port in the wrong VLAN, trunk not operational, VLAN absent from allowed/active/forwarding lists, native VLAN mismatch, MAC learned on an unexpected port, STP blocking, or EtherChannel members not bundled.

## 5. Layer 3: interfaces, gateways, and routing

| Command | What it helps verify |
|---|---|
| show ip interface brief | IPv4 address and interface/protocol state |
| show interfaces vlan [vlan-id] | SVI state and counters |
| show ip interface | IP settings, ACLs, helper addresses, interface details |
| show ip route | Routing table, connected/static/dynamic routes, next hops |
| show ip route [destination] | Best route selected for a destination |
| show ip protocols | Enabled routing protocols and advertised networks |
| show arp | IPv4-to-MAC neighbor mappings |
| show ip arp | ARP table on platforms that support this form |
| show ip cef | Cisco Express Forwarding information |
| show ipv6 interface brief | IPv6 address and interface state |
| show ipv6 route | IPv6 routing table |
| show ipv6 neighbors | IPv6 Neighbor Discovery cache |

Look for missing SVI address, SVI down/down, interface shutdown, missing connected route, missing default route, incorrect next hop, missing return route, or unresolved ARP.

**Important:** On many multilayer switches, an SVI may remain down until the VLAN exists and at least one active Layer 2 port in that VLAN is up and forwarding. Platform behavior can vary.

## 6. Routing protocol checks

### OSPF

    show ip ospf
    show ip ospf neighbor
    show ip ospf interface brief
    show ip ospf interface
    show ip ospf database
    show ip route ospf
    show ip protocols

Check neighbor state, area, router ID, timers, network type, authentication, MTU, interface state, and whether expected routes are installed.

### EIGRP (where supported)

    show ip eigrp neighbors
    show ip eigrp topology
    show ip protocols
    show ip route eigrp

Check neighbor adjacency, AS/process settings, K-values, passive interfaces, and route advertisements.

### BGP (where supported and licensed)

    show ip bgp summary
    show ip bgp
    show ip bgp neighbors
    show ip route bgp

Check peer state, advertised/received prefixes, policy, next-hop reachability, and route selection. BGP features can depend on platform and license.

## 7. Security and access policy

| Command | What it helps verify |
|---|---|
| show access-lists | ACL entries and match counters |
| show ip access-lists | IPv4 ACLs and hit counts |
| show port-security | Port-security status |
| show port-security interface [interface] | Violation count, secure MAC state, port status |
| show authentication sessions | 802.1X/MAB session state, where supported |
| show ip dhcp snooping | DHCP snooping status and VLANs, where supported |
| show ip dhcp snooping binding | DHCP snooping bindings |
| show ip arp inspection | Dynamic ARP Inspection status, where supported |

Check ACL direction and order, implicit deny, port-security violations, authentication state, and trust boundaries. Avoid removing security controls just to make a test pass; determine the intended policy first.

## 8. Network services and NAT

    show ip dhcp pool
    show ip dhcp binding
    show ip dhcp server statistics
    show ip nat translations
    show ip nat statistics
    show access-lists
    show running-config | section dhcp
    show running-config | section nat

Use these to review DHCP pool utilization, leases, server counters, NAT translations, and the ACLs used by NAT. Some commands are router- or platform-specific.

Client-side checks:
- Windows: ipconfig /all, ipconfig /renew, nslookup [name]
- Linux: ip addr, ip route, resolvectl status, dig [name]

## 9. A practical troubleshooting sequence

### A. User reports no network access
1. Check endpoint address, subnet mask/prefix, gateway, and DNS.
2. Check switch port: show interfaces status.
3. Check interface errors: show interfaces counters errors.
4. Check access VLAN: show vlan brief and show interfaces [interface] switchport.
5. Check MAC learning: show mac address-table.
6. Test the local gateway.
7. Check SVI/router interface: show ip interface brief.
8. Check route selection: show ip route.
9. Check ACLs and firewall policy.
10. Test DNS separately from IP reachability.

### B. One VLAN cannot reach another VLAN
1. Verify both VLANs exist: show vlan brief.
2. Verify access ports are assigned correctly.
3. Verify trunk state and allowed VLANs: show interfaces trunk.
4. Verify SVI/subinterface state: show ip interface brief.
5. Verify multilayer switching is enabled where required and supported.
6. Verify routes: show ip route.
7. Verify ACLs: show access-lists.
8. Verify return path and host default gateways.

### C. A trunk is not passing traffic
1. Check physical link state and errors.
2. Check operational switchport mode.
3. Check both ends' trunk settings.
4. Compare native VLAN and allowed VLAN list.
5. Confirm the VLAN exists and is active on both switches.
6. Check STP state for the VLAN.
7. Check EtherChannel consistency if the trunk is part of a port-channel.

### D. OSPF routes are missing
1. Check interface state and addressing.
2. Check OSPF process and router ID.
3. Check neighbors: show ip ospf neighbor.
4. Check area, timers, network type, MTU, and authentication.
5. Check advertised networks and passive-interface settings.
6. Check the LSDB and routing table.
7. Check route filters, redistribution, and next-hop reachability.

### E. Link is up but performance is poor
1. Check interface errors, drops, speed, and duplex.
2. Check channel member consistency and utilization.
3. Check CPU and platform health.
4. Check congestion, QoS policy, and oversubscribed uplinks.
5. Compare performance at multiple points to isolate the segment.

## 10. Interpret tests carefully
- Ping failure does not always prove a host is down; ICMP may be filtered.
- Successful ping does not prove an application is healthy.
- Traceroute may show incomplete hops when intermediate devices do not respond.
- DNS and ARP caches can affect observations.
- Compare results from more than one point when possible.

## 11. Troubleshooting record template

Record date/time, device hostname, user-visible symptom, scope, recent changes, commands run, relevant output, hypothesis, test result, root cause, corrective action, verification, and prevention steps.

Sanitize output before publishing. Remove passwords, keys, tokens, customer identifiers, and sensitive internal topology details.

## 12. Lab practice

Use the [Intermediate troubleshooting lab](../Intermediate/10-Troubleshooting/Labs/README.md). Practice one fault at a time in Packet Tracer or an isolated lab, collect evidence before and after the fix, and restore the baseline at the end.
