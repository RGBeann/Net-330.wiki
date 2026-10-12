# Lab 6-1: Configuring Static NAT

## Overview
In this lab, I configured Static NAT to allow external devices to access an internal web server using a public IP address.

The web server's private IP address was `10.0.0.2`, which was mapped to the public IP address `50.0.0.1`.

## 1. Router Configuration

I configured the router interfaces with the following addresses:

| Router | Interface | IP Address |
|--------|-----------|------------|
| R0 | FastEthernet0/0 | 30.0.0.1/8 |
| R0 | Serial0/0/0 | 20.0.0.1/8 |
| R1 | FastEthernet0/0 | 10.0.0.1/8 |
| R1 | Serial0/0/0 | 20.0.0.2/8 |

## 2. Configuring Static Routes

I configured static routes so the routers could forward traffic between the networks.

On R0:
```cisco
ip route 50.0.0.0 255.0.0.0 20.0.0.2
```

On R1:
```cisco
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```

## 3. Setting NAT Interfaces

On R1, I identified which interfaces were inside and outside the network.

Inside interface:
```cisco
interface fastethernet 0/0
ip nat inside
exit
```

Outside interface:
```cisco
interface serial 0/0/0
ip nat outside
exit
```

## 4. Configuring Static NAT

I created a permanent mapping between the web server's private IP and its public IP.

```cisco
ip nat inside source static 10.0.0.2 50.0.0.1
```

- `ip nat inside source static` creates the static translation.
- `10.0.0.2` is the internal private IP address.
- `50.0.0.1` is the public IP address used to access the server.

## 5. Troubleshooting

Initially, the serial connection between R0 and R1 was not working because a port was disabled.

After enabling the port, I attempted to ping R1 from R0, but the ping failed.

I checked the interfaces using:

```cisco
show ip interface brief
```

I discovered that the serial interface was up, but no IP address had been assigned.

I corrected the issue by assigning IP addresses to the serial interfaces.

R0:
```cisco
interface serial 0/0/0
ip address 20.0.0.1 255.0.0.0
no shutdown
```

R1:
```cisco
interface serial 0/0/0
ip address 20.0.0.2 255.0.0.0
no shutdown
```

After configuring the interfaces, I successfully pinged R1 from R0.

## 6. Testing Static NAT

After configuring the static routes and NAT mapping, I tested connectivity from PC0.

```cmd
ping 50.0.0.1
```

I also opened the web browser and navigated to:

http://50.0.0.1

<img width="461" height="217" alt="image" src="https://github.com/user-attachments/assets/3e4d53bc-2512-49cc-84dc-e654f6cb5044" />


The connection worked, confirming that the external PC could access the internal web server using its public NAT address.

## Conclusion

This lab demonstrated how Static NAT allows an internal device to be accessed using a public IP address. I also learned how to identify and troubleshoot interface configuration issues using Cisco IOS commands.