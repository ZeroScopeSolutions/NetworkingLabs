# Lab 01: Explore a Small Network

## Objective
Identify the role of endpoints and network devices, draw a simple topology, and distinguish link capacity from measured throughput and latency.

## Requirements
- Packet Tracer or an isolated home lab.
- Two PCs and one switch.
- A worksheet or Markdown file for observations.

## Topology
PC-A — SW1 — PC-B

## Tasks
1. Place two PCs and one switch in Packet Tracer.
2. Connect each PC to the switch.
3. Record the role of each device and link.
4. Assign PC-A 192.168.10.10/24 and PC-B 192.168.10.11/24.
5. Test connectivity with ping.
6. Record the configured interface speed if the simulator exposes it; explain why that value is not the same as measured application throughput.

## Verification
- Both links show up.
- Both hosts are in the same subnet.
- PC-A can ping PC-B after address resolution.

## Deliverables
Topology screenshot, address table, ping results, and short answers explaining LAN, switch, bandwidth, throughput, and latency.
