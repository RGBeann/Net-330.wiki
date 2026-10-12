# Lab 6-2: Configuring NAT PAT

## Overview
In this lab, I configured Port Address Translation (PAT) to allow multiple devices on a private network to share a single public IP address.

The internal network was `192.168.0.0/24`, and all six PCs used the public IP address `30.0.0.120` when communicating with the external server.

## 1. Router Configuration

I configured both routers with the following IP addresses:

| Router | Interface | IP Address |
|--------|-----------|------------|
| Router1 | FastEthernet0/0 | 192.168.0.1/24 |
| Router1 | Serial0/0/0 | 30.0.0.1/8 |
| Router2 | FastEthernet0/0 | 20.0.0.1/8 |
| Router2 | Serial0/0/0 | 30.0.0.2/8 |

## 2. Configuring the Default Route

On Router1, I configured a default route to send traffic toward Router2.

```cisco
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

This allows Router1 to forward traffic to networks that are not directly connected.

## 3. Configuring PAT

### Setting Inside and Outside Interfaces

On Router1, I configured FastEthernet0/0 as the inside interface:

```cisco
interface fastethernet 0/0
ip nat inside
exit
```

I configured Serial0/0/0 as the outside interface:

```cisco
interface serial 0/0/0
ip nat outside
exit
```

### Creating the NAT Pool

I created a NAT pool named `test` containing one public IP address.

```cisco
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

The starting and ending addresses are the same because all internal devices will share this single public IP.

### Creating an Access Control List

I created an access list to identify which private IP addresses are allowed to use PAT.

```cisco
access-list 1 permit 192.168.0.0 0.0.0.255
```

This permits devices on the `192.168.0.0/24` network to be translated.

### Enabling PAT

I applied the access list and NAT pool using the following command:

```cisco
ip nat inside source list 1 pool test overload
```

- `inside source` specifies that internal source addresses will be translated.
- `list 1` references the access list containing permitted devices.
- `pool test` specifies the public IP address pool.
- `overload` allows multiple devices to share one public IP using different port numbers or identifiers.

## 4. Testing PAT

After configuring PAT, I tested connectivity from the internal PCs to the external server.

From PC0:

```cmd
ping 20.0.0.2
```

I also opened the browser and navigated to:

http://20.0.0.2

The connection worked, confirming that devices on the internal network could access the external server.

## 5. Verifying NAT Translations

On Router1, I ran:

```cisco
show ip nat translations
```

This command displays the active NAT translations, including the inside local and inside global addresses.

The translation table shows how multiple private IP addresses can share `30.0.0.120` while using different port numbers or ICMP identifiers.

## Conclusion

This lab demonstrated how PAT allows multiple private devices to communicate with external networks using a single public IP address. Unlike Static NAT, which creates a permanent one-to-one mapping, PAT supports many devices sharing the same public address by tracking individual connections.