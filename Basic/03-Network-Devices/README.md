# Network Devices

## Learning objectives
Identify common network devices, understand their roles, and select the right device for a basic network design.

## 1. Network interface card (NIC)
A NIC provides a host with a wired or wireless network connection. It has link properties and usually one or more MAC addresses. An operating system uses the NIC driver to send and receive frames.

## 2. Switch
A Layer 2 Ethernet switch learns source MAC addresses and associates them with switch ports in a MAC address table. When a frame arrives:
1. The switch learns the source MAC on the incoming port.
2. It looks up the destination MAC.
3. If known, it forwards the frame out the associated port (unless that is the incoming port).
4. If unknown or broadcast, it floods within the applicable VLAN, subject to switching rules.

Managed switches support features such as VLANs, trunking, spanning tree, port security, and monitoring. Layer 3 switches can also route between IP networks.

Common Cisco IOS checks:
```text
show interfaces status
show mac address-table
show vlan brief
show running-config
```

## 3. Router
A router connects different IP networks. It consults its routing table and selects a route using the most specific matching prefix, then administrative distance and metric where relevant.

Cisco IOS checks:
```text
show ip interface brief
show ip route
show running-config
```

## 4. Wireless access point
An access point provides Wi-Fi connectivity and bridges wireless clients to a wired network. Enterprise deployments may use centrally managed access points and multiple SSIDs mapped to different VLANs.

## 5. Firewall
A firewall enforces a security policy between network zones. Rules may consider source, destination, protocol, ports, connection state, and application identity. A firewall is not a substitute for secure host configuration or network segmentation.

## 6. Modem and ONT
A modem or optical network terminal connects a customer network to an internet service provider's access technology. The router/firewall behind it commonly handles local routing and policy.

## 7. Cabling and transceivers
- Copper twisted-pair Ethernet is common for endpoint connections.
- Fiber is used for longer distances and higher-capacity links.
- Transceivers must match the interface, fiber type, wavelength, and supported distance.
- Always check vendor specifications and local cabling standards.

## 8. Example small-office design
A simple design might connect:
- ISP handoff to a firewall/router.
- Firewall/router LAN interface to a managed switch.
- PCs, printers, and access points to switch access ports.
- Separate VLANs for trusted users, guest Wi-Fi, and infrastructure where appropriate.

## Knowledge check
1. What information does a Layer 2 switch learn?
2. What is the router's main forwarding decision based on?
3. How does an access point differ from a router?
4. Why might an organization use a managed switch?
5. What should be checked before selecting a fiber transceiver?

## Further practice
Complete the device identification and topology activity in [Labs](Labs/README.md).
