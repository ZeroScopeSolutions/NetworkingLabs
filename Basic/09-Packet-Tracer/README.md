# Getting Started with Cisco Packet Tracer

## Learning objectives
Create a simple topology, connect devices, configure IP addressing, use simulation mode, and save a lab project.

## 1. What Packet Tracer is
Cisco Packet Tracer is a network simulation and learning environment. It models many common networking concepts and Cisco-style device commands. Simulated behavior may differ from physical equipment and not every feature or command is supported.

Use it for learning and authorized practice, not as proof that a production design will behave identically.

## 2. Start a project
1. Open Packet Tracer and create a new project.
2. Add two end devices and one switch.
3. Connect each PC to the switch using an appropriate Ethernet connection.
4. Assign PC-A 192.168.10.10/24 and PC-B 192.168.10.11/24.
5. Leave the default gateway blank for this same-subnet exercise.
6. Wait for the link indicators to settle.

## 3. Test connectivity
Open a PC's Desktop > Command Prompt and run:
```text
ipconfig
ping 192.168.10.11
```
Run the reverse ping from PC-B to PC-A. If the first ping times out, retry after ARP resolution and check addressing and cabling.

## 4. Realtime and Simulation modes
- Realtime mode shows the network operating continuously.
- Simulation mode lets you inspect events and protocol behavior.
- Use event filters to focus on ARP, ICMP, DNS, DHCP, or other protocols available in the activity.
- Step through events and inspect packet details to understand encapsulation.

## 5. Save and document
Save the project as a `.pkt` file. Use a clear filename, for example `basic-two-pc-lan.pkt`. Add a README or lab notes describing the topology, address plan, test results, and any issues.

## 6. Common troubleshooting
- Confirm the correct cable and port.
- Verify both PCs are in the same subnet.
- Check that interfaces are enabled.
- Allow ARP to complete, then repeat the ping.
- Inspect simulation events for dropped packets.
- Confirm that the correct device and interface were configured.

## Knowledge check
1. What is the difference between Realtime and Simulation mode?
2. Why might the first ping take longer?
3. What does a `.pkt` file contain?
4. Why should lab results include screenshots or a topology diagram?

## Practice
Follow the [Packet Tracer lab](Labs/README.md) to build and document your first LAN.
