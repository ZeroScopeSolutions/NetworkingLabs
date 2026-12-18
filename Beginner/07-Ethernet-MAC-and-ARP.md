# Ethernet, MAC Addresses, and ARP

Ethernet is widely used for wired local area networks. It defines how devices format and deliver frames across an Ethernet link.

## 1. What is a MAC address?

A MAC address is a link-layer address assigned to a network interface. A common Ethernet MAC address is 48 bits and is usually displayed as six hexadecimal pairs.

Example:

```text
00:1A:2B:3C:4D:5E
```

A MAC address is used for local link delivery. It is not a replacement for an IP address.

## 2. What is an Ethernet frame?

An Ethernet frame carries data across a local Ethernet network. It includes source and destination MAC addresses, a type/length field, payload, and frame check sequence.

A switch examines destination MAC addresses to decide where to forward frames.

## 3. How a switch learns MAC addresses

A switch builds a MAC address table by examining the source MAC address of incoming frames.

A simplified process:

1. A frame arrives on a switch port.
2. The switch learns the source MAC address and associates it with that port and VLAN.
3. The switch looks up the destination MAC address.
4. If the destination is known, it forwards the frame toward the associated port.
5. If the destination is unknown, it floods the frame within the VLAN, except out of the port it arrived on.

Broadcast frames are also flooded within the VLAN.

## 4. What is ARP?

Address Resolution Protocol (ARP) is used by IPv4 devices on an Ethernet LAN to discover the MAC address associated with a local IPv4 address.

For example, a host that needs to send traffic to its local default gateway may broadcast an ARP request asking which device owns the gateway's IP address. The gateway can respond with its MAC address.

ARP is for local IPv4 link resolution. IPv6 uses Neighbor Discovery instead of ARP.

## 5. Useful commands

On many Windows systems:

```powershell
ipconfig /all
arp -a
getmac
```

On many Linux systems:

```bash
ip address
ip neigh
ip link
```

On Cisco IOS switches:

```text
show mac address-table
show interfaces status
show interfaces
```

Command availability may vary by operating system and IOS release.

## Practice

1. Find the MAC address of your computer's active network interface.
2. Display the ARP or neighbor table.
3. In Packet Tracer, connect two PCs to a switch and send traffic between them.
4. Inspect the switch MAC address table after traffic has passed.

## Key takeaway

IP addresses support communication between networks, while MAC addresses support frame delivery across a local link.
