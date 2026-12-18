# Routing Protocol Design

## Learning objectives
Compare routing protocol characteristics and design a stable, scalable, and testable routing policy.

## 1. Design requirements
Before selecting a protocol, document:
- Number of sites, routers, and prefixes.
- Link speeds, latency, and failure characteristics.
- Convergence expectations.
- Required interoperability and vendor mix.
- Policy requirements, including preferred paths and filtering.
- Operational skills, monitoring, and change control.

## 2. Protocol comparison
| Protocol | General model | Typical use |
|---|---|---|
| OSPF | Link-state IGP | Enterprise routed domains |
| IS-IS | Link-state IGP | Large service-provider and enterprise cores |
| EIGRP | Advanced distance-vector | Environments where supported and selected |
| BGP | Path-vector EGP | Inter-AS routing and policy control |

No protocol is universally best. Validate platform support and current standards/vendor guidance.

## 3. Metrics and preference
Routing protocols use different metrics. OSPF cost is commonly based on reference bandwidth and interface bandwidth. BGP policy can consider attributes such as local preference, AS path, origin, and MED. Administrative distance is a vendor-specific mechanism for preferring route sources on a device; it is not a universal protocol metric.

## 4. Resilience and convergence
Design redundant paths intentionally. Test link failure, router failure, and restoration. Understand timers and failure detection mechanisms before changing them; aggressive timers can create instability on lossy or delayed links.

## 5. Policy controls
Use prefix filters, route maps, communities, summarization, and clear redistribution boundaries. Apply least privilege to route advertisement: only advertise prefixes that should be reachable.

## 6. Documentation checklist
Include topology, addressing, autonomous system/area plan, route policy, expected route tables, failover expectations, verification commands, and rollback steps.

## Knowledge check
1. What is the difference between an IGP and an EGP?
2. Why should route advertisements be filtered?
3. What is convergence?
4. Why should timer changes be tested carefully?

## Lab
See [Labs](Labs/README.md) for a protocol comparison and route-policy planning exercise.
