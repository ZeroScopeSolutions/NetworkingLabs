# Lab: Read-Only Network Inventory Automation

## Objective
Create a small local Python script that validates a sample inventory and summarizes device names, management addresses, and roles. This lab does not scan external networks or change device configurations.

## Requirements
Python 3 and a local text editor.

## Sample data
Create a local JSON file with fictional devices using documentation/example addresses, for example:
```json
[
  {"name": "SW1", "address": "192.0.2.10", "role": "switch"},
  {"name": "R1", "address": "192.0.2.1", "role": "router"}
]
```

## Tasks
1. Load the JSON file with Python's `json` module.
2. Validate each address using `ipaddress.ip_address()`.
3. Check required fields and reject duplicate names.
4. Print a sorted inventory summary.
5. Add unit tests for valid records, missing fields, invalid addresses, and duplicate names.
6. Store the script and sample data in Git; keep credentials out of the project.

## Verification
Run the script and unit tests locally. Invalid sample records should produce clear validation errors.

## Deliverables
Python source, fictional sample inventory, tests, and README describing input format and validation behavior.
