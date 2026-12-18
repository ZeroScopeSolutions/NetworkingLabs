# Subnetting Fundamentals

Subnetting divides an IP network into smaller networks. It helps organize devices, manage address space, and separate network segments.

## 1. Prefix lengths

A prefix length tells you how many leading bits of an IPv4 address belong to the network portion.

| Prefix | Subnet mask | Total addresses | Typical usable host addresses |
|---|---|---:|---:|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

The usable-host counts shown apply to common traditional IPv4 subnets, excluding the network and broadcast addresses. Special cases such as /31 point-to-point networks and /32 host routes are handled differently.

## 2. Example: divide a /24 into /26 networks

Start with:

```text
192.168.1.0/24
```

A /26 has 64 total addresses. The four /26 networks are:

| Network | Usable host range | Broadcast |
|---|---|---|
| 192.168.1.0/26 | 192.168.1.1 – 192.168.1.62 | 192.168.1.63 |
| 192.168.1.64/26 | 192.168.1.65 – 192.168.1.126 | 192.168.1.127 |
| 192.168.1.128/26 | 192.168.1.129 – 192.168.1.190 | 192.168.1.191 |
| 192.168.1.192/26 | 192.168.1.193 – 192.168.1.254 | 192.168.1.255 |

## 3. Find the block size

For common subnetting exercises, the block size in the interesting octet can be calculated as:

```text
256 - subnet-mask value = block size
```

For a /26, the mask is 255.255.255.192:

```text
256 - 192 = 64
```

The subnet boundaries in the last octet are 0, 64, 128, and 192.

## 4. A repeatable subnetting method

1. Identify the prefix length.
2. Convert the prefix to a subnet mask.
3. Identify the octet where the mask changes from 255 to a value between 1 and 254.
4. Calculate the block size.
5. Find the network boundary containing the address.
6. Determine the broadcast address and usable host range.

## 5. Practice problems

For each network, identify the subnet mask, network address, broadcast address, and usable host range.

1. 192.168.5.0/26
2. 10.10.10.0/27
3. 172.16.4.0/28
4. 192.168.20.128/25

## Check your understanding

For `192.168.1.70/26`:

- The block size is 64.
- The address falls in the subnet beginning at 192.168.1.64.
- The broadcast address is 192.168.1.127.
- The traditional usable host range is 192.168.1.65 through 192.168.1.126.

## Key takeaway

Subnetting lets you divide a larger network into smaller IP networks. Practice identifying network boundaries, broadcast addresses, and usable host ranges until the process becomes familiar.
