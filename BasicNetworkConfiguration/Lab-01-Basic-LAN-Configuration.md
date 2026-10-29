# Lab 01: Basic LAN Configuration

**Difficulty:** Beginner\
**Platform:** Cisco Packet Tracer\
**Network:** `192.168.1.0/24`

## 1. Lab Overview

In this lab, you will build a small Local Area Network (LAN) using one
Cisco 2960 switch and four PCs. You will assign static IPv4 addresses,
apply a basic switch configuration, and test connectivity between the
computers.

## 2. Learning Objectives

By the end of this lab, you should be able to:

-   Identify the basic devices used in a small LAN.
-   Build a simple switched network in Cisco Packet Tracer.
-   Configure static IPv4 addresses on end devices.
-   Understand a network address and subnet mask.
-   Apply basic configuration settings to a Cisco switch.
-   Verify connectivity using the `ping` command.
-   Troubleshoot basic LAN connectivity problems.

## 3. Required Equipment

  Device                            Quantity
  ------------------------------- ----------
  Cisco 2960 switch                        1
  PC                                       4
  Copper straight-through cable            4

## 4. Network Topology

Create the following topology in Cisco Packet Tracer:

``` text
                 BASIC LAN - 192.168.1.0/24

                       +----------------+
                       |      SW1       |
                       |  Cisco 2960    |
                       +---+---+---+----+
                           |   |   |   |
                           |   |   |   |
                         PC1 PC2 PC3 PC4
```

Connect each PC to a separate FastEthernet port on the switch. For
example:

  Device   Switch port
  -------- -------------
  PC1      Fa0/1
  PC2      Fa0/2
  PC3      Fa0/3
  PC4      Fa0/4

Use copper straight-through cables for the connections.

## 5. IP Addressing Plan

Configure each PC with the static IPv4 settings below.

  Device   IPv4 address     Subnet mask       Default gateway
  -------- ---------------- ----------------- -----------------
  PC1      `192.168.1.10`   `255.255.255.0`   Leave blank
  PC2      `192.168.1.11`   `255.255.255.0`   Leave blank
  PC3      `192.168.1.12`   `255.255.255.0`   Leave blank
  PC4      `192.168.1.13`   `255.255.255.0`   Leave blank

### Network details

  Setting             Value
  ------------------- ----------------------------------
  Network address     `192.168.1.0`
  Subnet mask         `255.255.255.0`
  CIDR prefix         `/24`
  Broadcast address   `192.168.1.255`
  Usable host range   `192.168.1.1` -- `192.168.1.254`
  Default gateway     Not required for this lab

> **Note:** All four PCs are in the same IP subnet, so they can
> communicate through the switch without a router or default gateway.

## 6. Build the Network in Packet Tracer

1.  Open Cisco Packet Tracer.
2.  Add one Cisco 2960 switch to the workspace.
3.  Add four PCs.
4.  Arrange the devices so the switch is above the PCs.
5.  Select **Connections** and choose a copper straight-through cable.
6.  Connect each PC to the switch ports listed in the topology table.
7.  Wait for the link indicators to turn green.

## 7. Configure the PCs

Repeat these steps for each PC:

1.  Select the PC.
2.  Open the **Desktop** tab.
3.  Select **IP Configuration**.
4.  Select **Static**.
5.  Enter the IPv4 address and subnet mask from the addressing table.
6.  Leave the default gateway and DNS server blank.

For example, configure PC1 with:

``` text
IPv4 Address:  192.168.1.10
Subnet Mask:   255.255.255.0
Default Gateway: (leave blank)
```

## 8. Configure the Cisco Switch

Select the switch, open the **CLI** tab, and enter the following
commands:

``` cisco
enable
configure terminal

hostname SW1
enable secret ZeroScope123
no ip domain-lookup

banner motd #Authorized Access Only - ZeroScope Solutions#

end
copy running-config startup-config
```

When prompted for the destination filename, press **Enter** to accept
the default.

### Verify the switch configuration

Run:

``` cisco
show running-config
show interfaces status
```

Confirm that the hostname is `SW1` and the connected switch ports are
up.

> **Lab note:** The enable secret is a practice password for this
> simulated lab. Do not reuse it on real devices.

## 9. Test Network Connectivity

After configuring all four PCs, test communication between them.

1.  Select PC1.
2.  Open **Desktop**.
3.  Open **Command Prompt**.
4.  Ping the other PCs.

Run:

``` bash
ping 192.168.1.11
ping 192.168.1.12
ping 192.168.1.13
```

You can also test connectivity from the other PCs.

### Expected results

Each ping should receive replies from the destination PC. The first ping
may occasionally time out while ARP information is being learned. Run
the ping again to confirm connectivity.

## 10. Troubleshooting

If a PC cannot reach another PC, check the following:

-   Confirm both PCs have the correct IPv4 addresses.
-   Confirm both PCs use the `255.255.255.0` subnet mask.
-   Make sure no two PCs have the same IP address.
-   Check that each cable is connected to the correct devices.
-   Confirm the switch port and link indicators are up.
-   Run the ping command again after the links become active.

## 11. Challenge Questions

Answer the following questions after completing the lab:

1.  What is the purpose of a network switch?
2.  What does the `/24` prefix represent?
3.  Why can these four PCs communicate without a router?
4.  What could happen if two PCs are assigned the same IPv4 address?
5.  What is the purpose of the `hostname` command?
6.  Which Cisco command displays the current running configuration?
7.  What is the difference between a network address and a broadcast
    address?

## 12. Completion Checklist

-   [ ] Added one Cisco 2960 switch and four PCs.
-   [ ] Connected all PCs to the switch.
-   [ ] Assigned the correct static IPv4 addresses.
-   [ ] Configured the switch hostname and basic settings.
-   [ ] Saved the switch configuration.
-   [ ] Successfully tested connectivity with ping.
-   [ ] Answered the challenge questions.

## 13. Lab Summary

In this lab, you built a basic switched LAN using the `192.168.1.0/24`
network. You configured static IPv4 addressing, applied basic Cisco
switch settings, and tested communication between devices.

This lab establishes the foundation for future networking topics,
including router configuration, default gateways, DHCP, VLANs, trunking,
and inter-VLAN routing.

------------------------------------------------------------------------

**ZeroScope Solutions**\
*Stay Curious. Stay Sharp. Stay Secure.*
