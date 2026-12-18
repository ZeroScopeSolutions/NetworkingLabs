# VLAN Trunking

## Learning objectives
Explain 802.1Q tagging, configure a switch trunk, control allowed VLANs, and troubleshoot trunk mismatches.

## 1. Access links and trunks
An access port normally carries traffic for one data VLAN. A trunk carries traffic for multiple VLANs between network devices. IEEE 802.1Q inserts a VLAN tag into Ethernet frames so the receiving switch can identify the VLAN.

## 2. Native VLAN
On an 802.1Q trunk, the native VLAN is commonly used for untagged frames. Both ends should use a consistent native VLAN. Avoid using the default VLAN for sensitive or management traffic; follow a documented design.

## 3. Configure a trunk (Cisco IOS-style)
```text
configure terminal
interface gigabitEthernet 0/1
 description TRUNK-TO-SW2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
 switchport trunk native vlan 999
 no shutdown
end
```
Some switch families require a trunk encapsulation command; many modern models support only 802.1Q. VLAN 999 must exist if used as a native VLAN in the lab.

## 4. Verify
```text
show interfaces trunk
show interfaces gigabitEthernet 0/1 switchport
show vlan brief
show spanning-tree
```

## 5. Common problems
- Trunk not operational: check both ends and platform-specific negotiation behavior.
- VLAN missing from allowed list: add it only when required by the design.
- Native VLAN mismatch: configure matching native VLANs and inspect logs.
- VLAN not created: create it where required by the switch platform and management model.
- Incorrect cabling or interface: confirm the physical link and interface state.

## Security considerations
Explicitly define allowed VLANs instead of carrying every VLAN by default. Disable unused ports and place them in an unused VLAN according to the network's policy. Do not rely on a native VLAN setting as a standalone security control.

## Knowledge check
1. What problem does an 802.1Q tag solve?
2. What is a native VLAN?
3. Why should trunks use an explicit allowed VLAN list?
4. What can happen when native VLAN settings differ?

## Lab
See [Labs](Labs/README.md) to connect two switches and verify VLAN propagation.
