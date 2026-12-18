# Remote Management on Cisco Equipment: Telnet and SSH

Network administrators can manage Cisco routers and switches remotely through the device's Virtual Terminal (VTY) lines. Telnet and Secure Shell (SSH) are two protocols that can provide this remote command-line access.

## 1. Telnet vs. SSH

| Feature | Telnet | SSH |
|---|---|---|
| Purpose | Remote command-line access | Secure remote command-line access |
| Encryption | None; session data is sent in plaintext | Encrypts the session |
| Credentials | Can be exposed to anyone able to capture the traffic | Protected by the encrypted connection |
| Typical TCP port | 23 | 22 |
| Recommendation | Lab demonstrations only; avoid on production networks | Preferred method for device administration |

**Use SSH whenever possible.** Telnet does not encrypt usernames, passwords, or commands. SSH encrypts the connection and is the standard choice for securely administering network equipment.

Both protocols connect an administrator's terminal to a Cisco device's VTY lines. After authentication, the administrator can use the IOS command-line interface according to the account's privilege level.

## 2. Before configuring remote access

- Configure and verify a reachable management IP address on the router or switch.
- Confirm that the administrator's computer has IP connectivity to that address.
- Use a strong, unique password and replace all example credentials below.
- Restrict management access to trusted administrator networks. Use management VLANs and VTY access-class ACLs where appropriate.
- VTY line ranges vary by platform. Some devices support lines 0–4; others support 0–15. Use the range supported by your equipment.
- These examples use Cisco IOS/IOS XE-style commands. Syntax and feature support can vary by model and software release.

## 3. Telnet configuration (lab demonstration only)

This example enables Telnet on the VTY lines and uses the local username database for login.

```text
enable
configure terminal
enable secret YourEnablePassword
username admin privilege 15 secret YourUserPassword
line vty 0 15
 transport input telnet
 login local
 exit
exit
copy running-config startup-config
```

### What the commands do

- `enable` — enters privileged EXEC mode.
- `configure terminal` — enters global configuration mode.
- `enable secret` — sets the password used to enter privileged EXEC mode.
- `username admin privilege 15 secret ...` — creates a local administrator account with privilege level 15.
- `line vty 0 15` — selects the VTY lines used for remote terminal sessions (if supported).
- `transport input telnet` — permits incoming Telnet connections on those lines.
- `login local` — authenticates users against the local username database.
- `copy running-config startup-config` — saves the configuration.

**Security warning:** This configuration is for an isolated learning lab only. Telnet sends credentials and session traffic without encryption. Do not expose Telnet to the internet or use it to administer production equipment.

## 4. SSH configuration (recommended)

SSH requires a hostname, domain name, and RSA key pair on typical Cisco IOS/IOS XE devices. This example enables SSH version 2 and local user authentication.

```text
enable
configure terminal
hostname R1
ip domain name example.local
crypto key generate rsa modulus 2048
ip ssh version 2
username admin privilege 15 secret StrongPassword123
line vty 0 4
 login local
 transport input ssh
 exit
copy running-config startup-config
```

### What the commands do

- `hostname R1` — assigns the device hostname.
- `ip domain name example.local` — sets the domain component used when generating the device identity and RSA keys.
- `crypto key generate rsa modulus 2048` — generates a 2048-bit RSA key pair used by SSH. The device may prompt for confirmation or a key name depending on the IOS release.
- `ip ssh version 2` — enables SSH version 2.
- `username admin privilege 15 secret ...` — creates a local administrator account.
- `line vty 0 4` — selects VTY lines 0 through 4. Configure the remaining VTY lines too if the platform has additional lines and you want SSH access on all of them.
- `login local` — uses the local username database.
- `transport input ssh` — permits SSH and does not permit Telnet on the selected lines.
- `copy running-config startup-config` — saves the configuration.

Replace the sample username password with a strong, unique password before using the configuration. The hostname and domain name must be set before generating the RSA keys. If the device already has suitable keys, review its current SSH configuration before generating new ones.

## 5. Connecting to the Cisco device

From a terminal on a computer that can reach the device's management IP:

Telnet (lab only):

```bash
telnet 192.168.1.1
```

SSH (recommended):

```bash
ssh -l admin 192.168.1.1
```

Replace `192.168.1.1` with the actual management IP address. The SSH client may ask you to verify the device's host key the first time you connect. Confirm it only after checking that you are connecting to the intended device.

## 6. Verify the configuration

On the Cisco device, use these commands where supported:

```text
show ip interface brief
show users
show running-config | section line vty
show running-config | include username
show ip ssh
```

- Verify the management interface has the expected IP address and is up.
- Confirm the VTY configuration allows the intended protocol.
- Check that SSH is enabled and using version 2.
- Test access from an authorized computer on the management network.

If the connection fails, check IP reachability, routing, ACLs/firewall rules, VTY line configuration, credentials, and whether the device supports the commands used.

## 7. Best practices

1. Prefer SSH over Telnet.
2. Permit management connections only from trusted administrator addresses or a dedicated management network.
3. Use unique credentials and protect configuration backups.
4. Disable unused remote-access methods.
5. Keep device software updated and review management access regularly.
6. Test changes in a lab first and maintain console or out-of-band access so you do not lock yourself out.

For additional Cisco command references, see the [Cisco IOS Troubleshooting Command Reference](Cisco-IOS-Troubleshooting-Commands.md).
