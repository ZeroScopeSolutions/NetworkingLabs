# Cisco IOS Telnet and SSH Configuration

This lesson introduces local user authentication and VTY configuration on Cisco IOS/IOS XE-style equipment. Practice in Packet Tracer or on equipment you are authorized to administer.

## 1. Configure a local user

```text
enable
configure terminal
username admin privilege 15 secret ReplaceWithAUniquePassword
```

The `secret` keyword stores the local account secret in the device configuration using the platform's supported secret format. Never reuse the sample placeholder as a real password.

## 2. Telnet demonstration (isolated lab only)

The following shows how a VTY line can be configured to accept Telnet. Telnet is unencrypted and must not be used for production or internet-facing management.

```text
line vty 0 4
 login local
 transport input telnet
 exit
```

## 3. Configure SSH

```text
hostname R1
ip domain name lab.example
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
 exit
```

The device may prompt for key-generation details. Follow the prompts for your lab platform. VTY ranges vary; some devices provide additional lines such as 5–15.

## 4. Save and verify

```text
end
copy running-config startup-config
show ip interface brief
show ip ssh
show running-config | section line vty
show running-config | include username
show users
```

Check that:
- The management interface has the expected IP address and is operational.
- SSH is enabled and uses version 2.
- The VTY lines permit SSH and use local authentication.
- The intended local account exists.

## 5. Connect from an authorized computer

```bash
ssh admin@192.168.1.1
```

Use the actual management address for your lab. If the connection fails, check IP connectivity, routing, ACLs, VTY configuration, account credentials, and platform support.

## Practice tasks

1. Configure a local administrator account with a unique lab password.
2. Enable SSH version 2.
3. Configure all required VTY lines to accept SSH only.
4. Save the configuration.
5. Use the verification commands and record the results.
6. Explain why `transport input ssh` is safer than permitting Telnet.

## Next step

Continue to [Advanced: SSH Hardening and Management-Plane Security](../Advanced/01-SSH-Hardening-and-Management-Security.md).
