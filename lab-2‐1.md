````markdown
# Lab 2-1: VLSM, VLANs, Trunking, and Inter-VLAN Routing

## Overview

In this lab, I designed and configured a switched network in Cisco Packet Tracer using the assigned network:

`10.17.0.0/16`

The main goals were to:

- Create a VLSM addressing plan
- Configure VLANs on edge and core switches
- Assign access ports to the correct VLANs
- Configure 802.1Q trunk links
- Configure Layer 3 SVIs
- Enable inter-VLAN routing
- Verify connectivity with ping and Cisco show commands

---

## Addressing Table

| VLAN | Name | Hosts | Network | Mask | Gateway |
|---|---|---:|---|---|---|
| 1 | Management | 250 | 10.17.14.0/24 | 255.255.255.0 | 10.17.14.1 |
| 100 | FacStaff | 200 | 10.17.15.0/24 | 255.255.255.0 | 10.17.15.1 |
| 110 | Student | 450 | 10.17.12.0/23 | 255.255.254.0 | 10.17.12.1 |
| 130 | StuLab1 | 35 | 10.17.16.128/26 | 255.255.255.192 | 10.17.16.129 |
| 140 | StuLab2 | 65 | 10.17.16.0/25 | 255.255.255.128 | 10.17.16.1 |
| 200 | StuWireless | 1024 | 10.17.0.0/21 | 255.255.248.0 | 10.17.0.1 |
| 210 | FSWireless | 650 | 10.17.8.0/22 | 255.255.252.0 | 10.17.8.1 |

The largest networks were assigned first so that the available address space was used efficiently.

---

## VLAN Configuration

The main VLANs configured in Packet Tracer were:

``` cisco
vlan 100
 name FacStaff

vlan 110
 name Student

vlan 130
 name StuLab1

vlan 140
 name StuLab2
```

The edge-switch access ports were assigned as follows:

| Ports | VLAN |
|---|---|
| Fa0/4-12 | VLAN 100 - FacStaff |
| Fa0/13-20 | VLAN 110 - Student |
| East-Edge-02 Fa0/21-24 | VLAN 130 - StuLab1 |
| West-Edge-02 Fa0/21-24 | VLAN 140 - StuLab2 |

Example:

```cisco
interface range fa0/4-12
 switchport mode access
 switchport access vlan 100

interface range fa0/13-20
 switchport mode access
 switchport access vlan 110
```

---

## Trunking and Cabling

Each edge switch used `Fa0/1` as its trunk connection to the core switch.

```cisco
interface fa0/1
 switchport mode trunk
```

The core-to-edge connections were:

```text
East-Core Fa0/1  <-> East-Edge-01 Fa0/1
East-Core Fa0/2  <-> East-Edge-02 Fa0/1

West-Core Fa0/1  <-> West-Edge-01 Fa0/1
West-Core Fa0/2  <-> West-Edge-02 Fa0/1

East-Core Fa0/3  <-> West-Core Fa0/3
```

Switch-to-switch connections used **Copper Cross-Over** cables.

End devices used **Copper Straight-Through** cables.

---

## Layer 3 Routing

The East Core switch was used to route between the VLANs.

Example SVI configuration:

```cisco
interface vlan 100
 ip address 10.17.15.1 255.255.255.0
 no shutdown

interface vlan 110
 ip address 10.17.12.1 255.255.254.0
 no shutdown

interface vlan 130
 ip address 10.17.16.129 255.255.255.192
 no shutdown

interface vlan 140
 ip address 10.17.16.1 255.255.255.128
 no shutdown
```

Layer 3 routing was enabled with:

```cisco
ip routing
```

---

## Routing Table

The core switch showed the VLAN networks as directly connected.

```text
C 10.17.12.0/23 is directly connected, Vlan110
C 10.17.14.0/24 is directly connected, Vlan1
C 10.17.15.0/24 is directly connected, Vlan100
C 10.17.16.0/25 is directly connected, Vlan140
C 10.17.16.128/26 is directly connected, Vlan130
```

The routing table was checked with:

```cisco
show ip route
```

---

## Verification Commands

The most useful commands for checking the configuration were:

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show running-config | include ip routing
```

Configurations were saved with:

```cisco
write memory
```

Connectivity was tested from the end devices using:

```text
ping <destination IP>
```