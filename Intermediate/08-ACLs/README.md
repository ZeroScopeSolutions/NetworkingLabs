# Access Control Lists (ACLs)

## Learning objectives
Understand ACL processing, distinguish standard and extended ACLs, write least-privilege rules, and verify their placement and behavior.

## 1. ACL purpose
An access control list is an ordered set of permit and deny conditions. Routers and firewalls use policy rules to control traffic. On Cisco IOS, ACLs have an implicit deny at the end, so traffic not explicitly permitted is denied when the ACL is applied.

## 2. Standard and extended ACLs
- Standard IPv4 ACLs traditionally match source IPv4 addresses.
- Extended ACLs can match source/destination addresses, protocols, and ports.
- Named ACLs make policies easier to identify and maintain.

## 3. Example extended ACL
Allow a lab subnet to access a specific web server over HTTPS, then deny other traffic from that source to the protected subnet:
```text
ip access-list extended LAB-WEB-ONLY
 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq 443
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
```
This example is illustrative; policy order and the final permit must be chosen based on the full security requirement. Do not copy a broad permit into a real network without reviewing the intended default behavior.

Apply an ACL to an interface and direction only after validating the traffic path:
```text
interface gigabitEthernet 0/0
 ip access-group LAB-WEB-ONLY in
```

## 4. Wildcard masks
A wildcard mask is the inverse of a subnet mask. For a /24 network, the subnet mask is 255.255.255.0 and the wildcard mask is 0.0.0.255.

## 5. Verify
```text
show access-lists
show ip interface
show running-config
```
Use counters and controlled test traffic to verify both permitted and denied cases.

## 6. Troubleshooting and safe design
- Confirm ACL direction and interface.
- Check rule order; the first matching entry is applied.
- Validate source and destination addresses, protocol, and ports.
- Consider return traffic and stateful devices in the path.
- Keep policies narrow, documented, and reviewed.
- Avoid locking yourself out of management access; use console or rollback access during lab changes.

## Knowledge check
1. What does the implicit deny mean?
2. How does an extended ACL differ from a standard ACL?
3. Why does rule order matter?
4. What does an inbound ACL inspect?

## Lab
See [Labs](Labs/README.md) for a controlled permit/deny policy exercise.
