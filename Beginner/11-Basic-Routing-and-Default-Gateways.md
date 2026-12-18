# Basic Routing and Default Gateways

Routing is the process of forwarding IP packets between different IP networks. A router examines the destination IP address and uses its routing table to choose where to send the packet.

## 1. Same network vs. different network

A host uses its IP address and subnet mask to determine whether a destination is local.

- If the destination is on the same subnet, the host sends traffic directly on the local network.
- If the destination is on a different subnet, the host sends the traffic to its configured default gateway.

## 2. Example topology

```text
PC-A                  Router                  PC-B
192.168.1.10      G0/0       G0/1          192.168.2.10
192.168.1.1  ---- 192.168.1.1  192.168.2.1 ---- 192.168.2.1
                   |             |
                LAN A         LAN B
```

The example uses two separate /24 networks:

- LAN A: 192.168.1.0/24
- LAN B: 192.168.2.0/24

## 3. Configure router interfaces

Use the actual interface names shown by your device:

```text
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
end
```

A router with both directly connected networks will normally install connected routes automatically when the interfaces are up and configured.

## 4. Configure end devices

Set PC-A:

- IP address: 192.168.1.10
- Subnet mask: 255.255.255.0
- Default gateway: 192.168.1.1

Set PC-B:

- IP address: 192.168.2.10
- Subnet mask: 255.255.255.0
- Default gateway: 192.168.2.1

## 5. Verify routing

On the router:

```text
show ip interface brief
show ip route
```

From PC-A, test the router's local interface and then PC-B:

```text
ping 192.168.1.1
ping 192.168.2.10
```

## 6. Troubleshooting

- Check that each router interface has the correct address and subnet mask.
- Confirm interfaces are enabled and show an operational link.
- Check that each PC has the correct default gateway.
- Confirm the two LANs use different, non-overlapping subnets.
- Check cabling, switch ports, and host firewall rules.

## Practice

Build the two-LAN topology in Packet Tracer. Configure the router interfaces and PC addressing. Test communication from PC-A to PC-B and explain why the default gateway is needed.

## Key takeaway

A default gateway gives a host a next hop for destinations outside its local subnet. A router connects IP networks and forwards packets according to its routing table.
