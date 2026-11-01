
# NET-330 — Build a Network Challenge (Lab 1)

## Objective

The goal of this lab was to configure the Foster 202 Company network in Cisco Packet Tracer. The company has two offices, one in Burlington and one in Montreal, connected through a T1 serial link.

The lab required configuring router interfaces, creating VLANs on a multilayer switch, and implementing OSPF dynamic routing so devices at both locations could communicate.

For this first challenge, I only configured the Foster 202 Company network. The ISP and external customer networks will be configured in the next lab.

## Network Topology

The network consists of:

- **BTV-Router:** Burlington router connecting the multilayer switch to Montreal.
- **BTV-DIST:** Layer 3 switch handling the Burlington VLANs and inter-VLAN routing.
- **MTL-Router:** Montreal router connecting the local network to Burlington.
- **MTL-Switch:** Layer 2 switch connecting the Montreal laptop.
- **Three laptops:** Burlington User, Burlington Data Center, and Montreal User.

### IP Addressing

| Network | Subnet | Gateway |
|---|---|---|
| BTV-MTL Serial | 172.16.0.0/30 | N/A |
| BTV Core (VLAN 10) | 172.16.10.0/24 | 172.16.10.1 |
| BTV Users (VLAN 5) | 172.16.5.0/24 | 172.16.5.1 |
| BTV Data Center (VLAN 6) | 172.16.6.0/24 | 172.16.6.1 |
| Montreal LAN | 172.16.20.0/24 | 172.16.20.1 |

---

## Step 1 — Configure Router Interfaces

I started by configuring the Montreal router because it has a simpler network with only one LAN and a serial connection to Burlington.

### Montreal Router

```cisco
enable
configure terminal
hostname MTL-Router

interface fa0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
exit

interface serial0/1/0
ip address 172.16.0.2 255.255.255.252
clock rate 64000
no shutdown
exit

end
write memory
```

The serial interface connects to Burlington, while FastEthernet0/0 serves as the gateway for the Montreal LAN.

The clock rate was configured on the DCE side of the serial connection.

### Burlington Router

Next, I configured the Burlington router with an IP address for the core VLAN and another for the serial link.

```cisco
enable
configure terminal
hostname BTV-Router

interface fa0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
exit

interface serial0/1/0
ip address 172.16.0.1 255.255.255.252
no shutdown
exit

end
write memory
```

I used `no shutdown` on each interface to enable it.

The two routers should now be able to communicate over the 172.16.0.0/30 network.

---

## Step 2 — Configure Burlington VLANs

The Burlington office uses a Cisco 3550 multilayer switch to separate users, data center devices, and core infrastructure.

I created three VLANs:

- **VLAN 5:** Users
- **VLAN 6:** Data Center
- **VLAN 10:** Core

### VLAN and Routing Configuration

```cisco
enable
configure terminal
hostname BTV-DIST

ip routing

vlan 5
name USERS
exit

vlan 6
name DATACENTER
exit

vlan 10
name CORE
exit

interface vlan 5
ip address 172.16.5.1 255.255.255.0
no shutdown
exit

interface vlan 6
ip address 172.16.6.1 255.255.255.0
no shutdown
exit

interface vlan 10
ip address 172.16.10.2 255.255.255.0
no shutdown
exit
```

Unlike a standard Layer 2 switch, the multilayer switch can route between VLANs using Switch Virtual Interfaces (SVIs).

The `ip routing` command enables this capability.

### Assign Switch Ports

```cisco
interface fa0/1
switchport mode access
switchport access vlan 10
no shutdown
exit

interface fa0/2
switchport mode access
switchport access vlan 5
no shutdown
exit

interface fa0/6
switchport mode access
switchport access vlan 6
no shutdown
exit

end
write memory
```

Each connected device was assigned to its appropriate VLAN.

I used the following commands to verify the configuration:

```cisco
show vlan brief
show ip interface brief
```

---

## Step 3 — Configure Laptop IP Addresses

Each laptop was assigned a static IP address, subnet mask, and default gateway through the Desktop > IP Configuration menu.

| Device | IP Address | Default Gateway |
|---|---|---|
| BTV User Laptop | 172.16.5.2 | 172.16.5.1 |
| BTV Data Center | 172.16.6.2 | 172.16.6.1 |
| Montreal Laptop | 172.16.20.2 | 172.16.20.1 |

All three laptops use a subnet mask of `255.255.255.0`.

The default gateways allow the laptops to communicate with devices outside their local subnet.

---

## Step 4 — Configure OSPF Routing

Once the interfaces and VLANs were configured, I implemented OSPF to allow the Burlington and Montreal networks to communicate.

OSPF is a dynamic routing protocol that automatically exchanges network information between routers.

All routing devices were configured to use OSPF process 1 and Area 0.

### BTV-Router

```cisco
enable
configure terminal
router ospf 1
network 172.16.0.0 0.0.0.3 area 0
network 172.16.10.0 0.0.0.255 area 0
end
write memory
```

### MTL-Router

```cisco
enable
configure terminal
router ospf 1
network 172.16.0.0 0.0.0.3 area 0
network 172.16.20.0 0.0.0.255 area 0
end
write memory
```

### BTV-DIST Multilayer Switch

```cisco
enable
configure terminal
ip routing
router ospf 1
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.10.0 0.0.0.255 area 0
end
write memory
```

The OSPF network statements advertise the directly connected networks using wildcard masks.

No static routes were needed because OSPF handles routing between the three Layer 3 devices.

---

## Step 5 — Verify Routing and Connectivity

After configuring OSPF, I checked the routing tables using:

```cisco
show ip route
```

OSPF-learned routes are identified by an `O` in the routing table.

I also used:

```cisco
show ip ospf neighbor
```

This command checks whether OSPF neighbors have successfully formed adjacencies.

### Screenshot 1 — Burlington Router Routing Table

Run `show ip route` on BTV-Router.

**Insert BTV-Router routing table screenshot here.**

### Screenshot 2 — Montreal Router Routing Table

Run `show ip route` on MTL-Router.

**Insert MTL-Router routing table screenshot here.**

### Ping Tests

The final test was checking communication between laptops across the different networks.

From the Burlington User Laptop:

```text
ping 172.16.6.2
ping 172.16.20.2
```

These commands test connectivity to the Burlington Data Center and Montreal laptop.

The most important test is the ping to `172.16.20.2`, since it requires traffic to travel from VLAN 5 through the Burlington router, across the serial connection, and into the Montreal LAN.

### Screenshot 3 — Burlington to Montreal Ping

Run the following from the Burlington User Laptop:

```text
ping 172.16.20.2
```

**Insert successful ping screenshot here.**

---

## Conclusion

This lab demonstrated how to configure a small enterprise network across two locations using VLANs, inter-VLAN routing, and OSPF.

The main concepts practiced were assigning interface IP addresses, configuring Switch Virtual Interfaces on a multilayer switch, and enabling dynamic routing between separate networks.

One important takeaway was understanding the difference between a standard Layer 2 switch and a multilayer switch. The Burlington switch needed `ip routing` enabled and IP addresses assigned to VLAN interfaces rather than physical switch ports.

Another important concept was how OSPF allows routers to learn remote networks without manually creating static routes.

The final routing table and ping tests were used to verify communication between Burlington and Montreal.

This configuration establishes the foundation for the next challenge, which will add ISP connections, external networks, and BGP routing.
