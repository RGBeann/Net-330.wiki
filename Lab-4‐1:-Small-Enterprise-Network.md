# Lab 4-1: Small Enterprise Network

## Objective

Built a small enterprise network in Cisco Packet Tracer using three 3560 multilayer switches, six 2960 access switches, and six PCs. VLANs and inter-VLAN routing were configured for the West, Central, and East locations.

---

## VLAN Configuration

| Location | VLAN | Network | Gateway |
|---|---:|---|---|
| West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1 |
| West Admin | 110 | 192.168.11.0/24 | 192.168.11.1 |
| Central Clinic | 200 | 192.168.20.0/24 | 192.168.20.1 |
| Central Admin | 210 | 192.168.21.0/24 | 192.168.21.1 |
| East Clinic | 300 | 192.168.30.0/24 | 192.168.30.1 |
| East Admin | 310 | 192.168.31.0/24 | 192.168.31.1 |
| Backbone | 50 | 192.168.50.0/24 | N/A |

---

## Multilayer Switch Configuration

Each 3560 MLS was configured with:

```cisco
ip routing
```

The appropriate VLANs were created and SVIs were configured as the default gateways.

Example:

```cisco
vlan 100
 name West-Clinic

interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
```

Links from the MLS to the access switches were configured as 802.1Q trunks:

```cisco
interface gigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 100,110
```

---

## Access Switch Configuration

Each 2960 was configured with the appropriate VLANs.

PC-facing ports were configured as access ports:

```cisco
interface fastEthernet0/1
 switchport mode access
 switchport access vlan 100
```

MLS uplinks were configured as trunks:

```cisco
interface gigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 100,110
```

---

## PC Addressing

Example West PCs:

```text
West-Clinic-PC
IP:      192.168.10.10
Mask:    255.255.255.0
Gateway: 192.168.10.1

West-Admin-PC
IP:      192.168.11.10
Mask:    255.255.255.0
Gateway: 192.168.11.1
```

The Central and East PCs used the same addressing pattern with their respective networks.

---

## Backbone Configuration

The three MLS switches were connected using VLAN 50.

```text
West-MLS Fa0/24    <--> Central-MLS Fa0/23
Central-MLS Fa0/24 <--> East-MLS Fa0/24
```

Backbone SVI addresses:

```text
West-MLS:    192.168.50.1
Central-MLS: 192.168.50.2
East-MLS:    192.168.50.3
```

Example:

```cisco
vlan 50
 name Backbone

interface fastEthernet0/24
 switchport mode access
 switchport access vlan 50
 no shutdown

interface vlan 50
 ip address 192.168.50.1 255.255.255.0
 no shutdown
```

---

## Static Routing

Routes were added so the West and East networks could communicate across the backbone.

### West-MLS

```cisco
ip route 192.168.30.0 255.255.255.0 192.168.50.3
ip route 192.168.31.0 255.255.255.0 192.168.50.3
```

### East-MLS

```cisco
ip route 192.168.10.0 255.255.255.0 192.168.50.1
ip route 192.168.11.0 255.255.255.0 192.168.50.1
```

---

## Verification

Local inter-VLAN routing was tested successfully at all three locations.

Example:

```text
West Clinic -> West Gateway     SUCCESS
West Clinic -> West Admin GW    SUCCESS
West Clinic -> West Admin PC    SUCCESS

Central Clinic -> Central Admin SUCCESS
East Clinic -> East Admin       SUCCESS
```

Backbone connectivity was also verified between the multilayer switches.

The final test was:

```text
West-Clinic-PC
ping 192.168.31.10
```

This verifies connectivity from the **West Clinic VLAN to the East Admin VLAN**.

## Final Verification Screenshot

<img width="378" height="224" alt="image" src="https://github.com/user-attachments/assets/9e0e025b-2d4c-4f41-8e4e-525971bae15a" />

---

## Troubleshooting

- Corrected an incorrect default gateway entered on the West Admin PC.
- Verified VLAN membership using `show vlan brief`.
- Verified trunk links using `show interfaces trunk`.
- Verified MLS interfaces using `show ip interface brief`.
- Added the VLAN 50 backbone and static routes to provide connectivity between the West and East locations.