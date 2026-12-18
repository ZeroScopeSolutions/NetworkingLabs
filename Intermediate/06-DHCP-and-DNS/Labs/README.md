# Lab: DHCP and DNS Services

## Objective
Configure a DHCP scope and verify DNS name resolution in a contained lab.

## Requirements
Packet Tracer server device or an isolated DHCP/DNS server and client.

## Tasks
1. Create a LAN using 192.168.10.0/24.
2. Reserve addresses for the gateway and server.
3. Configure a DHCP pool with correct mask, gateway, DNS server, and lease range.
4. Set a client to obtain its address automatically.
5. Verify the lease and renew it.
6. Create or use a lab DNS A record such as `web.lab.example`.
7. Query the record from the client.
8. If using a routed server subnet, configure and verify DHCP relay.

## Verification
Check client lease details, DHCP server scope, and DNS query results. Use `ipconfig /all`, `nslookup`, or `dig` where supported.

## Deliverables
Address plan, scope settings, DNS records, client output, and a brief explanation of DORA.
