# Advanced Routing

## Learning objectives
Explore larger routing designs, understand route redistribution and summarization, and evaluate how routing policy affects convergence and reachability.

## 1. Scaling beyond a small routing domain
As networks grow, routing design must account for hierarchy, failure domains, convergence, route scale, and operational complexity. Keep routing domains understandable and document the intended path for important traffic.

## 2. OSPF multi-area design
OSPF areas limit the scope of link-state information. Area 0 is the backbone; non-backbone areas connect through Area Border Routers (ABRs). Plan area boundaries around topology and operational requirements rather than simply organizational labels.

Common checks:
```text
show ip ospf
show ip ospf neighbor
show ip ospf database
show ip route ospf
```

## 3. EIGRP and BGP at a high level
- EIGRP is an advanced distance-vector routing protocol historically associated with Cisco environments.
- BGP is a path-vector protocol used to exchange reachability between autonomous systems and apply routing policy at scale.

Choose protocols based on interoperability, operational requirements, topology, and organizational expertise.

## 4. Route redistribution
Redistribution imports routes from one routing source into another. Poorly controlled redistribution can create loops, suboptimal paths, and route feedback. Use explicit route maps, tagging, filtering, and clear ownership boundaries.

## 5. Route summarization
Summarization advertises an aggregate prefix instead of many more-specific routes. Aggregation can reduce routing table size and limit update scope, but incorrect summaries can create black holes. Verify that the aggregate accurately represents reachable networks.

## 6. Verification and design review
Review routing tables, protocol databases, neighbor state, route metrics, next hops, and failover behavior. Test both forward and return paths. Record expected routes and failure outcomes before implementation.

## Knowledge check
1. Why use multiple OSPF areas?
2. What risks does redistribution introduce?
3. How can summarization create a black hole?
4. What kind of routing policy is commonly applied with BGP?

## Lab
See [Labs](Labs/README.md) for a multi-area routing and summarization design exercise.
