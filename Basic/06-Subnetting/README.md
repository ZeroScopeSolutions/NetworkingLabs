# IPv4 Subnetting

## Learning objectives
Calculate subnet boundaries, network and broadcast addresses, usable host ranges, and choose an appropriate prefix for a lab.

## 1. Subnetting concept
Subnetting divides a larger IPv4 network into smaller logical networks. It helps organize address space, limit broadcast domains, and apply policy between groups.

A prefix length tells how many leading bits identify the network. For IPv4, host bits equal `32 - prefix`.

## 2. Calculate block size
For a prefix that is not on an octet boundary, identify the interesting octet and calculate:

`Block size = 256 - mask value in the interesting octet`

Example: /26 has mask 255.255.255.192. Block size is 256 - 192 = 64. Subnet boundaries in the final octet are 0, 64, 128, and 192.

## 3. Example: 192.168.10.70/26
- Subnet boundaries: 0, 64, 128, 192.
- 70 falls in the 64–127 block.
- Network address: 192.168.10.64.
- Broadcast address: 192.168.10.127.
- Usable host range: 192.168.10.65–192.168.10.126.
- Total addresses: 64; traditional usable hosts: 62.

## 4. Common prefix reference
| Prefix | Total addresses | Traditional usable hosts |
|---|---:|---:|
| /24 | 256 | 254 |
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /29 | 8 | 6 |
| /30 | 4 | 2 |

The /31 prefix is commonly used for point-to-point links under RFC 3021; /32 represents one address.

## 5. Plan by host requirement
Choose the smallest subnet that supports the required number of host addresses plus any required reserved addresses. Leave room for growth when designing production networks. Avoid overlapping subnets.

## 6. Practice calculations
Calculate network, broadcast, and usable range:
1. 192.168.5.130/25
2. 10.10.4.77/27
3. 172.16.8.201/28

Answers:
1. Network 192.168.5.128, broadcast 192.168.5.255, usable 192.168.5.129–192.168.5.254.
2. Network 10.10.4.64, broadcast 10.10.4.95, usable 10.10.4.65–10.10.4.94.
3. Network 172.16.8.192, broadcast 172.16.8.207, usable 172.16.8.193–172.16.8.206.

## Knowledge check
1. How many host bits are in a /27?
2. What is the block size for /28?
3. Why should two routed LANs not use overlapping prefixes?
4. What is the difference between network and broadcast addresses?

## Practice
Use the [subnetting lab](Labs/README.md) to create an address plan for multiple departments.
