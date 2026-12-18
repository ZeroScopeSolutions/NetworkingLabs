# Basic Ethernet Switching

An Ethernet switch connects devices in a local area network (LAN). A Layer 2 switch forwards Ethernet frames using its MAC address table.

## 1. Connect devices

A basic lab can contain:

- One Cisco switch.
- Two PCs.
- Ethernet cables connecting each PC to a switch access port.

When both PCs are connected to the same VLAN and have compatible IP addressing, they can communicate through the switch.

## 2. Understand switchport behavior

A typical access port carries traffic for one VLAN. VLANs logically separate Layer 2 broadcast domains.

On a switch where VLAN 1 is used for a simple introductory lab, ports may already be access ports in VLAN 1 by default. Verify the platform configuration rather than assuming.

Example configuration for two ports:

```text
enable
configure terminal
interface range gigabitEthernet 1/0/1 - 2
switchport mode access
no shutdown
end
```

Interface range syntax and interface names vary by platform. Some switches use FastEthernet interfaces or a different numbering format.

## 3. Verify port status and MAC learning

```text
show interfaces status
show vlan brief
show mac address-table
```

Generate traffic between the PCs, then check the MAC address table. The switch learns source MAC addresses on the ports where frames arrive.

## 4. Assign example PC addresses

For a simple isolated lab:

| Device | IP address | Subnet mask |
|---|---|---|
| PC-A | 192.168.1.10 | 255.255.255.0 |
| PC-B | 192.168.1.11 | 255.255.255.0 |

No default gateway is required for these two PCs to communicate with each other on the same subnet.

## 5. Test connectivity

From PC-A, ping PC-B:

```text
ping 192.168.1.11
```

If the ping fails, verify cabling, interface status, VLAN membership, IP addresses, and host firewall settings.

## Practice

1. Connect two PCs to a switch.
2. Assign each PC an address in the same subnet.
3. Verify switch port status.
4. Ping from one PC to the other.
5. Inspect the MAC address table after generating traffic.

## Key takeaway

A Layer 2 switch learns source MAC addresses and forwards frames within VLANs. IP addressing is configured on the end devices; a basic Layer 2 access port does not normally receive a host IP address.
