
# NET-330 Lab 9-2 — Build a Network Challenge 2: BGP

## Objective

In this lab, I expanded the Foster 202 Company network from Challenge 1 by implementing Border Gateway Protocol (BGP). The goal was to connect Foster 202 to two ISPs, a Partner Company, and a Customer Company while maintaining OSPF for internal routing.

The main tasks were configuring router interfaces, establishing BGP neighbors, advertising networks, redistributing OSPF routes into BGP, and verifying communication between the different autonomous systems.

## Network Overview

The topology contains five autonomous systems:

| Network | AS Number |
|---|---|
| Foster 202 Company | 3033 |
| Vermont ISP | 1010 |
| Pacific ISP | 2054 |
| Partner Company | 34908 |
| Customer Company | 5132 |

Foster 202 uses OSPF internally, while BGP handles routing between the different autonomous systems.

## Step 1 — Configure BTV-Router

I started by configuring the external interface connecting Burlington to Vermont ISP.

```cisco
enable
configure terminal
interface fa0/1
ip address 192.168.2.2 255.255.255.252
no shutdown
exit
```

Next, I created a default route pointing toward Vermont ISP.

```cisco
ip route 0.0.0.0 0.0.0.0 192.168.2.1
```

I then configured OSPF to advertise this default route to the other Foster 202 routers.

```cisco
router ospf 1
default-information originate
exit
```

Finally, I configured BGP using AS 3033.

```cisco
router bgp 3033
neighbor 192.168.2.1 remote-as 1010
redistribute ospf 1
network 172.16.0.0 mask 255.255.255.252
network 172.16.10.0 mask 255.255.255.0
exit
end
write memory
```

The `neighbor` command establishes the BGP relationship with Vermont ISP. The `redistribute ospf 1` command allows internal OSPF-learned networks to be advertised through BGP, while the network statements advertise the directly connected internal networks.

## Step 2 — Configure Vermont ISP

Vermont ISP connects Foster 202 to Pacific ISP.

I configured both Ethernet interfaces:

```cisco
enable
configure terminal
interface fa0/0
ip address 192.168.1.1 255.255.255.252
no shutdown
exit

interface fa0/1
ip address 192.168.2.1 255.255.255.252
no shutdown
exit
```

I then configured BGP using AS 1010.

```cisco
router bgp 1010
neighbor 192.168.1.2 remote-as 2054
neighbor 192.168.2.2 remote-as 3033
network 192.168.1.0 mask 255.255.255.252
network 192.168.2.0 mask 255.255.255.252
exit
end
write memory
```

This establishes BGP connections with both Pacific ISP and Foster 202, allowing routes to be exchanged between the networks.

## Step 3 — Configure Pacific ISP

Pacific ISP connects Vermont ISP to the Partner and Customer networks.

I configured the connected interfaces:

```cisco
enable
configure terminal
interface fa0/0
ip address 192.168.1.2 255.255.255.252
no shutdown
exit

interface fa0/1
ip address 192.168.3.1 255.255.255.252
no shutdown
exit

interface serial0/1/0
ip address 192.168.4.1 255.255.255.252
no shutdown
exit
```

The serial connection also requires a clock rate on whichever interface is the DCE side.

Next, I configured BGP using AS 2054.

```cisco
router bgp 2054
neighbor 192.168.1.1 remote-as 1010
neighbor 192.168.3.2 remote-as 34908
neighbor 192.168.4.2 remote-as 5132
network 192.168.3.0 mask 255.255.255.252
network 192.168.4.0 mask 255.255.255.252
exit
end
write memory
```

Pacific ISP has three BGP neighbors. This allows it to exchange routing information between Vermont ISP, the Partner Company, and the Customer Company.

## Step 4 — Configure Partner Company

The Partner Company uses AS 34908 with the internal network `10.15.6.0/24`.

First, I configured the router interfaces.

```cisco
enable
configure terminal
interface fa0/0
ip address 192.168.3.2 255.255.255.252
no shutdown
exit

interface fa0/1
ip address 10.15.6.1 255.255.255.0
no shutdown
exit
```

I then configured BGP to establish a neighbor relationship with Pacific ISP.

```cisco
router bgp 34908
neighbor 192.168.3.1 remote-as 2054
network 10.15.6.0 mask 255.255.255.0
exit
end
write memory
```

This advertises the Partner Company's internal network to Pacific ISP.

The Partner PC was assigned:

- IP Address: 10.15.6.2
- Subnet Mask: 255.255.255.0
- Default Gateway: 10.15.6.1

## Step 5 — Configure Customer Company

The Customer Company uses AS 5132 and the internal network `10.200.24.0/24`.

I configured the router interfaces.

```cisco
enable
configure terminal
interface fa0/0
ip address 10.200.24.1 255.255.255.0
no shutdown
exit

interface serial0/1/0
ip address 192.168.4.2 255.255.255.252
no shutdown
exit
```

Next, I configured BGP.

```cisco
router bgp 5132
neighbor 192.168.4.1 remote-as 2054
network 10.200.24.0 mask 255.255.255.0
exit
end
write memory
```

This establishes a BGP connection with Pacific ISP and advertises the Customer Company's local network.

The Customer PC was assigned:

- IP Address: 10.200.24.2
- Subnet Mask: 255.255.255.0
- Default Gateway: 10.200.24.1

## Step 6 — Verify BGP Routing

After configuring BGP on all routers, I used several commands to check the routing configuration.

### Check BGP Neighbors

```cisco
show ip bgp summary
```

This displays the BGP neighbors and their connection status. An established session indicates that the neighboring routers are exchanging BGP routing information.

### Check Routing Tables

```cisco
show ip route
```

This displays the networks each router knows how to reach.

- `C` indicates directly connected routes.
- `O` indicates OSPF-learned routes.
- `B` indicates BGP-learned routes.
- `S*` identifies a static candidate default route.

I also used:

```cisco
show ip bgp
```

This displays BGP routes and their autonomous system paths.

### Screenshot 1 — Pacific ISP Routing Table

**Insert screenshot of `show ip route` on Pacific ISP here.**

### Screenshot 2 — Vermont ISP Routing Table

**Insert screenshot of `show ip route` on Vermont ISP here.**

### Screenshot 3 — BTV-Router Routing Table

**Insert screenshot of `show ip route` on BTV-Router here.**

## Step 7 — Test Network Connectivity

The final requirement was to test communication between the Customer PC and the Foster 202 Data Center Station.

From the Customer PC command prompt, I used:

```text
ping 172.16.6.2
```

For this ping to succeed, traffic must pass through the following devices:

1. Customer Router (AS 5132)
2. Pacific ISP (AS 2054)
3. Vermont ISP (AS 1010)
4. BTV-Router (AS 3033)
5. Burlington Multilayer Switch
6. Data Center Station (172.16.6.2)

This test verifies that BGP can route traffic across multiple autonomous systems and that Foster 202's internal OSPF network is reachable.

### Screenshot 4 — Customer PC to Data Center Ping

**Insert screenshot of successful ping from Customer PC to 172.16.6.2 here.**

## Key Takeaways

- **BGP vs. OSPF:** OSPF handles internal routing within Foster 202, while BGP handles routing between different autonomous systems.
- **BGP Neighbors:** Each router needs the correct neighbor IP address and remote AS number to establish a BGP relationship.
- **Network Advertisement:** BGP network statements advertise specific prefixes to neighboring autonomous systems.
- **Route Redistribution:** Redistributing OSPF into BGP allows external networks to learn routes to internal Foster 202 networks.
- **Default Routing:** The default route on BTV-Router directs external traffic toward Vermont ISP, while OSPF distributes that route internally.
- **Troubleshooting:** Commands such as `show ip route` and `show ip bgp summary` are useful for confirming that routes are being learned and BGP sessions are established.

## Conclusion

This lab demonstrated how BGP can connect multiple autonomous systems while OSPF continues to handle internal routing.

The main challenge was ensuring that each router had the correct interfaces, neighbor relationships, and advertised networks. I also learned how OSPF and BGP can work together through route redistribution.

The final connectivity test between the Customer PC and the Burlington Data Center provides a way to verify that traffic can travel across multiple autonomous systems and reach its destination.

Overall, this lab helped reinforce the differences between internal and external routing protocols and provided practical experience configuring BGP in Cisco Packet Tracer.
