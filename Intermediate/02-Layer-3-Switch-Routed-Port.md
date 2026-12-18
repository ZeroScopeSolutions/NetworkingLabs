# Configure a Layer 3 Switch Routed Port

A Layer 3 switch can perform both switching and routing. On supported models, a physical switchport can be changed from a Layer 2 switchport into a Layer 3 routed port.

This is different from assigning a management address to a Layer 2 switch SVI.

## 1. Example addressing plan

| Device/interface | Address |
|---|---|
| Multilayer switch, GigabitEthernet1/0/1 | 10.0.0.1/30 |
| Router connected to the switch | 10.0.0.2/30 |

The /30 subnet mask is `255.255.255.252`. Confirm that the selected subnet is not already in use in your topology.

## 2. Convert the port to a routed port

On a supported Layer 3 switch:

```text
enable
configure terminal
interface gigabitEthernet 1/0/1
no switchport
ip address 10.0.0.1 255.255.255.252
no shutdown
end
```

### Command explanation

- `interface gigabitEthernet 1/0/1` selects the physical port.
- `no switchport` changes the port from Layer 2 switching behavior to Layer 3 routed behavior.
- `ip address` assigns the IPv4 address and subnet mask.
- `no shutdown` administratively enables the interface.

**Platform note:** `no switchport` is available only on supported Layer 3 switches. Do not assume every access switch supports routed physical ports. On a router, you normally configure the IP address directly under the router interface and do not enter `no switchport`.

## 3. Configure the connected router

Use the actual interface connected to the switch. For example:

```text
enable
configure terminal
interface gigabitEthernet 0/0
ip address 10.0.0.2 255.255.255.252
no shutdown
end
```

## 4. Verify

On the switch:

```text
show ip interface brief
show interfaces gigabitEthernet 1/0/1
show running-config interface gigabitEthernet 1/0/1
```

Check that the routed port has the intended address and is operational. Confirm that the connected router interface is also enabled and correctly addressed.

## 5. Enable Layer 3 routing if required

Some multilayer switch platforms require global IP routing to be enabled before routing between Layer 3 interfaces:

```text
configure terminal
ip routing
end
```

Check the platform documentation and lab requirements before enabling this feature.

## 6. Practice

1. Configure a routed port on a supported multilayer switch.
2. Configure the connected router interface in the same subnet.
3. Verify both interfaces.
4. Test connectivity with `ping`.
5. Explain the difference between a routed physical port and an SVI.

## Layer 2 switch management reminder

For a Layer 2 switch, management is commonly configured on a VLAN interface instead:

```text
configure terminal
interface vlan 10
ip address 192.168.10.2 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
end
```

The VLAN must exist and be active, and the switch must have an active Layer 2 port in that VLAN for the SVI to come up on many platforms. The default gateway is used for management traffic destined for other IP networks.
