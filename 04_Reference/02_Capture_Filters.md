# Wireshark Capture Filters

Reference Guide

---

# Overview

Capture Filters determine **which packets are captured** before they are written to memory or a capture file.

Unlike Display Filters, Capture Filters prevent unwanted traffic from being captured in the first place.

Wireshark uses **Berkeley Packet Filter (BPF)** syntax for Capture Filters.

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand Capture Filter syntax
- Filter by host
- Filter by network
- Filter by port
- Filter by protocol
- Combine multiple filters
- Capture only relevant traffic

---

# Display Filter vs Capture Filter

| Display Filter | Capture Filter |
|----------------|----------------|
| Applied after capture | Applied before capture |
| Wireshark syntax | BPF syntax |
| Can inspect protocol fields | Limited to packet headers |
| Shows/Hides packets | Accepts/Rejects packets |

---

# Capture Filter Syntax

General syntax:

```
keyword value
```

Example:

```
host 192.168.1.100
```

---

# Common Keywords

| Keyword | Description |
|----------|-------------|
| host | Source or destination host |
| src | Source address |
| dst | Destination address |
| net | Network |
| port | Source or destination port |
| portrange | Port range |
| tcp | TCP packets |
| udp | UDP packets |
| icmp | ICMP packets |
| arp | ARP packets |
| ether | Ethernet MAC address |

---

# Capture by Host

Capture traffic to or from one host:

```
host 192.168.1.100
```

Only source:

```
src host 192.168.1.100
```

Only destination:

```
dst host 192.168.1.100
```

---

# Capture by Network

Entire subnet:

```
net 192.168.1.0/24
```

Example:

```
net 10.0.0.0/8
```

---

# Capture by Port

Specific port:

```
port 80
```

Source port:

```
src port 443
```

Destination port:

```
dst port 22
```

---

# Port Range

Capture ports between 20 and 25:

```
portrange 20-25
```

Example:

```
portrange 8000-9000
```

---

# Capture by Protocol

TCP

```
tcp
```

UDP

```
udp
```

ICMP

```
icmp
```

ARP

```
arp
```

IPv6

```
ip6
```

---

# Capture HTTP

```
tcp port 80
```

---

# Capture HTTPS

```
tcp port 443
```

---

# Capture SSH

```
tcp port 22
```

---

# Capture DNS

```
port 53
```

UDP only:

```
udp port 53
```

TCP only:

```
tcp port 53
```

---

# Capture DHCP

```
port 67 or port 68
```

---

# Capture FTP

Control Channel:

```
tcp port 21
```

Data Channel:

```
tcp port 20
```

---

# Capture SMTP

```
tcp port 25
```

---

# Capture POP3

```
tcp port 110
```

---

# Capture IMAP

```
tcp port 143
```

---

# Capture SMB

```
tcp port 445
```

---

# Capture LDAP

```
tcp port 389
```

---

# Capture Kerberos

```
tcp port 88
```

---

# Capture RDP

```
tcp port 3389
```

---

# Capture QUIC

```
udp port 443
```

---

# Capture by MAC Address

Specific MAC:

```
ether host aa:bb:cc:dd:ee:ff
```

Source MAC:

```
ether src aa:bb:cc:dd:ee:ff
```

Destination MAC:

```
ether dst aa:bb:cc:dd:ee:ff
```

---

# Logical Operators

AND

```
tcp and port 80
```

OR

```
port 80 or port 443
```

NOT

```
not port 22
```

---

# Combined Filters

HTTP from one host

```
host 192.168.1.50 and port 80
```

HTTPS from subnet

```
net 192.168.1.0/24 and port 443
```

SSH except one server

```
port 22 and not host 192.168.1.100
```

TCP except HTTPS

```
tcp and not port 443
```

---

# Broadcast Traffic

```
broadcast
```

---

# Multicast Traffic

```
multicast
```

---

# Unicast Traffic

```
not broadcast and not multicast
```

---

# Packet Direction

Incoming packets

```
inbound
```

Outgoing packets

```
outbound
```

> **Note:** Support for `inbound` and `outbound` depends on the operating system and capture interface.

---

# Packet Size

Greater than 500 bytes

```
greater 500
```

Less than 200 bytes

```
less 200
```

---

# Excluding Traffic

Ignore DNS

```
not port 53
```

Ignore HTTP

```
not port 80
```

Ignore local host

```
not host 127.0.0.1
```

---

# Common Capture Filters

| Filter | Description |
|----------|-------------|
| tcp | All TCP traffic |
| udp | All UDP traffic |
| arp | ARP traffic |
| icmp | ICMP traffic |
| port 80 | HTTP |
| port 443 | HTTPS |
| port 53 | DNS |
| port 22 | SSH |
| host 192.168.1.1 | One host |
| net 192.168.1.0/24 | Entire subnet |

---

# Capture Filter Limitations

Capture Filters cannot inspect application-layer fields.

For example, these are **not valid** Capture Filters:

```
http

dns

http.request.method

tls.handshake.type

tcp.flags.syn
```

Those expressions belong to **Display Filters**.

---

# Tips

✔ Keep Capture Filters simple.

✔ Capture more traffic rather than too little.

✔ Use Display Filters for detailed analysis.

✔ Test your filter before starting long captures.

---

# Common Mistakes

| Incorrect | Correct |
|------------|----------|
| tcp.port == 80 | port 80 |
| ip.addr == 1.1.1.1 | host 1.1.1.1 |
| dns | port 53 |
| http | tcp port 80 |
| and | and (supported) |
| == | *(not used in Capture Filters)* |

---

# Summary

Capture Filters reduce the amount of traffic collected by applying Berkeley Packet Filter (BPF) rules before packet capture begins. They are ideal for focusing on specific hosts, networks, ports, or protocols while minimizing storage usage and analysis time.

---

# Next Reference

Continue with **03_TCP_Flags.md** to learn the purpose of every TCP flag, how they appear during TCP communication, and how to identify them quickly in Wireshark.