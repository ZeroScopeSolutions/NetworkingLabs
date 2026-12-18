# Configure a Router Interface with an IPv4 Address

This lesson shows how to enter a router interface and assign it an IPv4 address and subnet mask.

## 1. Understand the command sequence

The general workflow is:

1. Enter privileged EXEC mode.
2. Enter global configuration mode.
3. Select the interface.
4. Assign the IPv4 address and subnet mask.
5. Enable the interface.
6. Verify its status.

## 2. Example topology

For this example, configure a router interface with:

| Setting | Example |
|---|---|
| Device | R1 |
| Interface | GigabitEthernet0/0 |
| IPv4 address | 192.168.1.1 |
| Subnet mask | 255.255.255.0 |

These are example values. Use an address that matches your own lab topology.

## 3. Configure the interface

```text
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
end
```

### What each command does

| Command | Explanation |
|---|---|
| `enable` | Enters privileged EXEC mode |
| `configure terminal` | Enters global configuration mode |
| `interface gigabitEthernet 0/0` | Selects the router interface |
| `ip address 192.168.1.1 255.255.255.0` | Assigns the IPv4 address and subnet mask |
| `no shutdown` | Administratively enables the interface |
| `end` | Returns to privileged EXEC mode |

Some routers use different interface names, such as `GigabitEthernet0/1` or `GigabitEthernet1/0/1`. Check the device before selecting an interface.

## 4. Verify the interface

```text
show ip interface brief
show interfaces gigabitEthernet 0/0
show running-config
```

Look for the correct IP address and an interface status of `up/up`. If the interface is down, check cabling, the connected device, and whether the other end is enabled. An interface can remain down even after `no shutdown` if there is no active physical connection.

## 5. Save the configuration

```text
copy running-config startup-config
```

## 6. Common mistakes

- Selecting the wrong interface name.
- Using an IP address that belongs to a different subnet.
- Entering the subnet mask incorrectly.
- Forgetting `no shutdown`.
- Having no active cable or powered device on the other end.
- Assigning the same IP address to more than one device.

## Practice lab

Configure a second router interface using a different subnet. Verify both interfaces with `show ip interface brief`. Record the interface name, IP address, and status.

## Important distinction: router vs. Layer 2 switch

A router interface commonly accepts an IP address directly. A standard Layer 2 switch access port usually does not. For switch management, an IP address is commonly configured on a switched virtual interface (SVI), such as `interface vlan 10`. A Layer 3 switch can also support routed physical ports; see the Intermediate lesson on routed switch ports.
