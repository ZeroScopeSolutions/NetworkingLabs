# OSI and TCP/IP Models

## Learning objectives
Understand layered networking, map common protocols to layers, and follow how data is encapsulated as it moves through a network.

## 1. Why use layers?
Layered models divide communication into manageable functions. Each layer provides services to the layer above and uses services from the layer below. This makes protocols easier to design, troubleshoot, and replace.

## 2. The OSI model
| Layer | Name | Main responsibility | Examples |
|---|---|---|---|
| 7 | Application | Network services used by applications | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation, encoding, encryption concepts | TLS presentation functions, formats |
| 5 | Session | Establishes and manages dialogs | Session control concepts |
| 4 | Transport | End-to-end delivery, ports, reliability | TCP, UDP |
| 3 | Network | Logical addressing and routing | IPv4, IPv6, ICMP |
| 2 | Data Link | Local delivery, framing, MAC addressing | Ethernet, 802.11 |
| 1 | Physical | Signals and media | Copper, fiber, radio |

The OSI model is a reference model. Real protocols do not always map perfectly to one layer.

## 3. TCP/IP model
A common four-layer view:
| TCP/IP layer | Typical OSI mapping | Examples |
|---|---|---|
| Application | 5–7 | HTTP(S), DNS, DHCP, SSH |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IPv4, IPv6, ICMP |
| Network Access | 1–2 | Ethernet, Wi-Fi |

Some courses use a five-layer model by separating Physical and Data Link.

## 4. Encapsulation
When an application sends data, each layer adds control information:
1. Application creates data.
2. Transport adds a TCP or UDP header, forming a segment or datagram.
3. Internet layer adds an IP header, forming a packet.
4. Network access adds a frame header and trailer.
5. Physical layer transmits bits or symbols.

At the receiving host, the process is reversed and headers are interpreted or removed. This is decapsulation.

## 5. Addressing at different layers
- Application: names and resource identifiers, such as a DNS name or URL.
- Transport: source and destination port numbers.
- Network: source and destination IP addresses.
- Data Link: source and destination MAC addresses on the local link.

A router normally forwards based on the destination IP address and creates a new Layer 2 frame for the next link.

## 6. TCP and UDP
**TCP** provides a connection-oriented byte stream with sequencing, acknowledgements, retransmission, and flow control.

**UDP** provides datagrams without TCP's built-in delivery guarantees. Applications choose UDP when its simpler message model or latency characteristics are appropriate.

Examples:
- HTTPS commonly uses TCP, while HTTP/3 uses QUIC over UDP.
- DNS commonly uses UDP for ordinary queries, but can also use TCP.
- Real-time applications may use UDP-based protocols.

## 7. Useful inspection tools
```bash
# Linux
ip addr
ss -tuln
sudo tcpdump -ni any
```

```powershell
# Windows
ipconfig /all
netstat -ano
tracert example.com
```

A packet capture can help identify Ethernet, IP, TCP/UDP, DNS, and application-layer behavior. Capture only traffic you are authorized to inspect.

## Knowledge check
1. Which OSI layer is responsible for routing?
2. What is the difference between a frame and a packet?
3. Which layer uses port numbers?
4. What does encapsulation add at each layer?
5. Why does a router replace the Layer 2 frame when forwarding?

## Further practice
Use the [Labs](Labs/README.md) exercise to observe a packet flow and map its headers to the models.
