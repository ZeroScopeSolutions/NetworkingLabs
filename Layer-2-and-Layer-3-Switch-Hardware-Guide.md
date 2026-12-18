# Layer 2 and Layer 3 Switch Hardware Guide

This guide describes the switch capabilities needed for the NetworkingLabs curriculum. Model names alone do not guarantee a feature: verify the exact hardware SKU, software release, license tier, and supported command set before purchasing or building a lab.

## 1. Layer 2 vs. Layer 3

| Capability | Layer 2 switch | Layer 3 / multilayer switch |
|---|---|---|
| MAC address learning and forwarding | Yes | Yes |
| Access VLANs | Yes | Yes |
| 802.1Q trunking | Usually | Usually |
| Spanning Tree Protocol | Usually | Usually |
| LACP EtherChannel | Model-dependent | Model-dependent |
| Switch Virtual Interfaces (SVIs) | Management SVI commonly | Routed SVIs for inter-VLAN routing |
| IP routing between VLANs | No, not as a general L3 function | Yes, if supported/enabled |
| Static routing | No | Model/software-dependent |
| OSPF/EIGRP/BGP | No | Model/license-dependent |
| ACLs | Features vary | Routed ACL support varies by model/license |

A Layer 3 switch also performs Layer 2 switching. A Layer 2 switch may have an IP address for management, but that does not make it a multilayer routing switch.

## 2. What to use in Packet Tracer

For common CCNA-style simulated labs:
- **Layer 2 access switch:** Cisco 2960.
- **Layer 3 / multilayer switch:** Cisco 3560.

These are simulator device families used to practice common IOS-style switching and routing concepts. Packet Tracer feature behavior is simulated and may not exactly match a physical switch or every software release.

## 3. Physical lab options

### Layer 2 access switching
Look for a managed switch with:
- 24 or 48 Gigabit Ethernet access ports.
- 802.1Q VLAN trunking.
- Rapid PVST+/RSTP or another STP implementation.
- LACP EtherChannel.
- Console access and a documented CLI.
- Enough VLAN and MAC table capacity for the planned lab.
- PoE only if the lab needs to power phones or access points.

Cisco Catalyst 9200/9200L models provide Layer 2 switching and Layer 3 capabilities, with exact features varying by SKU and software/license. They are not strictly Layer-2-only devices.

### Layer 3 / multilayer switching
Look for:
- All Layer 2 requirements above.
- Routed ports and IP routing support.
- SVIs for inter-VLAN routing.
- Static routing.
- The routing protocol features needed for the lab (for example, OSPF).
- IPv6 routing if required.
- ACL support and sufficient route/table scale.
- The license tier required for the intended features.

Cisco Catalyst 9300 is a current enterprise multilayer switching family. Advanced routing and automation features can depend on Network Essentials/Advantage licensing and the exact model. Confirm the feature matrix for the SKU and software release before buying.

## 4. Suggested lab builds

### Starter switching lab
- 1 managed Layer 2 switch.
- 2–4 PCs or virtual endpoints.
- Practice VLANs, access ports, trunks, MAC learning, STP, and port security.

### CCNA-style switching and routing lab
- 2 Layer 2-capable managed switches.
- 1 Layer 3/multilayer switch or router.
- 3–6 endpoints.
- Practice VLANs, trunking, EtherChannel, inter-VLAN routing, static routes, and OSPF where supported.

### Advanced campus lab
- 2 multilayer switches.
- 2 access switches.
- 1–2 routers or virtual routers.
- Endpoints in multiple VLANs.
- Practice redundant uplinks, first-hop redundancy, routing, ACLs, IPv6, and controlled failure testing.

Start with Packet Tracer or virtual labs if physical hardware is not available. It is not necessary to buy enterprise switches to learn the concepts.

## 5. Older used equipment: verify before relying on it

Older Catalyst 2960/2960-X families are useful for many Layer 2 exercises. Some older Catalyst 3560/3750/3650/3850 families can provide Layer 3 lab features, but availability varies significantly by exact model, IOS image, and license. Older hardware may also have limited software support, lower throughput, higher power use, and fan noise.

Before using used hardware:
1. Confirm exact model and hardware revision.
2. Confirm installed software and feature/license level.
3. Check supported routing protocols and IPv6 features.
4. Check power supplies, fans, ports, and console access.
5. Verify the device can be reset and lawfully administered.
6. Check vendor lifecycle and security-support status.
7. Keep it isolated from production and untrusted networks while learning.

## 6. Basic verification commands

    show version
    show inventory
    show interfaces status
    show vlan brief
    show interfaces trunk
    show spanning-tree
    show etherchannel summary
    show ip interface brief
    show ip route
    show license summary

A Layer 2 switch may not support show ip route or routing features. A multilayer switch may require routing to be enabled and the appropriate feature/license to be present.

## 7. Cisco product references

- [Cisco Catalyst switch comparison](https://www.cisco.com/c/en/us/products/switches/switch-comparison.html)
- [Cisco Catalyst 9200 Series data sheet](https://www.cisco.com/c/en/us/products/collateral/switches/catalyst-9200-series-switches/nb-06-cat9200-ser-data-sheet-cte-en.html)
- [Cisco Catalyst 9300 Series data sheet](https://www.cisco.com/c/en/us/products/collateral/switches/catalyst-9300-series-switches/nb-06-cat9300-ser-data-sheet-cte-en.html)

Always check the current data sheet and feature matrix for the exact SKU. This guide is a learning reference, not a guarantee that every feature is included on every model or license.
