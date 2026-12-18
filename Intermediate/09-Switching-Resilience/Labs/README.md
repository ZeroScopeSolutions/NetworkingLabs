# Lab: STP and LACP Resilience

## Objective
Observe Spanning Tree Protocol loop prevention and configure a standards-based LACP EtherChannel in a simulator.

## Tasks
1. Build a triangle of three switches with redundant links.
2. Inspect the STP root bridge and port roles.
3. Change bridge priority on a lab switch and observe root election.
4. Configure two parallel compatible links between a switch pair as an LACP channel.
5. Verify that the links form one logical port-channel.
6. In the simulator, disable one member link and observe channel operation.
7. Restore the link and verify the bundle.

## Verification
Use `show spanning-tree`, `show etherchannel summary`, and interface status commands.

## Deliverables
Topology, sanitized configs, STP outputs, EtherChannel summary, and failover observations.
