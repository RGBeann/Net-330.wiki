# NET-330 Final Project Part 2 – DHCP, ISP Routing, Static NAT and PAT

## Objective

Part 2 builds on the hospital network from [Part 1](https://github.com/RGBeann/Net-330/wiki/Final-Project-Part-1-%E2%80%93-Hospital-Network-Design). The goals were:

1. Configure DHCP for Main, North and South so workstations get addresses from the correct pool
2. Configure routing through the ISP so all three border routers can reach each other's public networks
3. Add a web server to the Main Campus Production VLAN and publish it to the Internet with **static NAT**
4. Configure **PAT** on all three border routers so private workstations can reach external addresses
5. Prove it works by browsing from a North/South workstation to the web server's public IP

Packet Tracer file: `NET330-Final-Project-Part2.pkt` (copy of the Part 1 file with the Part 2 changes)

---

## New Devices and Addresses

| Device | Location | Edge Port / VLAN | IP Address | Gateway |
|---|---|---|---|---|
| DHCP-Server | Main – Central Data Center | DC-Edge Fa0/3 – VLAN 60 PRODUCTION | 172.16.13.5/24 | 172.16.13.1 |
| Web-Server | Main – Central Data Center | DC-Edge Fa0/4 – VLAN 60 PRODUCTION | 172.16.13.20/24 (public **152.16.10.10**) | 172.16.13.1 |
| North-DHCP | North | North-Edge Fa0/3 – VLAN 10 CLINIC | 172.16.19.5/24 | 172.16.19.1 |
| South-DHCP | South | South-Edge Fa0/3 – VLAN 10 CLINIC | 172.16.16.5/24 | 172.16.16.1 |
| North-Clinic PC | North | North-Edge Fa0/2 – VLAN 10 | DHCP | DHCP |
| North-Guest PC | North | North-Edge Fa0/7 – VLAN 20 | DHCP | DHCP |
| South-Clinic PC | South | South-Edge Fa0/2 – VLAN 10 | DHCP | DHCP |
| South-Guest PC | South | South-Edge Fa0/7 – VLAN 20 | DHCP | DHCP |

All five Main Campus workstations from Part 1 were switched from static addresses to DHCP.

### Public addressing

| Link | ISP side | Border side |
|---|---|---|
| Main | ISP G0/0 – 152.16.10.1/24 | Main-Border G0/1 – 152.16.10.2/24 |
| North | ISP G0/1 – 89.25.202.1/24 | North-Border-Dist **VLAN 1** – 89.25.202.2/24 |
| South | ISP G0/2 – 212.232.16.1/24 | South-Border-Dist **VLAN 1** – 212.232.16.2/24 |
| Static NAT | — | 152.16.10.10 → Web-Server 172.16.13.20 |

---

## Step 1 — DHCP

### Main Campus (DHCP-Server 172.16.13.5)

I put the server in the Central Data Center Production VLAN and turned on the DHCP service. As the assignment asked, I changed the **default pool (`serverPool`) to hand out Backbone VLAN addresses**, then added a pool for every other Central VLAN. I also added pools for Psych and Counseling, because their routers (East-Dist and West-Dist) relay to the same server.

| Pool | Default Gateway | Start Address | Subnet Mask | Max Users |
|---|---|---|---|---|
| serverPool (Backbone) | 172.16.10.1 | 172.16.10.11 | 255.255.255.0 | 200 |
| Main-Clinic | 172.16.0.1 | 172.16.0.11 | 255.255.252.0 | 1000 |
| Main-Guest | 172.16.4.1 | 172.16.4.11 | 255.255.252.0 | 1000 |
| Main-BuildingCtl | 172.16.8.1 | 172.16.8.11 | 255.255.254.0 | 490 |
| Main-Production | 172.16.13.1 | 172.16.13.50 | 255.255.255.0 | 200 |
| Main-Development | 172.16.14.1 | 172.16.14.11 | 255.255.255.0 | 200 |
| Main-HealthRec | 172.16.15.1 | 172.16.15.11 | 255.255.255.0 | 200 |
| Main-Psych | 172.16.11.1 | 172.16.11.11 | 255.255.255.0 | 200 |
| Main-Counseling | 172.16.12.1 | 172.16.12.11 | 255.255.255.0 | 200 |

Pools start at `.11` to leave room for gateways and servers. The Production pool starts at `.50` so it never hands out the DHCP server (.5) or web server (.20) addresses.

![Main DHCP server pools](https://github.com/user-attachments/assets/4978b089-8225-4bcc-9217-3fd705a5084e)

**Helper addresses.** Every SVI that acts as a gateway relays DHCP broadcasts to the server:

```cisco
! Central-Dist
interface vlan 10
 ip helper-address 172.16.13.5
interface vlan 20
 ip helper-address 172.16.13.5
interface vlan 30
 ip helper-address 172.16.13.5
interface vlan 70
 ip helper-address 172.16.13.5
interface vlan 80
 ip helper-address 172.16.13.5
interface vlan 100
 ip helper-address 172.16.13.5

! East-Dist
interface vlan 40
 ip helper-address 172.16.13.5

! West-Dist
interface vlan 50
 ip helper-address 172.16.13.5
```

VLAN 60 doesn't need a helper because the server sits in that VLAN and receives the broadcasts directly. The server still answered Production clients from the `Main-Production` pool, because it matched the request to its own subnet.

### North (North-DHCP 172.16.19.5)

| Pool | Default Gateway | Start Address | Subnet Mask | Max Users |
|---|---|---|---|---|
| serverPool (North-Clinic) | 172.16.19.1 | 172.16.19.11 | 255.255.255.0 | 200 |
| North-Guest | 172.16.20.1 | 172.16.20.11 | 255.255.255.0 | 200 |
| North-BldgCtl | 172.16.21.1 | 172.16.21.11 | 255.255.255.0 | 200 |

![North DHCP server pools](https://github.com/user-attachments/assets/88296680-8659-4d2e-8821-ba58d714b8d8)

### South (South-DHCP 172.16.16.5)

| Pool | Default Gateway | Start Address | Subnet Mask | Max Users |
|---|---|---|---|---|
| serverPool (South-Clinic) | 172.16.16.1 | 172.16.16.11 | 255.255.255.0 | 200 |
| South-Guest | 172.16.17.1 | 172.16.17.11 | 255.255.255.0 | 200 |
| South-BldgCtl | 172.16.18.1 | 172.16.18.11 | 255.255.255.0 | 200 |

![South DHCP server pools](https://github.com/user-attachments/assets/0da572c9-6190-4a32-9b06-c635c87c7524)

On North-Border-Dist and South-Border-Dist, VLANs 20 and 30 have `ip helper-address` pointing at their local DHCP server (172.16.19.5 / 172.16.16.5). VLAN 10 is the server's own VLAN, so it doesn't need one.

---

## Step 2 — Routing Through the ISP

The ISP router already had all three public networks directly connected from Part 1, so it needed no extra routes.

**Main-Border** already had `ip route 0.0.0.0 0.0.0.0 152.16.10.1` from Part 1.

**North and South** use 3560 multilayer switches, so I followed the assignment's hint. The uplink port to the ISP stays a Layer 2 access port in VLAN 1, the public IP goes on the **VLAN 1 SVI**, and a default route points at the ISP. I also limited the trunk to the edge switch to VLANs 10/20/30 so the public VLAN 1 doesn't leak into the building.

```cisco
! North-Border-Dist
interface fa0/2
 description Uplink to ISP G0/1 (VLAN 1 public)
 switchport mode access
 switchport access vlan 1
interface fa0/1
 switchport trunk allowed vlan 10,20,30
interface vlan 1
 ip address 89.25.202.2 255.255.255.0
 no shutdown
ip route 0.0.0.0 0.0.0.0 89.25.202.1
```

South-Border-Dist is the same with `212.232.16.2` and a default route to `212.232.16.1`.

---

## Step 3 — Static NAT for the Web Server

I added **Web-Server (172.16.13.20)** to the Production VLAN and edited its `index.html` so the page shows it's the hospital's Main Campus server. On Main-Border, a static NAT entry maps the public address **152.16.10.10** to the server:

```cisco
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside
ip nat inside source static 172.16.13.20 152.16.10.10
```

Since 152.16.10.10 is in the same /24 as the ISP link, the ISP just ARPs for it and Main-Border answers for the static NAT address. No extra routes were needed on the ISP.

---

## Step 4 — PAT for All Workstations

Using the assignment's hint, a single ACL covers every internal network: `172.16.0.0/16`.

**Main-Border**, overloading the outside interface:

```cisco
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface g0/1 overload
```

**North-Border-Dist / South-Border-Dist.** The Clinic, Guest and Building Control SVIs are `ip nat inside` and VLAN 1 is `ip nat outside`.

When I tried `ip nat inside source list 1 interface vlan 1 overload`, Packet Tracer's 3560 rejected it. The `interface` keyword on this model only accepts FastEthernet, GigabitEthernet or Serial. To get the same result, I made a one-address NAT pool containing the VLAN 1 public IP and overloaded that:

```cisco
! North-Border-Dist
interface vlan 1
 ip nat outside
interface vlan 10
 ip nat inside
interface vlan 20
 ip helper-address 172.16.19.5
 ip nat inside
interface vlan 30
 ip helper-address 172.16.19.5
 ip nat inside
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat pool NORTH-PAT 89.25.202.2 89.25.202.2 netmask 255.255.255.0
ip nat inside source list 1 pool NORTH-PAT overload
```

South-Border-Dist uses the pool `SOUTH-PAT 212.232.16.2 212.232.16.2`, with helper address `172.16.16.5`.

---

## Verification

### DHCP

| Workstation | VLAN | Pool Used | Address Received | Gateway |
|---|---|---|---|---|
| Clinic-West | 10 CLINIC (Main) | Main-Clinic (relayed by Central-Dist) | 172.16.0.11 /22 | 172.16.0.1 |
| Clinic-Central | 10 CLINIC (Main) | Main-Clinic | 172.16.0.12 /22 | 172.16.0.1 |
| Psych-East | 40 PSYCH | Main-Psych (relayed by East-Dist) | 172.16.11.11 /24 | 172.16.11.1 |
| Counseling-West | 50 COUNSELING | Main-Counseling (relayed by West-Dist) | 172.16.12.11 /24 | 172.16.12.1 |
| Production-DC | 60 PRODUCTION | Main-Production (local) | 172.16.13.50 /24 | 172.16.13.1 |
| North-Clinic | 10 CLINIC (North) | serverPool (local) | 172.16.19.11 /24 | 172.16.19.1 |
| North-Guest | 20 GUEST (North) | North-Guest (relayed) | 172.16.20.11 /24 | 172.16.20.1 |
| South-Clinic | 10 CLINIC (South) | serverPool (local) | 172.16.16.11 /24 | 172.16.16.1 |
| South-Guest | 20 GUEST (South) | South-Guest (relayed) | 172.16.17.11 /24 | 172.16.17.1 |

Every workstation got an address from the correct pool. For a few relayed clients, the very first request returned "DHCP failed – APIPA" while the relay router was still resolving ARP. Clicking DHCP again worked right away.

### Border routers pinging each other's public IPs

From Main-Border, pings to North (89.25.202.2) and South (212.232.16.2) were 100% successful. `show ip nat translations` shows the static NAT entry and the web session that came in from North.

![Main-Border pings and NAT table](https://github.com/user-attachments/assets/3a11b022-9995-48e0-85a5-41c0235fb3e3)

### PAT

Before PAT, Main workstations couldn't ping the ISP at all, because the ISP had no route back to 172.16.0.0/16. After PAT, **Psych-East** (DHCP address 172.16.11.11) can ping the ISP (152.16.10.1) and South's public IP (212.232.16.2).

![Psych-East DHCP address and PAT pings](https://github.com/user-attachments/assets/f10cdab9-e77e-478c-84b7-6d9cfbb1d2d5)

On North-Border-Dist, the translation table shows North-Clinic's private address `172.16.19.11` translated to `89.25.202.2:1025` on its way to the web server at `152.16.10.10:80`.

![North-Border-Dist PAT translation](https://github.com/user-attachments/assets/c03747f9-5bca-4e13-8cab-34d2ea1a8b1a)

### Web page through static NAT and PAT

From **North-Clinic**, I browsed to `http://152.16.10.10` and the Main Campus web page loaded. I repeated the test from **South-Guest** and it loaded there too. That proves the whole path works: North/South PAT → ISP → Main-Border static NAT → OSPF to the Production VLAN, and back.

![North-Clinic browsing to the web server's public IP](https://github.com/user-attachments/assets/5135714c-2459-4b5c-bca8-7fa5f347b2ab)

---

## What Is Working

- DHCP servers at Main, North and South, with helper addresses on every gateway SVI; all nine workstations get addresses from the correct pool
- North and South connect to the ISP through VLAN 1 SVIs; all three border routers have default routes to the ISP and can ping each other's public IPs
- Static NAT publishes Web-Server 172.16.13.20 as 152.16.10.10
- PAT on all three border routers, covering 172.16.0.0/16; private hosts can reach the ISP and the other sites' public addresses
- North and South workstations can open the Main Campus web page using its public IP

## Notes / Not Working

- Packet Tracer's 3560 won't accept `ip nat inside source list 1 interface Vlan1 overload`, so North and South use a single-address NAT pool (the VLAN 1 IP) with `overload` instead. This is functionally the same as overloading the interface.
- The assignment asks for the default pool to use Backbone VLAN addresses, so `serverPool` on the Main server hands out 172.16.10.0/24. There are no DHCP clients on the Backbone (it only has router SVIs with static IPs), so that pool is never used.
- The first DHCP request through a relay sometimes times out in Packet Tracer; a second request always succeeds.

---

## Conclusion

Part 2 turned the campus design into a working multi-site network. DHCP relay let one server per site cover many VLANs. A default route on each border router was enough to reach the ISP. NAT handled both directions: static NAT made one internal server reachable from outside, and PAT let every private host share its site's single public address.

The most useful thing I learned was how NAT works on a multilayer switch. Since a 3560 can't use its physical switchports for NAT, the public address and `ip nat outside` have to live on an SVI (VLAN 1). I also had to work around Packet Tracer's limited NAT syntax by overloading a one-address pool instead of the interface.
