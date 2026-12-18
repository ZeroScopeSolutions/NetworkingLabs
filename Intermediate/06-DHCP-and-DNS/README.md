# DHCP and DNS

## Learning objectives
Explain automatic host configuration, the DHCP lease process, DNS name resolution, and basic troubleshooting.

## 1. DHCP
Dynamic Host Configuration Protocol automatically provides network configuration to clients. Typical options include an IP address, subnet mask/prefix, default gateway, DNS servers, and lease duration.

The common DHCPv4 DORA sequence:
1. Discover — client searches for a DHCP server.
2. Offer — server proposes a lease.
3. Request — client requests the offered address.
4. Acknowledge — server confirms the lease.

DHCP uses UDP ports 67 (server) and 68 (client). A DHCP relay forwards client broadcasts across routed boundaries to a server.

## 2. DHCP scope planning
A scope should define the subnet, lease pool, exclusions/reservations, gateway, DNS servers, and lease duration. Reserve infrastructure addresses outside the dynamic pool or configure exclusions to avoid conflicts.

Cisco IOS-style DHCP server example:
```text
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.53
```
Use a dedicated server or simulator when appropriate; syntax and capabilities vary.

## 3. DHCP relay
A router interface may use:
```text
ip helper-address 192.168.99.10
```
This forwards supported UDP broadcasts to the specified server. Ensure routing and firewall policy permit the relay traffic.

## 4. DNS
The Domain Name System maps names to records. Common record types:
- A: hostname to IPv4 address.
- AAAA: hostname to IPv6 address.
- CNAME: alias to canonical name.
- MX: mail exchanger.
- NS: authoritative name server.
- TXT: text data often used for verification and email policy.

## 5. Troubleshooting
Windows:
```powershell
ipconfig /all
ipconfig /release
ipconfig /renew
ipconfig /flushdns
nslookup example.com
```
Linux:
```bash
ip addr
resolvectl status
resolvectl query example.com
dig example.com
```
Renewing a lease changes client configuration; use it only on a lab or a system you administer.

## Knowledge check
1. What does DORA stand for?
2. Why are exclusions used in a DHCP scope?
3. What is the purpose of a DHCP relay?
4. What is the difference between A and AAAA records?

## Lab
See [Labs](Labs/README.md) for a DHCP scope and DNS resolution exercise.
