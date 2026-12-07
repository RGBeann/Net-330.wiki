# NET-330 Final Project Part 1 – Hospital Network Design

## Objective

For the final project I designed a network for a medical center with a Main Campus and two remote community hospitals (North and South), then built it in Cisco Packet Tracer with a working configuration.

Part 1 only requires the **Main Campus** to be fully implemented. North and South are placed, cabled and have their VLANs and gateways defined, but their routing and connection to the ISP are left for Part 2.

Part 1 deliverables:

1. A Subnet/VLAN table for every internal network in Main (East, West, Central), South and North
2. A Packet Tracer design with all three sites, the Main Border router, distribution multilayer switches, core switch, edge switches and an ISP router
3. IP addressing on router interfaces and multilayer switch VLAN interfaces (SVIs)
4. VLANs, access ports and trunks on the switches
5. OSPF with authentication on the Main Campus routers, verified with pings and `show ip route`

Packet Tracer file: `NET330-Final-Project-Part1.pkt`

---

## Addressing Plan

### Public networks (ISP links)

| Site | Assigned Network | Used On |
|---|---|---|
| Main | 152.16.10.0/24 | ISP G0/0 `152.16.10.1` ↔ Main-Border G0/1 `152.16.10.2` |
| North | 89.25.202.0/24 | ISP G0/1 `89.25.202.1` (North side configured in Part 2) |
| South | 212.232.16.0/24 | ISP G0/2 `212.232.16.1` (South side configured in Part 2) |

### Subnet/VLAN Table

All internal VLANs come out of `172.16.0.0/16`. I used VLSM and allocated the largest subnets first so nothing overlaps and there is room left over for growth.

| Site | VLAN ID | VLAN Name | Network Address | Subnet Mask | Default Gateway | Hosts Needed / Usable |
|---|---|---|---|---|---|---|
| Main (all buildings) | 10 | CLINIC | 172.16.0.0/22 | 255.255.252.0 | 172.16.0.1 (Central-Dist) | 600 / 1022 |
| Main (all buildings) | 20 | GUEST | 172.16.4.0/22 | 255.255.252.0 | 172.16.4.1 (Central-Dist) | 600 / 1022 |
| Main (all buildings) | 30 | BUILDING_CONTROL | 172.16.8.0/23 | 255.255.254.0 | 172.16.8.1 (Central-Dist) | 400 / 510 |
| Main (routers) | 100 | BACKBONE | 172.16.10.0/24 | 255.255.255.0 | N/A – router transit (Border .1, Central .2, East .3, West .4) | 150 / 254 |
| Main – East | 40 | PSYCH | 172.16.11.0/24 | 255.255.255.0 | 172.16.11.1 (East-Dist) | 150 / 254 |
| Main – West | 50 | COUNSELING | 172.16.12.0/24 | 255.255.255.0 | 172.16.12.1 (West-Dist) | 150 / 254 |
| Main – Central DC | 60 | PRODUCTION | 172.16.13.0/24 | 255.255.255.0 | 172.16.13.1 (Central-Dist) | 150 / 254 |
| Main – Central DC | 70 | DEVELOPMENT | 172.16.14.0/24 | 255.255.255.0 | 172.16.14.1 (Central-Dist) | 150 / 254 |
| Main – Central DC | 80 | HEALTH_RECORDS | 172.16.15.0/24 | 255.255.255.0 | 172.16.15.1 (Central-Dist) | 150 / 254 |
| South | 10 | CLINIC | 172.16.16.0/24 | 255.255.255.0 | 172.16.16.1 (South-Border-Dist) | 150 / 254 |
| South | 20 | GUEST | 172.16.17.0/24 | 255.255.255.0 | 172.16.17.1 (South-Border-Dist) | 150 / 254 |
| South | 30 | BUILDING_CONTROL | 172.16.18.0/24 | 255.255.255.0 | 172.16.18.1 (South-Border-Dist) | 150 / 254 |
| North | 10 | CLINIC | 172.16.19.0/24 | 255.255.255.0 | 172.16.19.1 (North-Border-Dist) | 150 / 254 |
| North | 20 | GUEST | 172.16.20.0/24 | 255.255.255.0 | 172.16.20.1 (North-Border-Dist) | 150 / 254 |
| North | 30 | BUILDING_CONTROL | 172.16.21.0/24 | 255.255.255.0 | 172.16.21.1 (North-Border-Dist) | 150 / 254 |

Per the assignment, **Central-Dist is the gateway for every Main Campus VLAN except Psych (East-Dist) and Counseling (West-Dist)**. North and South reuse VLAN IDs 10/20/30 because they are separate Layer 2 sites; their subnets are still unique.

---

## Topology

| Role | Device | Model |
|---|---|---|
| Main Campus Border Router | Main-Border | Cisco 2911 |
| ISP Router | ISP | Cisco 2911 |
| Main Core Switch | Main-Core | Cisco 2960 |
| Main Distribution Routers | West-Dist, Central-Dist, East-Dist | Cisco 3560-24PS |
| Main Edge Switches | West-Edge, Central-Edge, DC-Edge, East-Edge | Cisco 2960 |
| North / South Border + Distribution | North-Border-Dist, South-Border-Dist | Cisco 3560-24PS |
| North / South Edge Switches | North-Edge, South-Edge | Cisco 2960 |

```text
                         North-Border-Dist (3560) --- North-Edge (2960)
                               | Fa0/2
                               | G0/1
                           ISP (2911) G0/2 ------ Fa0/2 South-Border-Dist (3560) --- South-Edge (2960)
                               | G0/0
                               | G0/1
                        Main-Border (2911)
                               | G0/0
                               | Fa0/1   (access port, VLAN 100 Backbone)
                         Main-Core (2960)
                  Fa0/2 /      | Fa0/3   \ Fa0/4      (802.1Q trunks)
                       /       |          \
              West-Dist    Central-Dist    East-Dist   (3560 multilayer switches)
                  |          /      \          |
             West-Edge  Central-Edge  DC-Edge  East-Edge   (2960 edge switches)
              /     \         |          |         |
        Clinic-West  |   Clinic-Central  |     Psych-East
             Counseling-West       Production-DC
```

### Physical connections

| From | Port | To | Port | Type |
|---|---|---|---|---|
| Main-Border | G0/0 | Main-Core | Fa0/1 | Access VLAN 100 |
| Main-Border | G0/1 | ISP | G0/0 | Routed (152.16.10.0/24) |
| Main-Core | Fa0/2 | West-Dist | Fa0/1 | Trunk |
| Main-Core | Fa0/3 | Central-Dist | Fa0/1 | Trunk |
| Main-Core | Fa0/4 | East-Dist | Fa0/1 | Trunk |
| West-Dist | Fa0/2 | West-Edge | Fa0/1 | Trunk |
| Central-Dist | Fa0/2 | Central-Edge | Fa0/1 | Trunk |
| Central-Dist | Fa0/3 | DC-Edge | Fa0/1 | Trunk |
| East-Dist | Fa0/2 | East-Edge | Fa0/1 | Trunk |
| ISP | G0/1 | North-Border-Dist | Fa0/2 | Part 2 |
| ISP | G0/2 | South-Border-Dist | Fa0/2 | Part 2 |
| North-Border-Dist / South-Border-Dist | Fa0/1 | North-Edge / South-Edge | Fa0/1 | Trunk |

### Workstations

| PC | Edge Switch / Port | VLAN | IP Address | Mask | Gateway |
|---|---|---|---|---|---|
| Clinic-West | West-Edge Fa0/2 | 10 CLINIC | 172.16.0.20 | 255.255.252.0 | 172.16.0.1 |
| Counseling-West | West-Edge Fa0/17 | 50 COUNSELING | 172.16.12.10 | 255.255.255.0 | 172.16.12.1 |
| Clinic-Central | Central-Edge Fa0/2 | 10 CLINIC | 172.16.0.10 | 255.255.252.0 | 172.16.0.1 |
| Production-DC | DC-Edge Fa0/2 | 60 PRODUCTION | 172.16.13.10 | 255.255.255.0 | 172.16.13.1 |
| Psych-East | East-Edge Fa0/17 | 40 PSYCH | 172.16.11.10 | 255.255.255.0 | 172.16.11.1 |

---

## Step 1 — Main Border and ISP Routers

The Main-Border router connects the campus to the ISP. G0/0 sits in the Backbone VLAN through the core switch, so it can form OSPF neighbors with the distribution routers. G0/1 uses the Main public network. A static default route points at the ISP, and `default-information originate` advertises that default route to the rest of the campus through OSPF.

```cisco
hostname Main-Border
interface g0/0
 description Backbone VLAN 100 via Main-Core Fa0/1
 ip address 172.16.10.1 255.255.255.0
 ip ospf message-digest-key 1 md5 NET330FP
 no shutdown
interface g0/1
 description Link to ISP
 ip address 152.16.10.2 255.255.255.0
 no shutdown
ip route 0.0.0.0 0.0.0.0 152.16.10.1
router ospf 1
 router-id 1.1.1.1
 network 172.16.10.0 0.0.0.255 area 0
 area 0 authentication message-digest
 default-information originate
```

I configured the ISP's interfaces toward all three sites now so they are ready for Part 2:

```cisco
hostname ISP
interface g0/0
 ip address 152.16.10.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 89.25.202.1 255.255.255.0
 no shutdown
interface g0/2
 ip address 212.232.16.1 255.255.255.0
 no shutdown
```

## Step 2 — Main Core Switch

The core switch defines the VLANs that cross between buildings (Clinic, Guest, Building Control) plus the Backbone. Fa0/1 is an access port in VLAN 100 for the Border router. Fa0/2–4 are trunks to the three distribution switches.

```cisco
hostname Main-Core
vlan 10
 name CLINIC
vlan 20
 name GUEST
vlan 30
 name BUILDING_CONTROL
vlan 100
 name BACKBONE
interface fa0/1
 switchport mode access
 switchport access vlan 100
interface range fa0/2 - 4
 switchport mode trunk
```

## Step 3 — Distribution Multilayer Switches

Each 3560 has `ip routing` enabled, defines the VLANs it carries, trunks its ports (`switchport trunk encapsulation dot1q` is needed on the 3560 before `switchport mode trunk`), and has an SVI in the Backbone VLAN for OSPF. Every SVI below also has `no shutdown`; I left that line out of the listings to keep them short.

### Central-Dist

Central-Dist is the gateway for Clinic, Guest, Building Control and the three Data Center VLANs. User VLANs are passive interfaces, so OSPF only sends hellos on the Backbone.

```cisco
hostname Central-Dist
ip routing
vlan 10
 name CLINIC
vlan 20
 name GUEST
vlan 30
 name BUILDING_CONTROL
vlan 60
 name PRODUCTION
vlan 70
 name DEVELOPMENT
vlan 80
 name HEALTH_RECORDS
vlan 100
 name BACKBONE
interface range fa0/1 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 10
 ip address 172.16.0.1 255.255.252.0
interface vlan 20
 ip address 172.16.4.1 255.255.252.0
interface vlan 30
 ip address 172.16.8.1 255.255.254.0
interface vlan 60
 ip address 172.16.13.1 255.255.255.0
interface vlan 70
 ip address 172.16.14.1 255.255.255.0
interface vlan 80
 ip address 172.16.15.1 255.255.255.0
interface vlan 100
 ip address 172.16.10.2 255.255.255.0
 ip ospf message-digest-key 1 md5 NET330FP
router ospf 1
 router-id 2.2.2.2
 network 172.16.0.0 0.0.3.255 area 0
 network 172.16.4.0 0.0.3.255 area 0
 network 172.16.8.0 0.0.1.255 area 0
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.13.0 0.0.0.255 area 0
 network 172.16.14.0 0.0.0.255 area 0
 network 172.16.15.0 0.0.0.255 area 0
 passive-interface vlan 10
 passive-interface vlan 20
 passive-interface vlan 30
 passive-interface vlan 60
 passive-interface vlan 70
 passive-interface vlan 80
 area 0 authentication message-digest
```

### East-Dist

East-Dist carries the shared VLANs at Layer 2 only, with no SVI, because Central-Dist is their gateway. It routes the Psych VLAN.

```cisco
hostname East-Dist
ip routing
vlan 10
 name CLINIC
vlan 20
 name GUEST
vlan 30
 name BUILDING_CONTROL
vlan 40
 name PSYCH
vlan 100
 name BACKBONE
interface range fa0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 40
 ip address 172.16.11.1 255.255.255.0
interface vlan 100
 ip address 172.16.10.3 255.255.255.0
 ip ospf message-digest-key 1 md5 NET330FP
router ospf 1
 router-id 3.3.3.3
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.11.0 0.0.0.255 area 0
 passive-interface vlan 40
 area 0 authentication message-digest
```

### West-Dist

West-Dist is set up the same way as East-Dist, but it routes the Counseling VLAN.

```cisco
hostname West-Dist
ip routing
vlan 10
 name CLINIC
vlan 20
 name GUEST
vlan 30
 name BUILDING_CONTROL
vlan 50
 name COUNSELING
vlan 100
 name BACKBONE
interface range fa0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 50
 ip address 172.16.12.1 255.255.255.0
interface vlan 100
 ip address 172.16.10.4 255.255.255.0
 ip ospf message-digest-key 1 md5 NET330FP
router ospf 1
 router-id 4.4.4.4
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.12.0 0.0.0.255 area 0
 passive-interface vlan 50
 area 0 authentication message-digest
```

## Step 4 — Edge Switches

Every edge switch defines its VLANs, makes Fa0/1 a trunk up to its distribution switch, and assigns blocks of access ports to each VLAN.

| Edge Switch | Fa0/2–6 | Fa0/7–11 | Fa0/12–16 | Fa0/17–21 |
|---|---|---|---|---|
| West-Edge | 10 CLINIC | 20 GUEST | 30 BUILDING_CONTROL | 50 COUNSELING |
| Central-Edge | 10 CLINIC | 20 GUEST | 30 BUILDING_CONTROL | — |
| DC-Edge | 60 PRODUCTION | 70 DEVELOPMENT | 80 HEALTH_RECORDS | — |
| East-Edge | 10 CLINIC | 20 GUEST | 30 BUILDING_CONTROL | 40 PSYCH |
| North-Edge / South-Edge | 10 CLINIC | 20 GUEST | 30 BUILDING_CONTROL | — |

Example (West-Edge):

```cisco
hostname West-Edge
vlan 10
 name CLINIC
vlan 20
 name GUEST
vlan 30
 name BUILDING_CONTROL
vlan 50
 name COUNSELING
interface fa0/1
 switchport mode trunk
interface range fa0/2 - 6
 switchport mode access
 switchport access vlan 10
interface range fa0/7 - 11
 switchport mode access
 switchport access vlan 20
interface range fa0/12 - 16
 switchport mode access
 switchport access vlan 30
interface range fa0/17 - 21
 switchport mode access
 switchport access vlan 50
```

## Step 5 — North and South (staged for Part 2)

North-Border-Dist and South-Border-Dist have `ip routing`, VLANs 10/20/30, a dot1q trunk to their edge switch and SVIs matching the subnet table. Their links to the ISP are cabled but not addressed yet; that, along with their routing, is Part 2.

```cisco
hostname North-Border-Dist
ip routing
interface fa0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 10
 ip address 172.16.19.1 255.255.255.0
interface vlan 20
 ip address 172.16.20.1 255.255.255.0
interface vlan 30
 ip address 172.16.21.1 255.255.255.0
```

South-Border-Dist is the same with `172.16.16.1`, `172.16.17.1` and `172.16.18.1`.

## Step 6 — OSPF Authentication

All four Main Campus routers (Main-Border, Central-Dist, East-Dist, West-Dist) run OSPF process 1 in area 0 with MD5 authentication:

- `area 0 authentication message-digest` turns on MD5 authentication for the area
- `ip ospf message-digest-key 1 md5 NET330FP` sets the key on each Backbone interface (key ID 1, matching on every router)

Because every router meets on the shared Backbone VLAN, there's only one OSPF segment to secure. The user VLAN SVIs are passive, so they advertise their networks but never form neighbors.

---

## Verification

### OSPF neighbors and authentication

On Central-Dist, `show ip ospf neighbor` shows all three other routers. East (3.3.3.3) and West (4.4.4.4) are FULL as BDR and DR. The Border router (1.1.1.1) shows 2WAY/DROTHER, which is normal: two DROTHERs on a broadcast segment only go FULL with the DR and BDR. `show ip ospf` confirms **"Area has message digest authentication"**.

![Central-Dist OSPF neighbors and authentication](https://github.com/user-attachments/assets/63230ddc-f724-447c-b6eb-e9e0df9abf9a)

### Routing tables (`show ip route`)

**Central-Dist** has its directly connected VLANs, OSPF routes (`O`) to Psych (via East .3) and Counseling (via West .4), and the default route `O*E2 0.0.0.0/0` from the Border router.

![Central-Dist show ip route](https://github.com/user-attachments/assets/21db4d8a-937b-4cd6-9870-6bdb1b1c7194)

**East-Dist** learns every Central VLAN through 172.16.10.2, Counseling through 172.16.10.4, and the default route through 172.16.10.1.

![East-Dist show ip route](https://github.com/user-attachments/assets/e51e3bf6-ae08-4728-a4ac-dbc9ae292357)

**West-Dist** learns every Central VLAN through 172.16.10.2, Psych through 172.16.10.3, and the default route through 172.16.10.1.

![West-Dist show ip route](https://github.com/user-attachments/assets/7597d43d-9533-46dc-8f3f-d3a93e6185d9)

### Pinging between VLANs

From **Psych-East (172.16.11.10, VLAN 40)** I pinged a workstation in every other VLAN that has one:

| Destination | VLAN | Result |
|---|---|---|
| Counseling-West 172.16.12.10 | 50 COUNSELING (West) | 4/4 replies |
| Clinic-Central 172.16.0.10 | 10 CLINIC (Central) | 4/4 replies |
| Clinic-West 172.16.0.20 | 10 CLINIC (West) | 4/4 replies |
| Production-DC 172.16.13.10 | 60 PRODUCTION (Central DC) | 4/4 replies |

TTL=126 means each packet crossed two routers (East-Dist → Central-Dist or West-Dist), which shows traffic is being routed between buildings by OSPF over the Backbone. On the very first run, each ping lost its first packet while ARP resolved, which is normal.

![Psych-East ping tests](https://github.com/user-attachments/assets/3989329a-350b-4bfe-a99d-c8905c7ca945)

---

## What Is Working

- All Main Campus VLANs, trunks and access ports are configured on the core, distribution and edge switches
- Central-Dist is the gateway for Clinic, Guest, Building Control and the Data Center VLANs; East-Dist and West-Dist are the gateways for Psych and Counseling
- OSPF area 0 with MD5 authentication is up between Main-Border, Central-Dist, East-Dist and West-Dist (`show ip ospf` shows message digest authentication)
- Every distribution router has OSPF routes to the other buildings' VLANs and a default route (`O*E2`) toward the Border router
- Pings between VLANs succeed (Psych ↔ Counseling, Clinic in Central and West, and Production)
- Inside hosts can reach the Border router's public interface (152.16.10.2)

## What Is Not Working Yet (Part 2)

- **Internet/ISP reachability:** pings from inside hosts to the ISP (152.16.10.1) time out. The ISP has no route back to 172.16.0.0/16 private addresses, and NAT isn't configured on Main-Border yet.
- **North and South:** VLANs, SVIs and edge ports are configured, but their ISP uplinks have no IPs and they aren't in OSPF. The assignment says these are handled in Part 2.
- No workstations are placed at North and South yet.

---

## Conclusion

This part of the project brought together VLSM subnetting, VLAN design, inter-VLAN routing on multilayer switches and authenticated OSPF in one network. The main design decision was making the Backbone VLAN on the core switch the single OSPF segment for the whole campus. Shared VLANs like Clinic and Guest are trunked through to Central-Dist as their gateway, while Psych and Counseling are routed locally in their own buildings. That matches the requirements and keeps the routing simple.

One thing I noticed is that on a shared segment, OSPF only forms FULL adjacencies with the DR and BDR. That's why the Border router shows 2WAY with Central-Dist even though everything is working.
