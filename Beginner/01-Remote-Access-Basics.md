# Remote Access Basics: Telnet and SSH

## 1. What is remote access?

Remote access lets an administrator connect to a router or switch from another computer and manage it through a command-line interface. On Cisco IOS devices, remote terminal sessions commonly use Virtual Terminal (VTY) lines.

A management IP address must be configured and reachable before a remote connection can work.

## 2. Telnet and SSH

| Feature | Telnet | SSH |
|---|---|---|
| Default TCP port | 23 | 22 |
| Encrypts the session | No | Yes |
| Protects credentials in transit | No | Yes, through encryption |
| Recommended for administration | No | Yes |

Telnet sends session information in plaintext. SSH encrypts the connection. Use SSH for device administration; only use Telnet in a closed learning lab to understand the protocol and its security limitations.

## 3. Basic connectivity checks

From an authorized computer, check whether the device's management address is reachable:

```bash
ping 192.168.1.1
```

Replace the example address with the management IP assigned to your lab device.

If SSH is already configured on the device, connect with:

```bash
ssh admin@192.168.1.1
```

Some SSH clients use this equivalent format:

```bash
ssh -l admin 192.168.1.1
```

Replace the username and IP address with the values supplied by your lab administrator.

## 4. Key terms

- **Management IP:** The address used to reach the device for administration.
- **VTY lines:** Virtual terminal lines that accept remote command-line sessions.
- **Authentication:** The process of verifying who is connecting.
- **Encryption:** Protecting data so it cannot be read easily by someone intercepting the traffic.
- **SSH:** Secure Shell, an encrypted protocol for remote administration.

## 5. Beginner practice

1. Identify the management IP address in your lab topology.
2. Check connectivity with `ping`.
3. Identify whether the device is configured for SSH.
4. Connect using the SSH command provided by your instructor or lab setup.
5. In your own words, explain why Telnet is not suitable for production administration.

## Next step

Continue to [Intermediate: Cisco IOS Telnet and SSH Configuration](../Intermediate/01-Cisco-IOS-Telnet-SSH-Configuration.md).

For the full command reference, see [Cisco Remote Management: Telnet and SSH](../docs/Cisco-IOS-Remote-Access-Telnet-SSH.md).
