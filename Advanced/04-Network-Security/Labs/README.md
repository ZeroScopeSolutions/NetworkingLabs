# Lab: Review a Segmented Network Security Policy

## Objective
Design trust zones and validate least-privilege traffic flows using simulated VLANs and ACLs.

## Scenario
Create user, server, guest, and management zones. Define only the communication each role requires.

## Tasks
1. Draw the zones and assign documentation/example subnets.
2. Build VLANs and gateways in a simulator.
3. Create a traffic matrix listing source, destination, service, and business reason.
4. Implement narrowly scoped ACL rules for the approved flows.
5. Test both permitted and denied connections.
6. Review management access and unused switch ports.
7. Document logging and time-synchronization requirements.
8. Remove credentials and sensitive details from saved configurations.

## Verification
Every tested flow matches the approved traffic matrix; management access is restricted to the designated lab source.

## Deliverables
Zone diagram, traffic matrix, sanitized configurations, test results, and security review checklist.
