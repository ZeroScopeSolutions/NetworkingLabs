# Lab 05: Configure IPv4 Hosts

## Objective
Assign static IPv4 settings and verify local-subnet communication.

## Requirements
Packet Tracer or an isolated lab, two PCs, and one switch.

## Address plan
| Device | IPv4 | Prefix | Gateway |
|---|---|---|---|
| PC-A | 192.168.10.10 | /24 | — |
| PC-B | 192.168.10.11 | /24 | — |

## Tasks
1. Build a two-PC LAN through a switch.
2. Configure the IPv4 addresses and /24 masks shown above.
3. Inspect each host's configuration.
4. Ping between hosts.
5. Change PC-B to 192.168.20.11/24 and repeat the ping.
6. Explain why communication changes when the hosts are placed in different subnets without a router.
7. Restore the original address and confirm connectivity.

## Verification
Use `ipconfig` on Windows hosts or the Packet Tracer IP Configuration panel. Confirm both hosts can communicate when in the same subnet.

## Deliverables
Address table, screenshots, ping results, and explanation of network prefix and default gateway.
