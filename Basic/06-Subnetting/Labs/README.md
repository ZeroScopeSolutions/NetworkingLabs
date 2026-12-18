# Lab 06: Build an IPv4 Subnet Plan

## Objective
Calculate subnet boundaries and allocate non-overlapping subnets for a small organization.

## Scenario
Create four LANs from the documentation-only address block 192.0.2.0/24. Required host counts are 50, 25, 12, and 6.

## Tasks
1. For each LAN, choose the smallest prefix that meets the host requirement.
2. Calculate network address, mask, first/last usable address, and broadcast address.
3. Allocate the largest subnet first, then continue with non-overlapping aligned boundaries.
4. Reserve the first usable address in each subnet for the gateway.
5. Record the unused address space for future growth.
6. Validate your calculations with a subnet calculator or scripting language, then independently check the results.

## Verification
Your subnets must not overlap, every requested host count must fit, and all network/broadcast boundaries must be correct.

## Deliverables
A subnet allocation table, calculation notes, and explanation of why variable-length subnetting reduces address waste.
