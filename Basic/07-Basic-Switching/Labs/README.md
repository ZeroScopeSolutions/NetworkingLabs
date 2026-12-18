# Lab 07: Initial Switch Configuration

## Objective
Apply a basic switch identity and management configuration, then verify interface and MAC learning behavior.

## Requirements
Packet Tracer or an isolated Cisco-compatible switch lab, one switch, and one PC.

## Tasks
1. Connect a PC to the switch.
2. Configure a hostname such as SW1.
3. Configure a management SVI using 192.168.10.2/24.
4. Configure the PC as 192.168.10.10/24.
5. Verify interface and management status.
6. Generate traffic and inspect the MAC address table.
7. Save the lab configuration.
8. Remove all secrets from any configuration file before adding it to the repository.

## Suggested checks
```text
show ip interface brief
show interfaces status
show mac address-table
show running-config
```

## Verification
The switch has the expected hostname and management address, the connected port is operational, and the PC's MAC address is learned.

## Deliverables
Sanitized configuration, command outputs, and a short note explaining management SVI versus a switch access port.
