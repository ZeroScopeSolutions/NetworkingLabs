# Cisco IOS CLI Basics

This lesson introduces the Cisco IOS command-line interface (CLI), the main command modes, and how to move between them.

## 1. Connect to the device

For a first-time local setup, connect a computer to the device's console port using a compatible console cable and terminal application. Select the serial connection settings required by the device documentation. You may also access a configured device through an authorized SSH session.

## 2. Understand the command prompts

Cisco IOS uses different command modes. The prompt indicates the mode you are currently using.

| Mode | Example prompt | Purpose |
|---|---|---|
| User EXEC | `Router>` | Basic status and connectivity commands |
| Privileged EXEC | `Router#` | Monitoring, troubleshooting, and configuration access |
| Global configuration | `Router(config)#` | Configure device-wide settings |
| Interface configuration | `Router(config-if)#` | Configure a specific interface |

## 3. Enter privileged EXEC mode

At the user EXEC prompt, enter:

```text
enable
```

The prompt changes from `Router>` to `Router#`. If an enable password or secret is configured, IOS will request it.

## 4. Enter global configuration mode

From privileged EXEC mode:

```text
configure terminal
```

The prompt changes to:

```text
Router(config)#
```

You can now configure device settings.

## 5. Enter interface configuration mode

From global configuration mode, select an interface. The interface name depends on the device:

```text
interface gigabitEthernet 0/0
```

The prompt changes to:

```text
Router(config-if)#
```

On another device, the interface might be named `GigabitEthernet1/0/1`, `GigabitEthernet0/1`, or something else. Use `show ip interface brief` in privileged EXEC mode to see the available interfaces.

## 6. Move between modes

| Command | Action |
|---|---|
| `exit` | Move back one configuration level |
| `end` | Leave configuration mode and return to privileged EXEC |
| `Ctrl+Z` | Also return to privileged EXEC on supported terminals |
| `disable` | Leave privileged EXEC and return to user EXEC |

## 7. Helpful starter commands

Run these from privileged EXEC mode:

```text
show version
show running-config
show startup-config
show ip interface brief
show interfaces
```

## Practice

1. Connect to a router in Packet Tracer.
2. Identify the prompt you start at.
3. Enter privileged EXEC mode with `enable`.
4. Enter global configuration mode.
5. Select one interface.
6. Use `exit` and `end` to return to earlier modes.
7. Run `show ip interface brief` from privileged EXEC mode.

## Key takeaway

The common configuration path is:

```text
Router> enable
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)#
```

The interface name is an example. Always confirm the correct interface on your device before making changes.
