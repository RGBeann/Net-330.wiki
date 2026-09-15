# DHCP in Packet Tracer

## Overview

In this lab, I configured a DHCP server in Packet Tracer so client devices could automatically receive IP addresses for each VLAN.

DHCP Server:

```text
DHCP-01
IP Address: 10.17.14.2
Gateway: 10.17.14.1
```

---

## DHCP Pools

The DHCP service was enabled under:

`Server > Services > DHCP`

The existing `serverPool` was used for VLAN 1 Management, and separate pools were created for each user VLAN.

| Pool | Gateway | Start IP | Subnet Mask | Max Users |
|---|---|---|---|---:|
| serverPool | 10.17.14.1 | 10.17.14.100 | 255.255.255.0 | 155 |
| FacStaff | 10.17.15.1 | 10.17.15.20 | 255.255.255.0 | 200 |
| Student | 10.17.12.1 | 10.17.12.20 | 255.255.254.0 | 450 |
| Lab1 | 10.17.16.129 | 10.17.16.140 | 255.255.255.192 | 35 |
| Lab2 | 10.17.16.1 | 10.17.16.20 | 255.255.255.128 | 65 |

DNS and TFTP were left as:

```text
0.0.0.0
```

---

## DHCP Relay

Because DHCP broadcasts cannot pass through a router by themselves, DHCP relay was configured on the East Core switch.

The DHCP server address was added as an `ip helper-address` on each user VLAN interface.

```cisco
configure terminal

interface vlan 100
 ip helper-address 10.17.14.2
exit

interface vlan 110
 ip helper-address 10.17.14.2
exit

interface vlan 130
 ip helper-address 10.17.14.2
exit

interface vlan 140
 ip helper-address 10.17.14.2
exit

end
write memory
```

VLAN 1 did not require a helper address because the DHCP server was already located on that VLAN.

---

## Configuring Clients

Each workstation and laptop was changed from a static IP configuration to DHCP.

In Packet Tracer:

`Desktop > IP Configuration > DHCP`

Clients then received an address from the correct VLAN pool automatically.

---

## Verification

Useful commands for checking the configuration:

```cisco
show running-config | section interface Vlan
show ip interface brief
show ip route
```

On clients:

```text
ipconfig
ping <destination IP>
```

Clients should receive addresses from their correct DHCP pool and be able to communicate across VLANs through the Layer 3 core switch.

---

## Issues Encountered

One issue was accidentally setting the Student pool gateway to the wrong address.

Incorrect:

```text
10.17.1.1
```

Correct:

```text
10.17.12.1
```

I also briefly created a second Management DHCP pool that overlapped with `serverPool`. The extra pool was removed so VLAN 1 used only the required default `serverPool`.

The main troubleshooting steps were checking:

- Correct default gateway
- Correct subnet mask
- Correct DHCP pool
- Correct `ip helper-address`
- Correct VLAN assignment