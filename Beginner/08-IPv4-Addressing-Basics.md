# IPv4 Addressing Basics

IPv4 addresses identify interfaces on an IPv4 network. An IPv4 address contains 32 bits and is commonly written as four decimal octets separated by periods.

Example:

```text
192.168.10.25
```

Each octet has a value from 0 through 255.

## 1. Address and subnet mask

An IP address is interpreted together with a subnet mask or prefix length. The mask identifies which bits represent the network portion and which bits represent the host portion.

Example:

| Setting | Value |
|---|---|
| IPv4 address | 192.168.10.25 |
| Subnet mask | 255.255.255.0 |
| Prefix length | /24 |
| Network address | 192.168.10.0 |
| Broadcast address | 192.168.10.255 |

## 2. Private IPv4 address ranges

These IPv4 ranges are reserved for private networks:

| Range | CIDR notation |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Private addresses are not globally routed across the public internet. Networks commonly use NAT when private hosts need internet access through a public address.

## 3. Network, host, and broadcast addresses

For a typical IPv4 subnet:

- The network address identifies the subnet.
- Usable host addresses are assigned to interfaces.
- The broadcast address is used to reach all IPv4 hosts on that subnet.

Some special-purpose prefixes have different assignment rules. For example, /31 prefixes are used on certain point-to-point links, and /32 identifies a single address.

## 4. Default gateway

A host sends traffic for destinations outside its local subnet to its default gateway, usually a router interface on the same local network.

Example host settings:

| Setting | Value |
|---|---|
| IP address | 192.168.10.25 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.10.1 |
| DNS server | 192.168.10.1 (example only) |

The DNS server translates names into addresses. The default gateway forwards traffic to other IP networks. They are different roles, even if one device provides both services.

## 5. Check your IP configuration

Windows:

```powershell
ipconfig
ipconfig /all
```

Linux:

```bash
ip address
ip route
```

Cisco IOS:

```text
show ip interface brief
show running-config
```

## Practice

1. Identify the four octets in `192.168.5.20`.
2. Identify whether `10.20.30.40` is in a private IPv4 range.
3. Explain the difference between an IP address and a default gateway.
4. Find the IPv4 address and default gateway on a lab computer.

## Key takeaway

An IPv4 address, subnet mask, and default gateway work together to allow a device to communicate locally and reach other networks.
