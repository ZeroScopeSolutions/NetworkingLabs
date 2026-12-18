# Switching Resilience: STP and EtherChannel

## Learning objectives
Understand Layer 2 loop risks, describe Spanning Tree Protocol, and explain link aggregation with LACP.

## 1. Why loops matter
Redundant Layer 2 paths can create switching loops. Ethernet frames do not have a Layer 3 TTL, so loops can cause broadcast storms, duplicate frames, and unstable MAC learning.

## 2. Spanning Tree Protocol
STP prevents Layer 2 loops by calculating a loop-free logical topology and placing redundant ports into a non-forwarding state. Rapid PVST+ and RSTP are common variants depending on platform.

A root bridge is elected using bridge ID, which includes bridge priority and MAC address. Lower bridge ID wins.

Useful Cisco IOS checks:
```text
show spanning-tree
show spanning-tree vlan 10
show spanning-tree root
```

## 3. Edge protections
PortFast (or edge-port behavior) allows an endpoint-facing port to transition quickly to forwarding. BPDU Guard can disable an edge port if it receives a BPDU, helping protect against an unexpected switch connection. Use these features only on appropriate endpoint-facing ports.

Example:
```text
interface range fastEthernet 0/1-20
 spanning-tree portfast
 spanning-tree bpduguard enable
```
Syntax varies by switch family.

## 4. EtherChannel and LACP
EtherChannel combines multiple physical links into one logical link for increased aggregate capacity and link resilience. LACP is a standards-based negotiation protocol (IEEE 802.1AX; formerly 802.3ad).

Example:
```text
interface range gigabitEthernet 0/1-2
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
```
Both ends must have compatible speed, duplex, VLAN, trunk, and channel settings.

## 5. Verify
```text
show etherchannel summary
show interfaces port-channel 1
show spanning-tree
show logging
```

## Troubleshooting
- Inspect STP root and port roles.
- Check for unexpected topology changes.
- Confirm channel members have compatible settings.
- Verify LACP state and bundle membership.
- Check physical errors and counters.
- Change one variable at a time in a controlled lab.

## Knowledge check
1. What network problem does STP prevent?
2. How is the root bridge selected?
3. What is BPDU Guard designed to do?
4. What does LACP negotiate?

## Lab
See [Labs](Labs/README.md) for a redundant switch topology and LACP exercise.
