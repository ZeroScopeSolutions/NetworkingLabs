# Configure Static Routes

A static route tells a router how to reach a destination network. An administrator enters the route manually rather than relying on a dynamic routing protocol.

## 1. Example topology

Two routers connect two LANs through a point-to-point link:

| Network/device | IPv4 address |
|---|---|
| R1 LAN interface | 192.168.1.1/24 |
| R1 transit interface | 10.0.0.1/30 |
| R2 transit interface | 10.0.0.2/30 |
| R2 LAN interface | 192.168.2.1/24 |

The computers on the first LAN use R1 as their default gateway. Computers on the second LAN use R2 as their default gateway.

## 2. Configure a route on R1

R1 needs a route to the LAN behind R2:

```text
enable
configure terminal
ip route 192.168.2.0 255.255.255.0 10.0.0.2
end
```

The command format is:

```text
ip route <destination-network> <subnet-mask> <next-hop-address>
```

## 3. Configure a route on R2

R2 needs a route back to the LAN behind R1:

```text
enable
configure terminal
ip route 192.168.1.0 255.255.255.0 10.0.0.1
end
```

Both directions need valid routing. A route on only one router is not enough for successful two-way communication.

## 4. Verify the routes

On each router:

```text
show ip route
show running-config | include ^ip route
ping 10.0.0.2
```

Use the appropriate neighbor address when testing from R2. Confirm that each router has a route to the remote LAN and that the next hop is reachable.

## 5. Save the configuration

```text
copy running-config startup-config
```

## 6. Troubleshooting checklist

- Confirm interface IP addresses and subnet masks.
- Confirm interfaces are enabled with `no shutdown`.
- Verify the transit link is operational.
- Check that each router has a route to the remote LAN.
- Confirm end devices use the correct default gateway.
- Check ACLs or other policies that may block traffic.

## Practice

Build the two-router topology in Packet Tracer. Configure the interface addresses, add both static routes, and test communication between the LANs.
