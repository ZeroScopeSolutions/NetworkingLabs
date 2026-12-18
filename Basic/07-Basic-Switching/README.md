# Basic Switching

## Learning objectives
Connect hosts to a switch, understand access ports and MAC learning, and perform a safe initial switch configuration in a lab.

## 1. Switching basics
An Ethernet switch forwards frames within a Layer 2 network. It learns source MAC addresses on incoming ports and uses its MAC address table to forward known unicast traffic.

A VLAN creates a separate Layer 2 broadcast domain. At this level, use the default VLAN in an isolated practice topology; VLAN configuration is covered in Intermediate.

## 2. Initial Cisco IOS configuration
The following is a generic example for a Cisco IOS-style switch. Exact commands and interface names vary by model and simulator.

```text
enable
configure terminal
hostname SW1
no ip domain-lookup
enable secret <choose-a-lab-secret>
line console 0
 logging synchronous
 password <choose-a-lab-console-password>
 login
exit
interface vlan 1
 ip address 192.168.10.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.10.1
end
copy running-config startup-config
```

Do not use these example values on a production device. Prefer secure management access and unique credentials; never commit real passwords to Git.

## 3. Inspect switch status
```text
show version
show interfaces status
show mac address-table
show ip interface brief
show running-config
```

The switch management SVI is not the same thing as a routed physical interface. On a Layer 2 switch, the default gateway is used for management traffic leaving the local subnet.

## 4. Interface checks
```text
configure terminal
interface gigabitEthernet 0/1
 description Connection-to-PC-A
 no shutdown
end
show interfaces gigabitEthernet 0/1
```

Confirm the correct interface name for your device. Avoid changing speed or duplex unless the design requires it and both ends are configured consistently.

## 5. Save and back up
Use `copy running-config startup-config` to save the active configuration to startup configuration on IOS devices. Export or record a sanitized copy of your lab configuration.

## Troubleshooting
- Verify cable type and connection.
- Check interface status and error counters.
- Confirm the host NIC is enabled.
- Check that hosts are in the same subnet for a same-LAN test.
- Inspect the MAC address table after generating traffic.
- Confirm management IP and gateway settings.

## Knowledge check
1. What does a switch learn from a received Ethernet frame?
2. What is an access port?
3. What does an SVI provide?
4. Why should credentials not be stored in a public repository?

## Practice
Follow the [basic switching lab](Labs/README.md) and capture the MAC table before and after host traffic.
