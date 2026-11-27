# Lab 02: IPv4 Addressing and Subnetting

**Difficulty:** Beginner  
**Platform:** Cisco Packet Tracer (or an equivalent isolated lab)  
**Scenario:** Divide a small organization network into smaller IP subnets.

## 1. Lab overview

In this lab, you will review IPv4 address structure, identify network and host portions, calculate subnet ranges, and assign addresses to devices in two separate LANs. You will then observe why devices in different subnets need a Layer 3 device to communicate.

## 2. Learning objectives

By the end of this lab, you should be able to:

- Read IPv4 addresses in dotted-decimal and CIDR notation.
- Identify a network address, usable host range, and broadcast address.
- Calculate subnet boundaries for a /25 and /26.
- Assign valid host addresses and default gateways.
- Explain why hosts in different IP subnets need routing.
- Verify addressing and connectivity with endpoint commands.

## 3. Required equipment

| Device | Quantity |
|---|---:|
| Cisco 2960 switch | 2 |
| Cisco 1941 (or equivalent) router | 1 |
| PCs | 4 |
| Copper straight-through cables | 5 |

Use the router interfaces available in your Packet Tracer model. If interface names differ, adapt the commands to the installed router.

## 4. Addressing scenario

The organization has been allocated **192.168.10.0/24**. Divide it into two equal-size /25 networks:

| LAN | Network / prefix | Subnet mask | Usable host range | Broadcast |
|---|---|---|---|---|
| LAN-A | 192.168.10.0/25 | 255.255.255.128 | 192.168.10.1–192.168.10.126 | 192.168.10.127 |
| LAN-B | 192.168.10.128/25 | 255.255.255.128 | 192.168.10.129–192.168.10.254 | 192.168.10.255 |

Assign the first usable address in each subnet to the router interface.

| Device | Interface | IPv4 address | Subnet mask | Default gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.128 | N/A |
| R1 | G0/1 | 192.168.10.129 | 255.255.255.128 | N/A |
| PC-A1 | NIC | 192.168.10.10 | 255.255.255.128 | 192.168.10.1 |
| PC-A2 | NIC | 192.168.10.11 | 255.255.255.128 | 192.168.10.1 |
| PC-B1 | NIC | 192.168.10.140 | 255.255.255.128 | 192.168.10.129 |
| PC-B2 | NIC | 192.168.10.141 | 255.255.255.128 | 192.168.10.129 |

## 5. Build the topology

Create this logical layout in Packet Tracer:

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
```

Connect both LANs to separate router interfaces through their respective switches. Use copper straight-through cables. The router interfaces may initially be administratively down.

## 6. Configure the router

Open R1's CLI and enter:

```cisco
enable
configure terminal
hostname R1

interface gigabitEthernet 0/0
 description LAN-A
 ip address 192.168.10.1 255.255.255.128
 no shutdown
 exit

interface gigabitEthernet 0/1
 description LAN-B
 ip address 192.168.10.129 255.255.255.128
 no shutdown
 exit

end
copy running-config startup-config
```

If your router uses different interface names, substitute the correct names. Do not configure an address that is outside the subnet assigned to that interface.

## 7. Configure the PCs

For each PC, open **Desktop → IP Configuration**, select **Static**, and enter the address, subnet mask, and gateway from the addressing table.

Double-check that LAN-A PCs use the 192.168.10.1 gateway and LAN-B PCs use 192.168.10.129.

## 8. Verify the configuration

On R1:

```cisco
show ip interface brief
show ip route
```

Confirm both router interfaces are up/up and that the routing table contains both connected /25 networks.

From PC-A1, open **Desktop → Command Prompt**:

```text
ipconfig
ping 192.168.10.1
ping 192.168.10.11
ping 192.168.10.140
```

Repeat suitable tests from the other PCs. A successful ping from PC-A1 to PC-B1 confirms that the router is forwarding traffic between the two directly connected networks. The first ping can occasionally time out while ARP entries are learned; repeat it before troubleshooting.

## 9. Subnetting practice

Answer these before checking your work:

1. How many total IPv4 addresses are in a /25 subnet?
2. How many conventional usable host addresses are available in a /25?
3. What is the network address of 192.168.10.140/25?
4. What is the broadcast address of the subnet containing 192.168.10.140/25?
5. Is 192.168.10.130 a valid host address in LAN-B?
6. Why does PC-A1 use a default gateway to reach PC-B1?
7. What would happen if PC-B1 were configured with a /24 mask instead of /25?

## 10. Troubleshooting

| Symptom | Checks |
|---|---|
| PC cannot ping its gateway | Check its IP/mask, cable, switch link, router interface status, and gateway address |
| Router interface is down | Check cabling and run `no shutdown` under the interface |
| Hosts in the same LAN cannot communicate | Check that both addresses belong to the same subnet and that masks are correct |
| Same-LAN pings work but cross-LAN pings fail | Check both default gateways and `show ip interface brief` on R1 |
| Only one direction works | Verify addressing and interface status on both LANs; inspect endpoint firewall settings if applicable |

## 11. Completion checklist

- [ ] Identified the /25 mask and subnet boundaries.
- [ ] Built two switched LANs connected to R1.
- [ ] Configured both router interfaces and enabled them.
- [ ] Assigned each PC a valid IP address, mask, and gateway.
- [ ] Verified router interfaces and connected routes.
- [ ] Successfully tested same-subnet and inter-subnet connectivity.
- [ ] Completed the subnetting practice questions.

## 12. Lab summary

You divided a /24 allocation into two /25 networks and used a router to connect them. This lab builds the addressing and gateway knowledge needed for VLANs, inter-VLAN routing, DHCP, and larger routed networks.

---

**ZeroScope Solutions**  
*Stay Curious. Stay Sharp. Stay Secure.*
