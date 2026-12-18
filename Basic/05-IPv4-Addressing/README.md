# IPv4 Addressing

## Learning objectives
Read IPv4 addresses, identify network and host portions, recognize common special-use ranges, and configure a host's basic network settings.

## 1. IPv4 format
IPv4 is a 32-bit address written as four decimal octets separated by dots. Each octet ranges from 0 to 255. Example: `192.168.10.25`.

An address is interpreted together with a prefix length or subnet mask. The prefix identifies the network portion; remaining bits identify host addresses within that subnet.

## 2. Prefix notation
A prefix such as `/24` means the first 24 bits are the network portion. Its dotted-decimal mask is `255.255.255.0`.

| Prefix | Subnet mask | Addresses in block |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /30 | 255.255.255.252 | 4 |

For traditional subnets with network and broadcast reservations, usable host counts are generally total addresses minus two. Special cases such as /31 point-to-point links and /32 host routes have different usage.

## 3. Common address ranges
- Private IPv4: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- Loopback: `127.0.0.0/8`, commonly `127.0.0.1`.
- Link-local/APIPA: `169.254.0.0/16`.
- Limited broadcast: `255.255.255.255`.
- Documentation examples: `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`.

Private addresses are not globally routed on the public internet. A network generally uses NAT or another gateway service to reach external IPv4 destinations.

## 4. Default gateway and DNS
- Default gateway: router address a host uses for destinations outside its local subnet.
- DNS server: resolves names such as `example.com` to resource records, including IP addresses.
- DHCP: can automatically provide IP address, prefix/mask, gateway, DNS, and lease information.

## 5. View host configuration
Windows:
```powershell
ipconfig /all
route print
```
Linux:
```bash
ip -4 addr
ip route
resolvectl status
```

## 6. Example static host plan
| Device | IPv4 | Prefix | Gateway |
|---|---|---|---|
| Router LAN | 192.168.10.1 | /24 | — |
| PC-A | 192.168.10.10 | /24 | 192.168.10.1 |
| PC-B | 192.168.10.11 | /24 | 192.168.10.1 |

Use this plan only in an isolated lab where the subnet does not conflict with another network.

## Knowledge check
1. How many bits are in an IPv4 address?
2. What does /24 represent?
3. Which private range contains 172.20.0.0?
4. What is the purpose of a default gateway?
5. What does an APIPA address often indicate?

## Practice
Complete the [IPv4 addressing lab](Labs/README.md), then document the address, prefix, gateway, and DNS settings for each host.
