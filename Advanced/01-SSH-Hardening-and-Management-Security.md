# SSH Hardening and Management-Plane Security

This lesson covers defensive controls for remote administration of Cisco IOS/IOS XE-style devices. Exact commands and supported features vary by platform and software release.

## 1. Use SSH only

Configure the VTY lines to accept SSH rather than Telnet:

```text
line vty 0 15
 transport input ssh
 login local
```

Use the VTY range supported by your device. If the device has separate VTY ranges, verify that every applicable range has the intended configuration.

## 2. Restrict management sources

Where supported, use a standard access control list (ACL) and a VTY access-class to permit only approved administrator source addresses. The following is a conceptual example; replace the documentation subnet with the actual trusted management subnet in your authorized lab.

```text
configure terminal
ip access-list standard SSH-MANAGEMENT
 permit 192.0.2.0 0.0.0.255
 deny any
exit
line vty 0 15
 access-class SSH-MANAGEMENT in
 transport input ssh
 login local
exit
end
```

The example uses the documentation-only network `192.0.2.0/24`. Do not copy it unchanged into a real environment. Confirm the correct ACL syntax and behavior for your platform before applying it.

## 3. Strengthen administration practices

- Use unique credentials and a supported strong secret format.
- Prefer centralized authentication where the environment supports it and operational requirements justify it.
- Limit management access to a dedicated management VLAN or trusted administration network.
- Avoid exposing device management interfaces directly to the public internet.
- Keep IOS/IOS XE software and device firmware maintained according to vendor guidance.
- Protect configuration backups and remove credentials or secrets before sharing them.
- Maintain console or out-of-band access before changing management ACLs.
- Document approved administrator source addresses and review access periodically.

## 4. Verification checklist

Use supported commands to review the configuration:

```text
show ip ssh
show users
show access-lists
show running-config | section line vty
show running-config | include username
```

Confirm that:
- SSH is enabled and Telnet is not accepted on the management VTY lines.
- The VTY ACL permits only approved administrator sources.
- Local or centralized authentication is configured as intended.
- An authorized administrator can connect.
- A console or out-of-band recovery path remains available.

## 5. Change-management practice

Before changing remote access:
1. Record the current configuration.
2. Confirm console or out-of-band access.
3. Validate the ACL and management subnet.
4. Apply changes during an approved maintenance window when required.
5. Test from an approved administrator address.
6. Confirm that unauthorized sources are denied.
7. Save the configuration only after successful verification.

## Completion challenge

Create a lab design with a dedicated management subnet. Configure SSH-only access, restrict VTY access to the approved management subnet, verify permitted access, and document the recovery procedure. Use only lab systems or networks you are authorized to manage.
