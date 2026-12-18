# Routing Fundamentals: Static and Default Routes

## Learning objectives
Read a routing table, configure static and default routes, understand route specificity, and verify end-to-end reachability.

## 1. Routing table
A routing table contains destination prefixes and forwarding information. Routers use longest-prefix match: among matching routes, the most specific prefix is selected. Route source preference and metrics are considered when routes to the same prefix compete.

Common Cisco IOS route codes include:
- C: directly connected.
- L: local interface address.
- S: static.
- O: OSPF-learned.

## 2. Static route
A static route is manually configured. Example:
```text
ip route 192.168.30.0 255.255.255.0 10.0.0.2
```
This tells the router to forward traffic for 192.168.30.0/24 toward next-hop 10.0.0.2. The next hop must be reachable.

## 3. Default route
A default route is used when no more specific route matches:
```text
ip route 0.0.0.0 0.0.0.0 10.0.0.2
```
A default route is often used toward an upstream router or provider edge. Ensure a valid return path exists.

## 4. Floating static route
A floating static route is configured with a higher administrative distance than the preferred route so it can serve as a backup. Example syntax:
```text
ip route 192.168.30.0 255.255.255.0 10.0.0.6 200
```
The value is platform-specific in behavior and should be selected according to the routing design.

## 5. Verification
```text
show ip route
show ip route static
show ip interface brief
ping <destination>
traceroute <destination>
```

## Troubleshooting
- Check physical and logical interface state.
- Verify next-hop reachability.
- Check the destination prefix and mask.
- Confirm the route is installed.
- Verify the remote router has a return route.
- Inspect ACLs and firewall policy if the route exists but traffic fails.

## Knowledge check
1. What is longest-prefix match?
2. When is a default route used?
3. Why might a static route not appear in the routing table?
4. What is the purpose of a floating static route?

## Lab
See [Labs](Labs/README.md) for a three-router static routing exercise.
