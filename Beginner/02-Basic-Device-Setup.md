# Basic Cisco Device Setup

This lesson walks through a simple initial setup for a Cisco IOS router. You will enter configuration mode, rename the router, enable an interface, assign it an IPv4 address, and save the configuration.

Practice in Packet Tracer or on equipment you are authorized to administer.

## 1. Basic router configuration

Enter the following commands in order:

```text
enable
configure terminal
hostname R1
interface g1/0/1
no shutdown
ip address 192.168.1.1 255.255.255.0
exit
end
write
```

> **Note:** Interface names vary by router model and platform. Your device may use a name such as `GigabitEthernet0/0` or `GigabitEthernet0/0/0` instead of `g1/0/1`. Use the interface name that exists on your device.

## 2. What each command does

| Command | Explanation |
| --- | --- |
| `enable` | Enters privileged EXEC mode, which allows access to administrative commands. |
| `configure terminal` | Enters global configuration mode so you can make changes to the device. |
| `hostname R1` | Changes the router's name to `R1`. The command prompt will display the new hostname. |
| `interface g1/0/1` | Selects interface GigabitEthernet 1/0/1 so you can configure that interface. |
| `no shutdown` | Administratively enables the interface. Interfaces may be disabled by default or may have been shut down previously. |
| `ip address 192.168.1.1 255.255.255.0` | Assigns the IPv4 address `192.168.1.1` and subnet mask `255.255.255.0` to the selected interface. |
| `exit` | Leaves interface configuration mode and returns to global configuration mode. |
| `end` | Exits configuration mode and returns to privileged EXEC mode. |
| `write` | Saves the running configuration to startup configuration on platforms that support this command (often equivalent to `write memory`). |

## 3. Verify the interface

After saving, check the interface status:

```text
show ip interface brief
```

Look for the interface you configured. Its IP address should be `192.168.1.1`, and its status and protocol should show `up` when the interface is physically connected to an active device and the link is working.

You can also review the active configuration:

```text
show running-config
```

## 4. Important notes

- The interface name must match an interface that exists on your router.
- The interface may remain down if no active cable or link partner is connected, even after `no shutdown`.
- The address `192.168.1.1/24` is an example for a lab network. Make sure it does not conflict with another device's address.
- On many Cisco IOS devices, `write` is accepted as a shortcut to save the configuration. You can also use `copy running-config startup-config` when needed.
