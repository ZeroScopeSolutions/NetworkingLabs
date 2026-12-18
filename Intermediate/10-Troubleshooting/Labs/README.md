# Lab: Troubleshoot a Misconfigured Network

## Objective
Use a structured troubleshooting method to identify and fix several intentionally introduced faults.

## Lab faults
In a Packet Tracer or isolated topology, introduce faults such as:
- Incorrect host subnet mask.
- Wrong default gateway.
- Switch access port assigned to the wrong VLAN.
- Trunk allowed-VLAN list missing a required VLAN.
- Incorrect static route or missing return route.
- ACL rule that blocks a required lab flow.

## Tasks
1. Record the expected network behavior before introducing faults.
2. Test from the endpoint and capture symptoms.
3. Gather interface, addressing, VLAN, routing, and policy evidence.
4. Form one hypothesis at a time and test it.
5. Correct each fault and verify the expected service.
6. Document root cause and preventive control.

## Verification
All intended lab traffic works, and the final configuration matches the documented topology and policy.

## Deliverables
Issue log with symptom, evidence, root cause, fix, verification, and lesson learned. Restore the clean baseline at the end.
