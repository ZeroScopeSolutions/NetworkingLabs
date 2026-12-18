# VLANs

## Learning objectives
Explain VLANs, create VLANs on a managed switch, assign access ports, and verify segmentation.

## 1. VLAN purpose
A Virtual LAN (VLAN) creates a separate Layer 2 broadcast domain on a switched network. VLANs help separate departments, device roles, and trust zones. Communication between VLANs requires a Layer 3 device and an explicit routing/security design.

## 2. Example VLAN plan
| VLAN | Name | Subnet | Purpose |
|---:|---|---|---|
| 10 | STAFF | 192.168.10.0/24 | Staff endpoints |
| 20 | GUEST | 192.168.20.0/24 | Guest devices |
| 99 | MANAGEMENT | 192.168.99.0/24 | Network management |

Use these example ranges only in an isolated lab.

## 3. Create VLANs (Cisco IOS-style)
```text
enable
configure terminal
vlan 10
 name STAFF
vlan 20
 name GUEST
vlan 99
 name MANAGEMENT
end
show vlan brief
```

## 4. Assign access ports
```text
configure terminal
interface fastEthernet 0/1
 description STAFF-PC
 switchport mode access
 switchport access vlan 10
exit
interface fastEthernet 0/2
 description GUEST-PC
 switchport mode access
 switchport access vlan 20
end
show vlan brief
```
Confirm interface names and syntax for the switch model or simulator.

## 5. Verification
```text
show vlan brief
show interfaces status
show interfaces fastEthernet 0/1 switchport
show mac address-table vlan 10
```

Hosts in different VLANs should not communicate directly at Layer 2. Do not treat VLANs alone as a complete security boundary; use routing policy and firewall controls where required.

## Troubleshooting
- Confirm the VLAN exists and is active.
- Verify the port is in access mode and assigned to the intended VLAN.
- Check link state and host IP/subnet.
- Confirm the trunk path carries the VLAN if traffic crosses switches.
- Check the Layer 3 gateway when inter-VLAN routing is intended.

## Knowledge check
1. What broadcast domain does a VLAN define?
2. Can two different VLANs communicate without Layer 3 routing?
3. What is an access port?
4. Why should guest and management devices be separated?

## Lab
See [Labs](Labs/README.md) for a multi-VLAN switch exercise.
