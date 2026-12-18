# Lab 04: Observe Ethernet and ARP

## Objective
Observe how a host discovers a local MAC address and how a switch learns source MAC addresses.

## Requirements
Packet Tracer Simulation mode or Wireshark with two lab hosts and one switch.

## Tasks
1. Build a two-PC LAN using 192.168.10.0/24.
2. Clear the hosts' ARP caches if the simulator or operating system allows it.
3. Start a packet capture or Simulation mode.
4. Ping the other host.
5. Inspect the ARP request and reply.
6. Inspect the Ethernet source and destination MAC addresses on the ICMP frames.
7. On a managed Cisco-style switch, inspect `show mac address-table` after traffic has passed.

## Verification
The ARP request is visible before the first unicast exchange when no cache entry exists. The switch learns the source MAC addresses on the corresponding ports.

## Deliverables
Capture screenshot or event notes, ARP table output, MAC table output, and explanation of MAC learning.
