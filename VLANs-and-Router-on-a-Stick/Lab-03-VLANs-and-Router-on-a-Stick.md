# Lab 03 — VLANs and Router-on-a-Stick

**Level:** Beginner to intermediate  
**Platform:** Cisco Packet Tracer (recommended)  
**Exam tracks:** CCNA 200-301 v1.1 and v2.0  
**Status:** Available

## 1. Scenario

ZeroScope Solutions is building a small office network. HR, IT, and Guest devices must be separated into different Layer 2 broadcast domains. Devices in different VLANs still need to communicate through a router.

You will create three VLANs on a Layer 2 switch and use one physical router interface with three 802.1Q subinterfaces. This design is called **router-on-a-stick**.

## 2. Learning objectives

- Explain why VLANs segment a switched network.
- Create and name VLANs.
- Assign switch access ports to VLANs.
- Configure and verify an 802.1Q trunk.
- Configure router subinterfaces with dot1Q encapsulation.
- Use each router subinterface as the default gateway for its VLAN.
- Verify inter-VLAN connectivity and troubleshoot common faults.

## 3. Topology

Use one router, one Layer 2 switch, and six PCs.

~~~text
                    R1
              G0/0 (802.1Q trunk)
                     |
                  SW1 G0/1
              _____|______
             |      |      |
          VLAN 10 VLAN 20 VLAN 30
           HR      IT     Guest
          PC1/2   PC3/4   PC5/6
~~~

Connect R1 G0/0 to SW1 G0/1. Connect PCs to the access ports shown below. Interface names can differ by Packet Tracer device model; adjust them if needed.

## 4. VLAN and addressing plan

| VLAN | Name | Subnet | Default gateway | Switch access ports |
|---:|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 | F0/2–F0/3 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | F0/4–F0/5 |
| 30 | GUEST | 192.168.30.0/24 | 192.168.30.1 | F0/6–F0/7 |

| PC | VLAN | IPv4 address | Subnet mask | Default gateway |
|---|---:|---|---|---|
| PC1 | 10 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 10 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| PC3 | 20 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| PC4 | 20 | 192.168.20.12 | 255.255.255.0 | 192.168.20.1 |
| PC5 | 30 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |
| PC6 | 30 | 192.168.30.12 | 255.255.255.0 | 192.168.30.1 |

## 5. Configure the switch

~~~text
enable
configure terminal
hostname SW1

vlan 10
 name HR
exit
vlan 20
 name IT
exit
vlan 30
 name GUEST
exit

interface range fastEthernet 0/2-3
 switchport mode access
 switchport access vlan 10
exit

interface range fastEthernet 0/4-5
 switchport mode access
 switchport access vlan 20
exit

interface range fastEthernet 0/6-7
 switchport mode access
 switchport access vlan 30
exit

interface gigabitEthernet 0/1
 switchport mode trunk
 no shutdown
exit

end
copy running-config startup-config
~~~

Some switch models support or require an explicit trunk encapsulation command; many Packet Tracer Catalyst models use 802.1Q automatically and do not accept the switchport trunk encapsulation dot1q command. If it is rejected, continue with switchport mode trunk.

## 6. Configure router-on-a-stick on R1

The physical interface carries tagged traffic for all three VLANs. Each subinterface is the Layer 3 gateway for one VLAN.

~~~text
enable
configure terminal
hostname R1

interface gigabitEthernet 0/0
 no ip address
 no shutdown
exit

interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit

interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
exit

end
copy running-config startup-config
~~~

If your router uses a different interface name, substitute the actual connected interface consistently. Do not configure the IP addresses on the physical parent interface; they belong on the subinterfaces in this lab.

## 7. Configure the PCs

On each PC in Packet Tracer, open **Desktop → IP Configuration** and enter the IPv4 address, subnet mask, and default gateway from the addressing table.

## 8. Verify the configuration

On SW1:

~~~text
show vlan brief
show interfaces trunk
show interfaces gigabitEthernet 0/1 switchport
~~~

Confirm that VLANs 10, 20, and 30 exist and have the correct names, each PC access port appears in its intended VLAN, and G0/1 is operating as a trunk.

On R1:

~~~text
show ip interface brief
show running-config
show ip route
~~~

Confirm that the parent interface and subinterfaces are up/up and that the three connected networks appear in the routing table.

From the PCs, test:
1. PC1 to PC2 (same VLAN).
2. PC1 to 192.168.10.1 (its default gateway).
3. PC1 to PC3 (different VLAN).
4. PC5 to PC4 (different VLAN).

Successful inter-VLAN pings demonstrate that routing is working. If a ping fails initially, check link state, IP settings, VLAN membership, trunk state, and subinterface configuration before changing anything.

## 9. Troubleshooting guide

| Symptom | Possible cause | What to inspect |
|---|---|---|
| PC cannot ping another PC in the same VLAN | Wrong access VLAN, cable, or IP settings | show vlan brief, PC IP configuration |
| PC cannot ping its gateway | Trunk down, router interface shutdown, wrong gateway, or VLAN tag mismatch | show interfaces trunk, show ip interface brief, subinterface config |
| Same-VLAN pings work but inter-VLAN pings fail | Missing/wrong router subinterface or 802.1Q tag | show running-config, show ip route |
| One VLAN works but another does not | VLAN omitted from trunk or incorrect subinterface tag | Trunk status and matching VLAN IDs |
| Router subinterfaces are down | Physical parent interface or link is down | Cable/link lights and parent interface status |

## 10. Challenge tasks

1. Add VLAN 40 named SALES with subnet 192.168.40.0/24 and gateway 192.168.40.1.
2. Add a PC to VLAN 40 and verify it can reach the other VLANs.
3. Move one PC to the wrong VLAN, predict the symptoms, then correct the port assignment.
4. Research the purpose of a native VLAN. In a separate test, configure a matching native VLAN on both ends of the trunk. Save a copy before changing the working base lab.
5. Explain why router-on-a-stick uses one physical router interface but multiple logical subinterfaces.

## 11. Completion checklist

- [ ] VLANs 10, 20, and 30 created and named.
- [ ] Access ports assigned correctly.
- [ ] Switch-to-router link is an operational 802.1Q trunk.
- [ ] Router subinterfaces configured with matching VLAN tags.
- [ ] Each PC has the correct IP address and default gateway.
- [ ] Same-VLAN and inter-VLAN connectivity verified.
- [ ] Configuration saved and troubleshooting notes recorded.

## 12. Exam objective mapping

- **CCNA v1.1:** 2.1 (VLANs), 2.2 (inter-switch connectivity and 802.1Q concepts), 3.3 (IPv4 routing concepts).
- **CCNA v2.0:** 2.1 (switch connectivity), 2.2 (edge-port attributes and VLAN configuration), 3.1 (IPv4 routing concepts).

Use the version-specific objective maps in the CCNA-v1.1 and CCNA-v2.0 folders for the full wording. This lab focuses on shared VLAN and inter-VLAN routing skills; it is not a substitute for studying every objective.

---

**ZeroScope Solutions**  
*Stay Curious. Stay Sharp. Stay Secure.*
