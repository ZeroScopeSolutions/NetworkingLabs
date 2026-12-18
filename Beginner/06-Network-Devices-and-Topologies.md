# Network Devices and Topologies

This lesson introduces common network devices and the ways they can be connected.

## 1. Common network devices

| Device | Main purpose |
|---|---|
| Router | Forwards IP packets between networks |
| Layer 2 switch | Forwards Ethernet frames within a LAN using MAC addresses |
| Layer 3 switch | Performs switching and can route between IP networks |
| Wireless access point | Connects wireless clients to a wired network |
| Firewall | Enforces traffic rules between networks or systems |
| Modem/ONT | Provides the access technology used to connect to an ISP |
| Network interface card (NIC) | Provides a device with a wired or wireless network connection |

A single physical product may combine multiple functions.

## 2. Common network topologies

**Star:** Devices connect to a central switch or access point. This is common in modern LANs.

**Bus:** Devices share one communication backbone. This is mostly a historical Ethernet topology.

**Ring:** Devices form a loop. Some technologies use ring-based designs, although this is less common in everyday LANs.

**Mesh:** Devices have multiple paths between them. Mesh designs can improve path availability but require careful planning.

**Hybrid:** A network combines more than one topology.

## 3. Example small-office network

A simple layout might be:

```text
             Internet
                |
              Router
                |
              Switch
          /     |      \
       PC-1   Printer   Access Point
                         /       \
                     Laptop     Phone
```

The router connects the local network to other IP networks. The switch connects wired devices. The access point provides wireless connectivity.

## 4. Choosing the right device

- Use a switch to connect multiple wired devices in the same LAN.
- Use a router to connect different IP networks.
- Use an access point to provide Wi-Fi connectivity.
- Use a firewall to apply traffic security policy.
- Use a Layer 3 switch when the network design requires routing at the switching layer.

## Practice

1. Draw a network for a small office with four computers, one printer, and Wi-Fi.
2. Label the router, switch, and access point.
3. Identify which device forwards traffic between different IP networks.
4. Explain one advantage of a mesh topology and one trade-off.

## Key takeaway

Understanding each device's role makes it easier to design a network and troubleshoot where a communication problem may be occurring.
