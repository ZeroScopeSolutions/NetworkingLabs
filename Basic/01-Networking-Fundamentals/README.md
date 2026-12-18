# Networking Fundamentals

## Learning objectives
By the end of this topic, you should be able to explain what a network is, identify common network types, describe how hosts communicate, and distinguish bandwidth, throughput, and latency.

## 1. What is a computer network?
A computer network is a group of interconnected devices that exchange data and share resources. Devices communicate using agreed protocols, addressing systems, and physical or wireless links.

Common purposes include:
- Sharing files, printers, applications, and internet access.
- Providing communication between users and services.
- Centralizing identity, security, backups, and management.
- Connecting systems across rooms, buildings, campuses, and regions.

## 2. Common network types
| Type | Scope | Example |
|---|---|---|
| PAN | Personal area | Phone connected to earbuds |
| LAN | Room, home, or building | Office Ethernet network |
| WLAN | Wireless LAN | Wi-Fi network |
| CAN | Campus | Multiple buildings on a campus |
| MAN | Metropolitan | City-wide provider network |
| WAN | Large geographic area | Corporate sites connected across regions |

The labels describe typical scope; real deployments can overlap.

## 3. Network roles
- **Client:** requests a service, such as a laptop requesting a web page.
- **Server:** provides a service, such as DNS, file sharing, or web hosting.
- **Peer:** communicates directly with another peer.
- **Network device:** forwards or controls traffic, such as a switch, router, or firewall.

## 4. Common topologies
- **Star:** endpoints connect to a central switch or access point. Common in modern LANs.
- **Bus:** devices share one backbone segment. Mostly historical.
- **Ring:** each device connects to neighboring devices in a ring.
- **Mesh:** devices have multiple paths; full mesh connects every node to every other node.
- **Hybrid:** combines multiple designs.

## 5. Performance terms
- **Bandwidth:** theoretical or provisioned capacity of a link, commonly measured in bits per second.
- **Throughput:** actual rate of successful data transfer.
- **Goodput:** useful application data delivered per unit of time.
- **Latency:** time required for data to travel between endpoints.
- **Jitter:** variation in packet delay.
- **Packet loss:** packets that fail to reach their destination.

A 1 Gbit/s interface does not guarantee 1 Gbit/s application throughput. Congestion, protocol overhead, endpoint performance, and errors all matter.

## 6. Basic network components
- NIC: connects a host to a network.
- Switch: forwards Ethernet frames within a LAN using MAC address learning.
- Router: forwards packets between IP networks.
- Access point: bridges wireless clients into a LAN.
- Firewall: enforces traffic policy.
- Modem/ONT: provides the provider-side access technology.

## 7. Basic troubleshooting commands
Windows:
```powershell
ipconfig /all
ping 127.0.0.1
ping <default-gateway>
tracert 1.1.1.1
nslookup example.com
```

Linux:
```bash
ip addr
ip route
ping -c 4 127.0.0.1
ping -c 4 <default-gateway>
traceroute 1.1.1.1
dig example.com
```

Replace placeholders with addresses from your own lab. Some commands may need to be installed separately.

## Knowledge check
1. What is the difference between a LAN and a WAN?
2. How does a switch differ from a router?
3. Why can throughput be lower than bandwidth?
4. What does latency measure?
5. Which device commonly provides wireless access?

## Further practice
Complete the lab in [Labs](Labs/README.md). Record your topology, addressing, test results, and observations.
