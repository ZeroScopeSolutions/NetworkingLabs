# Network Automation

## Learning objectives
Understand automation workflows, use structured data and version control, and design repeatable, validated configuration changes.

## 1. Why automate?
Automation can improve consistency, reduce repetitive work, and make changes easier to review. It also increases the impact of mistakes, so validation, access control, backups, and rollback planning are essential.

## 2. Common approaches
- Python scripts using approved device APIs or libraries.
- Ansible playbooks for repeatable configuration and state management.
- REST APIs for controller-based network platforms.
- Templates and structured data such as YAML or JSON.
- Git for change history, review, and collaboration.

## 3. Safe workflow
1. Define the intended change and authorized device scope.
2. Collect current state using read-only methods.
3. Validate input data and templates.
4. Review the proposed configuration diff.
5. Test against a simulator or lab device.
6. Obtain approval before production changes.
7. Apply in a controlled maintenance window.
8. Verify outcome and retain rollback information.

## 4. Example Python data validation
```python
import ipaddress

subnets = ["192.0.2.0/24", "198.51.100.0/24"]

for value in subnets:
    network = ipaddress.ip_network(value, strict=True)
    print(f"{network} has {network.num_addresses} addresses")
```
These are documentation-only example ranges. Input validation should reject malformed or overlapping prefixes when the design requires unique subnets.

## 5. Ansible concepts
Ansible playbooks describe desired tasks, inventory identifies authorized hosts, and modules perform actions. Use secure credential handling such as approved secret stores; do not place passwords or tokens in playbooks or commit them to Git.

## 6. Quality controls
Use linting, schema validation, unit tests, idempotence checks, staged deployment, peer review, logging, and rollback plans. Prefer read-only discovery before changes.

## Knowledge check
1. Why is idempotence useful?
2. What belongs in version control?
3. Why should a proposed diff be reviewed?
4. How should automation credentials be stored?

## Lab
See [Labs](Labs/README.md) for a read-only inventory and address-validation exercise using a local sample dataset.
