# Basic Cisco Device Setup

This lesson covers a few first configuration steps for a Cisco IOS router or switch.

Practice in Packet Tracer or on equipment you are authorized to administer.

## 1. Enter configuration mode

```text
enable
configure terminal
```

## 2. Set the device hostname

```text
hostname R1
```

The prompt will now use the hostname, for example `R1(config)#`.

## 3. Configure an enable secret

```text
enable secret Use-A-Unique-Lab-Secret
```

Replace the example with a unique secret for your lab. Do not use this sample value on a real device.

## 4. Create a local administrator account

```text
username netadmin privilege 15 secret Use-A-Different-Unique-Secret
```

Use a unique password and protect access to device configuration.

## 5. Exit and save the configuration

```text
end
copy running-config startup-config
```

The running configuration is active in memory. Saving copies the current configuration to startup configuration so it can be loaded after a reboot.

## 6. Verify the settings

```text
show running-config
show version
```

## Practice

1. Set the hostname to `R1`.
2. Configure an enable secret.
3. Create a local administrator account.
4. Save the configuration.
5. Use `show running-config` to verify your changes.

## Notes

- Password and authentication features can vary by platform and software release.
- Use SSH and appropriate access controls for remote management.
- Do not expose device management interfaces directly to untrusted networks.
