# Lab 08: Route Between Two LANs

## Objective
Connect two IPv4 subnets using one router and verify end-to-end connectivity.

## Topology and address plan
- R1 G0/0: 192.168.10.1/24
- R1 G0/1: 192.168.20.1/24
- PC-A: 192.168.10.10/24, gateway 192.168.10.1
- PC-B: 192.168.20.10/24, gateway 192.168.20.1

## Tasks
1. Build the topology in Packet Tracer.
2. Configure both router interfaces and enable them.
3. Configure each PC address and default gateway.
4. Verify router interface status and routing table.
5. Ping each PC's local gateway.
6. Ping from PC-A to PC-B and back.
7. Temporarily disable one router interface in the simulator, observe the result, and restore it.

## Suggested checks
```text
show ip interface brief
show ip route
ping 192.168.20.10
```

## Verification
Both router interfaces are up/up, both connected routes appear, and the hosts can communicate through R1.

## Deliverables
Topology, configurations with secrets removed, routing table, ping results, and fault observation.
