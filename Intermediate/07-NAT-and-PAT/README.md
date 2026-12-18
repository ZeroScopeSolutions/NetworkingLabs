# NAT and PAT

## Learning objectives
Explain address translation, compare static NAT, dynamic NAT, and PAT, and verify translations in a controlled lab.

## 1. NAT overview
Network Address Translation modifies IP address information as packets pass through a translation device. NAT is commonly used to connect private IPv4 networks to external networks, but it is not itself a security policy.

## 2. Common forms
- Static NAT: fixed one-to-one mapping.
- Dynamic NAT: maps addresses from a configured pool.
- PAT (NAT overload): allows multiple inside hosts to share an outside address by using transport-layer port numbers.

## 3. Cisco IOS-style PAT example
This is a conceptual lab example. Interface names and syntax vary by device:
```text
access-list 1 permit 192.168.10.0 0.0.0.255
interface gigabitEthernet 0/0
 ip nat inside
interface gigabitEthernet 0/1
 ip nat outside
ip nat inside source list 1 interface gigabitEthernet 0/1 overload
```
The inside and outside interfaces must match the topology. The outside interface also needs a valid address and upstream path.

## 4. Verify
```text
show ip nat translations
show ip nat statistics
show access-lists
show ip interface brief
```

## 5. Troubleshooting
- Confirm inside/outside roles.
- Check the ACL matches the intended internal subnet.
- Verify the outside interface is up and has an address.
- Confirm upstream routing and return traffic.
- Inspect translations while generating lab traffic.
- Check that a separate firewall policy permits the desired flows.

## Security considerations
Do not assume NAT blocks unsolicited traffic in every configuration. Use an explicit firewall policy, restrict management access, and log relevant events.

## Knowledge check
1. What problem does PAT solve?
2. How does static NAT differ from dynamic NAT?
3. Why is NAT not a replacement for a firewall?
4. Which command shows active translations?

## Lab
See [Labs](Labs/README.md) for a private-LAN-to-upstream PAT exercise using simulated addresses.
