# Cisco Password Hardware Reset Guide

## Cisco 1841 Router

### Needed Items

* USB-to-Console cable

  * Usually blue or has blue writing
* Computer
* Terminal emulator such as **PuTTY**

### Process

#### 1. Connect to the Router

* Connect the console cable between the router's **Console** port and the computer.
* Open **Device Manager** and determine which COM port the console cable is using.

  * Example: `COM3`

#### 2. Configure PuTTY

1. Open **PuTTY**.
2. Go to the **Session** section.
3. Select **Serial**.
4. Enter the COM port found in Device Manager.

   * Example: `COM3`
5. Make sure the serial settings in PuTTY match the router's console settings.

#### 3. Interrupt the Boot Sequence

* Power on or restart the router.
* Interrupt the boot sequence by:

  * Pressing **Pause/Break**, or
  * Ejecting/removing the Flash card during startup if necessary.

You should reach the `ROMMON` prompt.

#### 4. Bypass the Startup Configuration

At the `ROMMON` prompt, enter:

```text
confreg 0x2142
```

Then restart the router:

```text
reset
```

> The router may take a while to boot.

#### 5. Load the Existing Configuration

When asked:

```text
Would you like to enter the initial configuration dialog?
```

Enter:

```text
no
```

At the `Router>` prompt, enter:

```text
enable
```

Load the saved startup configuration into the running configuration:

```text
copy startup-config running-config
```

#### 6. Change the Enable Secret

Enter global configuration mode:

```text
configure terminal
```

Set the new enable secret:

```text
enable secret <new-password>
```

For this setup:

```text
enable secret badpassword
```

Restore the normal configuration register:

```text
config-register 0x2102
```

Exit configuration mode and save:

```text
end
write memory
```

### Test the New Password

Exit privileged EXEC mode:

```text
disable
```

Re-enter privileged EXEC mode:

```text
enable
```

When prompted for the password, enter:

```text
badpassword
```

If the router accepts the password and returns to the `Router#` prompt, the password reset was successful.

---

# Cisco Catalyst 3750 Switch

## Needed Items

* USB-to-Console cable

  * Usually blue or has blue writing
* Computer
* Terminal emulator such as **PuTTY**

## Process

### 1. Connect to the Switch

* Connect the console cable between the switch's **Console** port and the computer.
* Open **Device Manager** and determine which COM port the cable is using.

  * Example: `COM3`

### 2. Configure PuTTY

1. Open **PuTTY**.
2. Go to the **Session** section.
3. Select **Serial**.
4. Enter the COM port found in Device Manager.

   * Example: `COM3`
5. Make sure the serial settings match the switch's console settings.

### 3. Interrupt the Boot Sequence

* Power-cycle the switch.
* Hold the **MODE** button for approximately **15 seconds** during startup.

This should interrupt the normal boot process and provide access to the boot loader.

### 4. Initialize Flash

Enter:

```text
flash_init
```

View the contents of flash storage:

```text
dir flash:
```

Rename the existing configuration file:

```text
rename flash:config.text flash:config.old
```

### 5. Boot the Switch

Enter:

```text
boot
```

If prompted to enter the initial configuration dialog, press:

```text
n
```

Enter privileged EXEC mode:

```text
enable
```

### 6. Restore the Existing Configuration

Rename the configuration file back:

```text
rename flash:config.old flash:config.text
```

Load the configuration into the running configuration:

```text
copy flash:config.text system:running-config
```

### 7. Change the Enable Secret

Enter global configuration mode:

```text
configure terminal
```

Set the new enable secret:

```text
enable secret <new-secret-password>
```

For example:

```text
enable secret badpassword
```

Exit configuration mode:

```text
end
```

Save the configuration:

```text
write memory
```

### 8. Test the New Password

Exit privileged EXEC mode:

```text
disable
```

Then enter:

```text
enable
```

Enter the new password when prompted.

If the switch returns to the privileged `Switch#` prompt, the password reset was successful.
