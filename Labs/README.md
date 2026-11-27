# Networking Labs

Welcome to the hands-on lab library for **ZeroScope Solutions Networking Labs**. Start with the foundational exercises below, then continue through the version-specific CCNA roadmaps.

## Networking fundamentals

Before starting the labs, learn these core terms. They appear throughout the exercises and are essential for understanding how devices communicate.

### IP address

An **IP address (Internet Protocol address)** is a logical address assigned to a device's network interface. It identifies the device at the network layer and helps routers deliver traffic to the correct network and destination.

Example IPv4 address: `192.168.10.11`

- **IPv4** uses 32-bit addresses, usually written as four decimal numbers separated by periods.
- **IPv6** uses 128-bit addresses, written in hexadecimal and separated by colons.
- An IP address is used together with a prefix length or subnet mask to identify the network portion and the host portion.

### Subnet mask and prefix length

A **subnet mask** tells a device which part of an IPv4 address identifies the network and which part identifies the host. The same information can be written as a prefix length.

Example: `255.255.255.0` is the same as `/24`.

In `192.168.10.11/24`, the network is `192.168.10.0/24`.


### IPv4 addresses in binary

IPv4 addresses contain **32 bits**, divided into four groups of 8 bits called octets. Each octet is shown in decimal in normal networking notation, but it can also be written in binary.

For example, the address `192.168.10.11` can be converted one octet at a time:

| Decimal octet | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 | Binary |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 192 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | `11000000` |
| 168 | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | `10101000` |
| 10 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | `00001010` |
| 11 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | `00001011` |

The column headings are the bit values. Add the values where the bit is `1` to get the decimal octet. For example, `192 = 128 + 64`.

A `/24` subnet mask is:

- Decimal: `255.255.255.0`
- Binary: `11111111.11111111.11111111.00000000`

Each `1` in the mask represents a network bit; each `0` represents a host bit. Therefore, a `/24` has 24 network bits and 8 host bits.

### How to calculate the usable IP addresses

To find the addresses available for devices in a typical IPv4 subnet, follow these steps:

1. **Identify the prefix length.** For example, `/24`.
2. **Calculate the host bits.** IPv4 has 32 bits total, so `32 - 24 = 8` host bits.
3. **Calculate the total addresses.** Use `2^(number of host bits)`. Here, `2^8 = 256`.
4. **Subtract the network and broadcast addresses.** In a typical IPv4 subnet, these two addresses are reserved, so `256 - 2 = 254` usable host addresses.
5. **Identify the usable range.** The first address is the network address and the last is the broadcast address; the usable host range is between them.

#### Example 1: 192.168.10.0/24

| Item | Address |
|---|---|
| Network address | `192.168.10.0` |
| First usable host | `192.168.10.1` |
| Last usable host | `192.168.10.254` |
| Broadcast address | `192.168.10.255` |
| Subnet mask | `255.255.255.0` |
| Total addresses | 256 |
| Usable host addresses | **254** |

The network address identifies the subnet. The broadcast address is used to reach all hosts on that subnet. Neither is assigned to an ordinary host.

#### Example 2: 192.168.10.64/26

A smaller subnet gives you fewer host addresses:

- Prefix: `/26`
- Subnet mask: `255.255.255.192`
- Host bits: `32 - 26 = 6`
- Total addresses: `2^6 = 64`
- Usable host addresses: `64 - 2 = 62`

| Item | Address |
|---|---|
| Network address | `192.168.10.64` |
| First usable host | `192.168.10.65` |
| Last usable host | `192.168.10.126` |
| Broadcast address | `192.168.10.127` |
| Usable host addresses | **62** |

For a `/26`, the subnet block size is 64 addresses. Within the `192.168.10.0/24` range, the four /26 subnets begin at `.0`, `.64`, `.128`, and `.192`.

> **Important:** The `2^h - 2` usable-host formula applies to ordinary IPv4 subnets where the network and broadcast addresses are reserved. Special cases such as `/31` point-to-point links and `/32` host routes are handled differently.

#### Quick reference

| Prefix | Subnet mask | Host bits | Total addresses | Usable host addresses |
|---:|---|---:|---:|---:|
| /24 | 255.255.255.0 | 8 | 256 | 254 |
| /25 | 255.255.255.128 | 7 | 128 | 126 |
| /26 | 255.255.255.192 | 6 | 64 | 62 |
| /27 | 255.255.255.224 | 5 | 32 | 30 |
| /28 | 255.255.255.240 | 4 | 16 | 14 |
| /29 | 255.255.255.248 | 3 | 8 | 6 |
| /30 | 255.255.255.252 | 2 | 4 | 2 |


### Default gateway

A **default gateway** is the router or Layer 3 device a host sends traffic to when the destination is outside its local IP network.

Example: A PC at `192.168.10.11/24` might use `192.168.10.1` as its default gateway.

### VLAN

A **VLAN (Virtual Local Area Network)** is a logical division of a switched network. It groups switch ports and connected devices into separate Layer 2 broadcast domains, even when those devices use the same physical switch.

For example:

- VLAN 10 — HR
- VLAN 20 — IT
- VLAN 30 — Guest

Devices in different VLANs are separated at Layer 2. To communicate between VLANs, traffic needs a Layer 3 routing function, such as a router or a Layer 3 switch.

### Access port and trunk port

- An **access port** normally carries traffic for one assigned data VLAN and connects to an endpoint such as a PC or printer.
- A **trunk port** carries traffic for multiple VLANs between network devices. Cisco switches commonly use IEEE 802.1Q VLAN tags on trunk links.

### Inter-VLAN routing

**Inter-VLAN routing** is the Layer 3 forwarding of traffic between different VLANs. In Lab 03, a router uses one physical interface with multiple logical subinterfaces. Each subinterface is assigned an 802.1Q VLAN ID and an IP address that acts as the default gateway for that VLAN. This is called **router-on-a-stick**.

### How the concepts work together

A PC connects to a switch access port assigned to VLAN 10. The PC has an IP address such as `192.168.10.11/24` and a default gateway of `192.168.10.1`. When it needs to reach a device in another VLAN, it sends the traffic to its default gateway. The router receives the VLAN-tagged traffic over the trunk and routes it toward the destination VLAN.

## Available labs

| Lab | Topic | Level | Platform | Guide |
|---:|---|---|---|---|
| 01 | Basic LAN Configuration | Beginner | Cisco Packet Tracer | [Open lab](../BasicNetworkConfiguration/Lab-01-Basic-LAN-Configuration.md) |
| 02 | IPv4 Addressing and Subnetting | Beginner | Cisco Packet Tracer | [Open lab](../BasicNetworkConfiguration/Lab-02-IPv4-Addressing-and-Subnetting.md) |
| 03 | VLANs and Router-on-a-Stick | Beginner–Intermediate | Cisco Packet Tracer | [Open lab](../VLANs-and-Router-on-a-Stick/Lab-03-VLANs-and-Router-on-a-Stick.md) |

## Recommended order

1. **Basic LAN Configuration** — build a small switched network and configure endpoint connectivity.
2. **IPv4 Addressing and Subnetting** — plan IPv4 networks, calculate subnets, and assign addresses.
3. **VLANs and Router-on-a-Stick** — segment the LAN into VLANs and route between them using 802.1Q router subinterfaces.

## Exam-version roadmaps

The core labs above are shared foundations. Their objective mappings are listed separately in each CCNA track:

- [CCNA v1.1 lab roadmap](../CCNA-v1.1/Labs/README.md)
- [CCNA v2.0 lab roadmap](../CCNA-v2.0/Labs/README.md)

## Lab workflow

For each exercise:

- Build the topology in Packet Tracer or an authorized lab.
- Follow the addressing plan and configuration steps.
- Verify the result using show commands and connectivity tests.
- Record errors, symptoms, root causes, and fixes.
- Save your Packet Tracer file and device configurations.

---

**ZeroScope Solutions**  
*Stay Curious. Stay Sharp. Stay Secure.*
