# Network Topologies

This folder contains logical topology references used by the networking labs. Topologies are simplified diagrams: actual interface names and cabling may vary by Packet Tracer device model.

## Lab 01 — Basic switched LAN

A single Layer 2 switch connects four PCs in the same IPv4 subnet.

```text
             +----------------+
             |      SW1       |
             |  Cisco 2960    |
             +--+--+--+--+----+
                |  |  |  |
               PC1 PC2 PC3 PC4

             Network: 192.168.1.0/24
```

[Open Lab 01](../BasicNetworkConfiguration/Lab-01-Basic-LAN-Configuration.md)

## Lab 02 — Two routed LANs

Two Layer 2 switches connect separate /25 subnets. A router provides Layer 3 connectivity between them.

```text
 PC-A1 ----+
           +---- SW-A ---- R1 G0/0
 PC-A2 ----+                 |
                             |
                       R1 G0/1
                             |
 PC-B1 ----+                 |
           +---- SW-B -------+
 PC-B2 ----+

 LAN-A: 192.168.10.0/25
 LAN-B: 192.168.10.128/25
```

[Open Lab 02](../BasicNetworkConfiguration/Lab-02-IPv4-Addressing-and-Subnetting.md)

## Topology design conventions

- Label every router, switch, endpoint, and network.
- Label router and switch interfaces when they matter to the exercise.
- Include network prefixes and default gateways in the lab addressing table.
- Use separate diagrams when the physical layout and logical VLAN/routing design need different views.
- Keep diagrams consistent with the actual configuration steps.

---

**ZeroScope Solutions**  
*Stay Curious. Stay Sharp. Stay Secure.*
