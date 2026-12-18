# Ethernet Basics

## Learning objectives
Understand Ethernet frames, MAC addresses, ARP, switching behavior, and common link settings.

## 1. Ethernet overview
Ethernet is a family of wired LAN technologies standardized by IEEE 802.3. It defines frame formats and link behavior across multiple media and speeds.

## 2. MAC addresses
A MAC address is a link-layer identifier used for local frame delivery. Ethernet MAC addresses are commonly written as six hexadecimal octets, for example `00:1A:2B:3C:4D:5E`.

Important address types:
- Unicast: identifies one interface.
- Multicast: identifies a group.
- Broadcast: `FF:FF:FF:FF:FF:FF`, delivered to all stations in the local broadcast domain.

MAC addresses are not a replacement for IP addressing. Switches use MAC addresses for local forwarding; routers use IP addresses to forward between networks.

## 3. Ethernet frame fields
A typical Ethernet II frame includes:
- Destination MAC address.
- Source MAC address.
- EtherType, identifying the payload protocol (for example IPv4 or IPv6).
- Payload.
- Frame Check Sequence (FCS), used for error detection.

The preamble and start-frame delimiter help the receiver synchronize and identify the frame start on the medium.

## 4. ARP
Address Resolution Protocol (ARP) maps an IPv4 address to a MAC address on the local network.
1. A host checks its ARP cache.
2. If no entry exists, it broadcasts an ARP request asking who owns the target IPv4 address.
3. The owner replies with its MAC address.
4. The sender caches the mapping for a period of time.

ARP is for IPv4. IPv6 uses Neighbor Discovery instead.

Useful commands:
```powershell
arp -a
```
```bash
ip neigh
arp -n
```

## 5. Switch MAC learning
A switch learns the source MAC address and ingress port from received frames. Entries age out if not refreshed. Unknown unicast and broadcast traffic is flooded within the VLAN.

Cisco IOS:
```text
show mac address-table
show mac address-table dynamic
clear mac address-table dynamic
```

Use clearing commands only in a lab or with appropriate authorization.

## 6. Speed and duplex
Modern Ethernet links commonly use auto-negotiation. A mismatch in speed or duplex can cause poor performance, errors, or collisions on legacy half-duplex links. Check both ends of a link and follow vendor guidance rather than forcing settings unnecessarily.

Cisco IOS:
```text
show interfaces
show interfaces status
```

## 7. Troubleshooting checklist
- Confirm cable and link lights.
- Check interface administrative and operational state.
- Verify speed and duplex negotiation.
- Inspect interface counters for errors or drops.
- Confirm the expected VLAN.
- Check ARP and MAC address tables.
- Test with ping after confirming IP configuration.

## Knowledge check
1. What is the purpose of a MAC address?
2. What does ARP resolve?
3. What happens when a switch receives an unknown unicast frame?
4. Which Ethernet field identifies the payload protocol?
5. What is the difference between a MAC address and an IP address?

## Further practice
Use the [Labs](Labs/README.md) activity to inspect MAC learning and ARP in a small LAN.
