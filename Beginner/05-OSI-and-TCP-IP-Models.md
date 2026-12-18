# OSI and TCP/IP Models

Networking models help explain how data moves between applications and physical network connections. They divide communication into layers so each part has a defined role.

## 1. The OSI model

The OSI model has seven layers:

| Layer | Name | General responsibility | Examples |
|---|---|---|---|
| 7 | Application | Network services used by applications | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation, encoding, encryption | Character encoding, data formats |
| 5 | Session | Establishes and manages communication sessions | Session control concepts |
| 4 | Transport | End-to-end transport and port numbers | TCP, UDP |
| 3 | Network | Logical addressing and routing | IPv4, IPv6, routers |
| 2 | Data Link | Local delivery using frames and MAC addresses | Ethernet, switches |
| 1 | Physical | Signals and physical media | Copper, fiber, radio |

The model is a learning and troubleshooting framework. Real protocol implementations do not always map perfectly to one OSI layer.

## 2. The TCP/IP model

A commonly taught TCP/IP model has four layers:

| TCP/IP layer | Related OSI layers | Examples |
|---|---|---|
| Application | 5–7 | HTTP, DNS, SSH |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IPv4, IPv6, ICMP |
| Network Access | 1–2 | Ethernet, Wi-Fi |

Some textbooks use a five-layer teaching model by separating the physical and data-link layers.

## 3. Encapsulation

As data moves down the networking stack, each layer adds information needed by the next stage of communication.

A simplified sequence is:

1. Application data is created.
2. The transport layer adds transport information, such as TCP or UDP ports.
3. The network layer adds source and destination IP addresses.
4. The data-link layer creates a frame with local link-layer addressing.
5. The physical layer transmits bits over the medium.

At the receiving device, the process is reversed. This is called decapsulation.

## 4. Addressing at different layers

- MAC addresses are used for delivery on a local link.
- IP addresses identify source and destination interfaces across IP networks.
- TCP and UDP port numbers identify application endpoints on a host.

For example, an IP address identifies a destination host or interface, while a TCP port helps identify the service receiving the connection.

## 5. Troubleshooting with layers

The models help organize troubleshooting:

- Layer 1: Check power, cables, radio signal, and link lights.
- Layer 2: Check VLAN membership, MAC learning, and switching.
- Layer 3: Check IP addresses, subnet masks, gateways, and routes.
- Layer 4: Check TCP/UDP reachability and filtering.
- Application: Check DNS, service availability, and application settings.

## Practice

1. Which OSI layer is associated with IP routing?
2. Which layer uses Ethernet frames and MAC addresses?
3. What is encapsulation?
4. Why are TCP and UDP port numbers useful?

## Key takeaway

The OSI and TCP/IP models provide a structured way to understand network communication and isolate problems.
