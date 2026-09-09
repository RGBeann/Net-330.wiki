# Lab 2-1: Subnet Design

## Cisco IOS Modes and Navigation

Cisco switches and routers use different command modes. The command prompt changes depending on the mode you are currently in.

| Mode | Prompt Example | Command to Enter |
|---|---|---|
| User EXEC | `Switch>` | Default mode |
| Privileged EXEC | `Switch#` | `enable` |
| Global Configuration | `Switch(config)#` | `configure terminal` |
| Interface Configuration | `Switch(config-if)#` | `interface <interface>` |
| VLAN Configuration | `Switch(config-vlan)#` | `vlan <VLAN ID>` |

Common navigation commands:

```text
enable
configure terminal
conf t
exit
end

You can tell which mode you are in by looking at the prompt.

Switch>              User EXEC
Switch#              Privileged EXEC
Switch(config)#       Global Configuration
Switch(config-if)#    Interface Configuration
Switch(config-vlan)#  VLAN Configuration
Creating VLANs

To create a VLAN, enter global configuration mode and use the vlan command.

enable
configure terminal
vlan 10
name ADMIN
exit

Another example:

vlan 20
name GUEST
exit

To verify the VLANs:

show vlan brief
Configuring Access Ports

An access port is normally assigned to one VLAN and is commonly used for end devices such as computers, printers, and phones.

Example:

configure terminal
interface gigabitEthernet 0/1
switchport mode access
switchport access vlan 10
no shutdown
exit

The main access port commands are:

switchport mode access
switchport access vlan 10
Configuring Trunk Ports

A trunk port carries traffic for multiple VLANs and is commonly used between switches or between a switch and router.

Example:

configure terminal
interface gigabitEthernet 0/24
switchport mode trunk
no shutdown
exit

To allow only certain VLANs across the trunk:

switchport trunk allowed vlan 10,20

To verify trunk ports:

show interfaces trunk
Configuring Interface Ranges

The interface range command allows multiple interfaces to be configured at the same time.

Example:

configure terminal
interface range gigabitEthernet 0/1 - 10
switchport mode access
switchport access vlan 10
no shutdown
exit

Another example:

interface range fastEthernet 0/1 - 12
switchport mode access
switchport access vlan 20
no shutdown
exit

Multiple groups of interfaces can also be selected:

interface range gigabitEthernet 0/1 - 4, gigabitEthernet 0/10 - 12
Useful Verification Commands
show vlan brief
show interfaces trunk
show running-config
show interfaces gigabitEthernet 0/1
show interfaces gigabitEthernet 0/1 switchport