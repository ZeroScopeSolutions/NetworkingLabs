# Lab: Apply an Extended ACL

## Objective
Create a least-privilege policy between two lab subnets and verify both allowed and blocked traffic.

## Scenario
Allow a client subnet to reach one designated lab web host over HTTPS, while blocking other traffic from that client subnet to the protected server subnet. Keep unrelated lab traffic behavior explicit.

## Tasks
1. Build two routed lab subnets.
2. Confirm baseline connectivity before applying policy.
3. Write an extended ACL using the exact source, destination, protocol, and port required.
4. Apply the ACL in the correct direction on the correct interface.
5. Test the allowed flow and at least one denied flow.
6. Inspect ACL counters.
7. Remove the ACL or restore the baseline configuration after testing.

## Verification
Use `show access-lists`, `show ip interface`, and controlled connection tests. Do not use broad permit rules without documenting why they are needed.

## Deliverables
Traffic matrix, sanitized configuration, test results, and explanation of rule order and implicit deny.
