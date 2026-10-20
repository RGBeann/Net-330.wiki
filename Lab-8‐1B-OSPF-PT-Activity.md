
# Lab 8-1B: Configuring OSPF in Packet Tracer

## Objective
The goal of this lab was to configure OSPF routing across four routers in Packet Tracer. OSPF allows routers to dynamically exchange network information so devices on different networks can communicate without manually configuring static routes.

The final goal was to successfully ping between the East PC and West PC.

## Network Configuration

The network consisted of four routers (Border, Data Center, East, and West), two switches, and two PCs. All routers were configured to use OSPF Area 0.

### IP Addressing

| Router | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| Border | G0/0 | 10.17.1.1 | 255.255.255.248 |
| Data Center | G0/0 | 10.17.1.22 | 255.255.255.252 |
| Data Center | G0/1 | 10.17.1.33 | 255.255.255.252 |
| Data Center | G0/2 | 10.17.1.2 | 255.255.255.248 |
| East | G0/0 | 10.17.1.21 | 255.255.255.252 |
| East | G0/1 | 10.17.20.1 | 255.255.255.0 |
| West | G0/0 | 10.17.1.34 | 255.255.255.252 |
| West | G0/1 | 10.17.40.1 | 255.255.255.0 |

## Step 1: Configuring Router Interfaces

I started by assigning IP addresses and subnet masks to the router interfaces according to the addressing table.

For example, the Data Center Router was configured using:

```cisco
enable
configure terminal

interface gigabitEthernet0/0
ip address 10.17.1.22 255.255.255.252
no shutdown
exit

interface gigabitEthernet0/1
ip address 10.17.1.33 255.255.255.252
no shutdown
exit

interface gigabitEthernet0/2
ip address 10.17.1.2 255.255.255.248
no shutdown
exit

end
write memory
```

The `no shutdown` command enables each interface, while `write memory` saves the configuration.

I used `show ip interface brief` to confirm that the interfaces had the correct IP addresses and were showing `up/up`.

## Step 2: Configuring OSPF

Next, I enabled OSPF on each router using process ID 1. All directly connected networks were advertised in Area 0.

The `network` command tells OSPF which interfaces should participate in the routing process.

### Data Center Router

```cisco
enable
configure terminal
router ospf 1
network 10.17.1.0 0.0.0.7 area 0
network 10.17.1.20 0.0.0.3 area 0
network 10.17.1.32 0.0.0.3 area 0
end
write memory
```

### East Router

```cisco
enable
configure terminal
router ospf 1
network 10.17.1.20 0.0.0.3 area 0
network 10.17.20.0 0.0.0.255 area 0
end
write memory
```

### West Router

```cisco
enable
configure terminal
router ospf 1
network 10.17.1.32 0.0.0.3 area 0
network 10.17.40.0 0.0.0.255 area 0
end
write memory
```

### Border Router

```cisco
enable
configure terminal
router ospf 1
network 10.17.1.0 0.0.0.7 area 0
end
write memory
```

The wildcard masks are the inverse of the subnet masks. For example, a `/30` subnet uses `0.0.0.3`, while a `/24` uses `0.0.0.255`.

## Step 3: Troubleshooting

After configuring OSPF, I checked the Data Center Router using:

```cisco
show ip ospf neighbor
show ip route
```

Initially, only the Border Router appeared as an OSPF neighbor. The East and West routers were not exchanging routing information with the Data Center Router.

After checking the interfaces and configurations, I found that the East and West routers had their IP addresses switched.

The East Router was using the West network addresses, and the West Router was using the East network addresses.

I corrected both routers by assigning the appropriate IP addresses and subnet masks to their interfaces.

After correcting the addressing, I verified that OSPF neighbors were established and the routers began learning routes dynamically.

## Step 4: Verifying OSPF

I used the following commands to verify the configuration:

```cisco
show ip interface brief
show ip ospf neighbor
show ip route
```

- `show ip interface brief` displays interface addresses and their current status.
- `show ip ospf neighbor` shows routers that have established OSPF neighbor relationships.
- `show ip route` displays the routing table, including networks learned through OSPF.

In the routing table, `C` represents a directly connected network, `L` represents a local interface address, and `O` represents a route learned through OSPF.

The West Router successfully learned the East LAN (`10.17.20.0/24`) through OSPF, while the East Router learned the West LAN (`10.17.40.0/24`).

The Data Center Router also learned both LAN networks through OSPF.

### Routing Table Screenshots

**Data Center Router**

<img width="448" height="202" alt="image" src="https://github.com/user-attachments/assets/f8b67c17-04de-4085-912a-ea9e865a6c07" />


**East Router**

<img width="472" height="209" alt="image" src="https://github.com/user-attachments/assets/7a0be8ad-51d9-47d6-931d-9e4e345332e0" />

**West Router**

<img width="461" height="233" alt="image" src="https://github.com/user-attachments/assets/1a41de58-7b3b-43ce-b1e4-fc1e222562d1" />

## Step 5: Testing Connectivity

After confirming that OSPF was working, I tested connectivity between the East and West PCs.

From the East PC, I used the ping command to test communication with the West PC.

```cmd
ping 10.17.40.10
```

I also tested the connection from the West PC back to the East PC.

Both ping tests succeeded, confirming that the routers correctly forwarded traffic between the two LANs.

### Ping Screenshot

West to East 

<img width="470" height="274" alt="image" src="https://github.com/user-attachments/assets/da7a8341-278b-48d9-b93a-75db9f021821" />

East to west

<img width="464" height="242" alt="image" src="https://github.com/user-attachments/assets/42583aee-bb90-4851-947e-618886aab026" />


## Conclusion

In this lab, I configured OSPF Area 0 across four routers and verified that dynamic routing was working correctly. I also learned how to troubleshoot OSPF by checking interface configurations, neighbor relationships, and routing tables.

The main issue I encountered was having the East and West router IP addresses reversed. After I corrected them, OSPF established the necessary neighbor relationships and successfully advertised the networks.

By the end of the lab, both PCs could communicate across the network without requiring static routes.
