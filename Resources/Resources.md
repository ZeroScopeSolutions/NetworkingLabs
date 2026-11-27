# Networking Resources

Use these resources alongside the ZeroScope Solutions labs. Vendor documentation should be treated as the authoritative reference for platform-specific behavior.

## Official learning and documentation

| Resource | What it is useful for |
|---|---|
| [Cisco Networking Academy](https://www.netacad.com/) | Networking courses and learning material |
| [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) | Download and learn the network simulator |
| [Cisco IOS Configuration Fundamentals](https://www.cisco.com/c/en/us/support/ios-nx-os-software/ios-software-releases-12-4-mainline/products-installation-and-configuration-guides-list.html) | IOS configuration reference (check the guide matching your platform and release) |
| [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) | Packet capture and protocol analysis |
| [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) | Look up protocol display filters |
| [RFC Editor](https://www.rfc-editor.org/) | Standards and protocol specifications |

## Useful RFCs

| RFC | Topic |
|---|---|
| [RFC 791](https://www.rfc-editor.org/rfc/rfc791) | Internet Protocol version 4 |
| [RFC 826](https://www.rfc-editor.org/rfc/rfc826) | Address Resolution Protocol (ARP) |
| [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) | Private IPv4 address allocation |
| [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) | Dynamic Host Configuration Protocol (DHCP) |
| [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328) | OSPF version 2 |
| [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632) | Classless Inter-domain Routing (CIDR) |

## Helpful commands

| Command | Purpose |
|---|---|
| `ping <destination>` | Test IP reachability |
| `tracert <destination>` / `traceroute <destination>` | Trace the Layer 3 path |
| `ipconfig /all` | Inspect Windows IP configuration |
| `ip addr` | Inspect Linux interface addresses |
| `show ip interface brief` | Summarize Cisco router interface state |
| `show vlan brief` | View VLANs on a Cisco switch |
| `show interfaces trunk` | Verify trunk interfaces |
| `show ip route` | Inspect the router routing table |
| `show running-config` | Review active Cisco IOS configuration |

## Study guidance

1. Read the relevant lab before building the topology.
2. Attempt subnet calculations before using a calculator.
3. Keep a record of device names, interfaces, IP addresses, and test results.
4. Use packet captures to investigate behavior instead of relying only on successful pings.
5. Verify commands against the exact device model and software version in use.

**Scope note:** Use tools and configurations only in simulations, personal labs, or networks where you have explicit authorization.

---

**ZeroScope Solutions**  
*Stay Curious. Stay Sharp. Stay Secure.*
