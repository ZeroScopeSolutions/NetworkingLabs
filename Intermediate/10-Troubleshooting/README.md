# Network Troubleshooting Methodology

## Learning objectives
Use a repeatable troubleshooting process, gather evidence, isolate faults by layer, and document a resolution.

## 1. A repeatable workflow
1. Define the problem and its impact.
2. Identify recent changes and collect symptoms.
3. Establish a baseline and reproduce the issue safely.
4. Form a testable hypothesis.
5. Test one change or variable at a time.
6. Apply the approved fix.
7. Verify service and monitor for recurrence.
8. Document cause, evidence, resolution, and follow-up.

## 2. Work from the host outward
Check:
- Physical link, Wi-Fi association, and interface state.
- IP address, prefix, gateway, and DNS settings.
- Local gateway reachability.
- Route table and next hop.
- DNS resolution.
- Application/service availability.
- Firewall, ACL, and proxy policy.

## 3. Cisco switch and router show commands
Use the [Cisco IOS troubleshooting command reference](../../docs/Cisco-IOS-Troubleshooting-Commands.md) for the expanded command library and explanations. Start with these common checks:

    show interfaces status
    show interfaces counters errors
    show ip interface brief
    show vlan brief
    show interfaces trunk
    show mac address-table
    show spanning-tree
    show etherchannel summary
    show ip route
    show arp
    show access-lists
    show logging

For example, the shorthand `sh ip int brief` means `show ip interface brief`. Use full commands while learning.

## 4. Host-side commands
Windows:
```powershell
ipconfig /all
ping <address>
tracert <destination>
nslookup <name>
arp -a
route print
netstat -ano
```

Linux:
```bash
ip addr
ip route
ip neigh
ping -c 4 <address>
traceroute <destination>
dig <name>
ss -tuln
```

Cisco IOS:
```text
show interfaces status
show interfaces
show ip interface brief
show ip route
show vlan brief
show interfaces trunk
show access-lists
show logging
```

## 5. Interpret test results carefully
- Ping failure does not always prove a host is down; ICMP may be filtered.
- Successful ping does not prove an application is healthy.
- Traceroute may show incomplete hops when intermediate devices do not respond.
- DNS cache and ARP cache can affect observations.
- Compare results from more than one point when possible.

## 6. Packet capture
A packet capture can reveal DNS failures, retransmissions, TCP handshakes, resets, and unexpected traffic. Capture only on networks and devices you own or are authorized to administer. Minimize captured data and protect files that may contain sensitive information.

## 7. Incident notes template
Record date/time, affected users/systems, symptoms, scope, recent changes, tests performed, evidence, root cause, corrective action, verification, and prevention steps. Avoid including passwords, tokens, or personal data.

## Knowledge check
1. Why should you test one variable at a time?
2. What can a failed ping tell you—and what can it not prove?
3. Why is a baseline useful?
4. What belongs in a troubleshooting record?

## Lab
See [Labs](Labs/README.md) for a fault-isolation exercise with intentionally incorrect lab settings.
