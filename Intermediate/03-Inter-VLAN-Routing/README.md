# Inter-VLAN Routing

## Learning objectives
Explain why VLANs need Layer 3 routing to communicate and compare router-on-a-stick with Layer 3 switch SVIs.

## 1. Routing between VLANs
VLANs separate Layer 2 broadcast domains. A host sends traffic for a remote subnet to its default gateway. A router or Layer 3 switch then forwards the packet according to its routing table and policy.

## 2. Router-on-a-stick
A router uses one physical interface with multiple 802.1Q subinterfaces. The switch port connected to the router is a trunk.

Example router configuration:
```text
interface gigabitEthernet 0/0
 no shutdown
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```
The switch's connected port must carry VLANs 10 and 20. Syntax varies by platform.

## 3. Layer 3 switch SVIs
A multilayer switch can provide a switched virtual interface (SVI) as the default gateway for each VLAN.

```text
ip routing
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
```
The VLANs must exist and have active Layer 2 membership for their SVIs to become operational on many platforms.

## 4. Host configuration
- VLAN 10 host: 192.168.10.10/24, gateway 192.168.10.1.
- VLAN 20 host: 192.168.20.10/24, gateway 192.168.20.1.

## 5. Verify
```text
show ip interface brief
show ip route
show vlan brief
show interfaces trunk
ping 192.168.20.10
```

## 6. Security and troubleshooting
Inter-VLAN routing creates a path; it does not mean every VLAN should be allowed to reach every other VLAN. Apply ACLs or firewall policies based on required business flows. Check VLAN membership, trunk state, SVI state, IP/mask/gateway, routing table, and return path.

## Knowledge check
1. Why does a host need a default gateway for another subnet?
2. What is router-on-a-stick?
3. What is an SVI?
4. Why should inter-VLAN traffic be controlled by policy?

## Lab
See [Labs](Labs/README.md) for a two-VLAN routing exercise.
