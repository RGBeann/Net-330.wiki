# NET-330 Lab 5-1 – Hierarchical VLAN Network

## Overview

This lab involved designing and configuring a hierarchical hospital network in Cisco Packet Tracer using a Cisco 3650 multilayer switch for inter-VLAN routing, 2960 switches for the core and edge layers, DHCP for automatic addressing, and DNS for hostname resolution.

The network used the base network:

`10.20.0.0/16`

---

## Network Design

### VLAN and Subnet Table

| VLAN | Name | Network | Subnet Mask | Default Gateway | DHCP Range |
|---|---|---|---|---|---|
| 10 | Clinic | 10.20.0.0/23 | 255.255.254.0 | 10.20.0.1 | 10.20.0.10+ |
| 20 | Visitor | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 | 10.20.2.10+ |
| 30 | Office | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 | 10.20.4.10+ |
| 1 | Services | 10.20.6.0/24 | 255.255.255.0 | 10.20.6.1 | Static servers |
| 40 | Counseling | 10.20.7.0/24 | 255.255.255.0 | 10.20.7.1 | 10.20.7.10+ |

### Server Addresses

| Server | IP |
|---|---|
| DHCP | 10.20.6.2 |
| DNS | 10.20.6.3 |

---

## Topology

The network was divided into border, core, and edge layers.

- **Hospital Router:** Cisco 3650 multilayer switch
- **North-Core:** Cisco 2960
- **South-Core:** Cisco 2960
- **Data-Center:** Cisco 2960
- **North-Wing:** Cisco 2960
- **South-Wing:** Cisco 2960
- **Counseling-Edge:** Cisco 2960
- Separate DHCP and DNS servers

### Main Connections

```text
                    Hospital Router
                       3650 MLS
                  /        |        \
                 /         |         \
          North-Core   Data-Center   South-Core
              |          /    \       /      \
         North-Wing    DHCP    DNS South-Wing Counseling
```

---

## Hospital Router Configuration

Enabled Layer 3 routing:

```cisco
ip routing
```

Created VLANs:

```cisco
vlan 10
 name Clinic

vlan 20
 name Visitor

vlan 30
 name Office

vlan 40
 name Counseling
```

Configured SVIs:

```cisco
interface vlan 1
 ip address 10.20.6.1 255.255.255.0
 no shutdown

interface vlan 10
 ip address 10.20.0.1 255.255.254.0
 ip helper-address 10.20.6.2
 no shutdown

interface vlan 20
 ip address 10.20.2.1 255.255.254.0
 ip helper-address 10.20.6.2
 no shutdown

interface vlan 30
 ip address 10.20.4.1 255.255.254.0
 ip helper-address 10.20.6.2
 no shutdown

interface vlan 40
 ip address 10.20.7.1 255.255.255.0
 ip helper-address 10.20.6.2
 no shutdown
```

The North and South core connections were configured as trunks allowing:

```text
1,10,20,30,40
```

The Data-Center connection remained an access port in VLAN 1.

---

## Core Switch Configuration

North-Core and South-Core were configured with VLANs:

```text
VLAN 10 - Clinic
VLAN 20 - Visitor
VLAN 30 - Office
VLAN 40 - Counseling
```

Links between the Hospital Router, core switches, and edge switches were configured as 802.1Q trunks.

Example:

```cisco
interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 1,10,20,30,40
```

---

## North and South Wing Configuration

The access ports were divided as follows:

| Ports | VLAN |
|---|---|
| Fa0/1-6 | Clinic – VLAN 10 |
| Fa0/7-10 | Visitor – VLAN 20 |
| Fa0/11-16 | Office – VLAN 30 |

Example:

```cisco
interface range fa0/1-6
 switchport mode access
 switchport access vlan 10

interface range fa0/7-10
 switchport mode access
 switchport access vlan 20

interface range fa0/11-16
 switchport mode access
 switchport access vlan 30
```

The Gigabit uplink was configured as a trunk.

---

## Counseling Edge

Counseling clients were placed in VLAN 40.

```cisco
vlan 40
 name Counseling

interface range fa0/1-6
 switchport mode access
 switchport access vlan 40
```

The uplink to South-Core was configured as a trunk.

---

## DHCP Configuration

The DHCP server was assigned:

```text
IP: 10.20.6.2
Mask: 255.255.255.0
Gateway: 10.20.6.1
DNS: 10.20.6.3
```

DHCP pools were created for:

- Clinic
- Visitor
- Office
- Counseling

Example Clinic pool:

```text
Gateway: 10.20.0.1
DNS: 10.20.6.3
Start IP: 10.20.0.10
Mask: 255.255.254.0
Maximum Users: 300
```

The `ip helper-address 10.20.6.2` command on each VLAN interface allowed DHCP requests to cross VLAN boundaries.

---

## DNS Configuration

The DNS server was assigned:

```text
IP: 10.20.6.3
Mask: 255.255.255.0
Gateway: 10.20.6.1
DNS: 10.20.6.3
```

DNS service was enabled and A records were created for the DHCP and DNS servers.

Clients successfully resolved the configured server hostnames.

---

## Verification

Commands used to verify the network included:

```cisco
show ip interface brief
show interfaces trunk
show vlan brief
```

Testing confirmed:

- VLAN interfaces were up/up.
- Trunks were forwarding VLANs 1, 10, 20, 30, and 40.
- The Hospital Router could reach the DHCP server at `10.20.6.2`.
- Clients successfully received DHCP addresses.
- Devices on different VLANs could communicate through the 3650.
- North and South Wing devices could communicate.
- DNS hostname resolution worked successfully.

---

## Troubleshooting

### STP Trunk Convergence

Some trunk ports initially showed only some VLANs, or no VLANs, under:

```text
Vlans in spanning tree forwarding state and not pruned
```

The trunk configuration was correct. After allowing Spanning Tree Protocol time to converge, all configured VLANs entered the forwarding state.

### DHCP Client Not Receiving an Address

A test PC initially did not receive a DHCP address.

The switch, VLAN, DHCP server, and `ip helper-address` configuration were verified and the Hospital Router successfully pinged:

```text
10.20.6.2
```

The issue was that the PC was still configured for a **static IP address**.

Changing:

**Desktop → IP Configuration → DHCP**

allowed the PC to immediately receive the correct DHCP configuration.

---

## Result

The completed network successfully provided:

- VLAN segmentation
- Inter-VLAN routing
- Centralized DHCP
- DHCP relay between VLANs
- DNS resolution
- North/South Wing connectivity
- Counseling VLAN connectivity
- Hierarchical core and edge network design