# Introduction to Cisco Packet Tracer

Cisco Packet Tracer is a network simulation tool that lets you build network topologies, configure devices, and test connectivity in a virtual lab.

## 1. Start a new lab

1. Open Packet Tracer.
2. Create a new project.
3. Add a router, a switch, and two end devices.
4. Arrange the devices in the workspace.
5. Connect the devices with appropriate Ethernet cables.

Available device models and interface names depend on the Packet Tracer version.

## 2. Build a simple LAN

For this first lab, connect:

- PC-A to Switch port 1.
- PC-B to Switch port 2.
- Switch to Router interface GigabitEthernet0/0.

Assign the end devices:

| Device | IPv4 address | Subnet mask | Default gateway |
|---|---|---|---|
| PC-A | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC-B | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |

## 3. Configure the router

Open the router CLI and enter:

```text
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
end
copy running-config startup-config
```

Use the interface that is actually connected to the switch. Check the device's interface list if the example interface is unavailable.

## 4. Configure the PCs

Open each PC, select its Desktop tab, and open IP Configuration. Enter the address, subnet mask, and default gateway from the table.

## 5. Test connectivity

From PC-A's command prompt:

```text
ping 192.168.10.11
ping 192.168.10.1
```

The first test checks communication with PC-B. The second checks communication with the router interface.

The first ping may take longer while devices learn local addressing information.

## 6. Explore simulation mode

Packet Tracer provides a simulation mode that can help you observe how packets move through a topology. Use it to inspect ARP, ICMP, and other supported protocol events.

## 7. Practice challenges

1. Change PC-B's address to 192.168.10.20 and test again.
2. Configure a second router interface and a separate subnet.
3. Identify the router interface state using `show ip interface brief`.
4. Save the Packet Tracer project.
5. Write down what each device does in the topology.

## Troubleshooting checklist

- Are the correct ports connected?
- Are the interfaces enabled?
- Are IP addresses and subnet masks correct?
- Are the PCs in the intended subnet?
- Is the default gateway correct?
- Are the link indicators showing an active connection?

## Key takeaway

Packet Tracer provides a safe environment to practice network design, Cisco IOS configuration, and troubleshooting before working with physical equipment.
