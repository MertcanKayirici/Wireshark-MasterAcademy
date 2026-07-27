# Wireshark Display Filters

Reference Guide

---

# Overview

Display Filters allow you to **show only the packets that match specific conditions** after packets have already been captured.

Unlike Capture Filters, Display Filters **do not affect packet capture**. They simply filter what is displayed inside Wireshark.

Display Filters are one of Wireshark's most powerful features and are essential for efficient packet analysis.

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand Display Filter syntax
- Filter packets by protocol
- Filter packets by IP address
- Filter packets by port
- Filter packets by TCP flags
- Combine multiple filters
- Use comparison operators
- Write complex filter expressions

---

# Display Filter vs Capture Filter

| Display Filter | Capture Filter |
|----------------|----------------|
| Applied after capture | Applied before capture |
| Does not discard packets | Discards unmatched packets |
| Very powerful | Limited syntax |
| Wireshark Syntax | BPF Syntax |

---

# Filter Syntax

General syntax:

```
field operator value
```

Example:

```
ip.addr == 192.168.1.10
```

---

# Comparison Operators

| Operator | Meaning |
|-----------|----------|
| == | Equal |
| != | Not Equal |
| > | Greater Than |
| < | Less Than |
| >= | Greater or Equal |
| <= | Less or Equal |

---

# Logical Operators

| Operator | Meaning |
|-----------|---------|
| and | Both conditions |
| or | Either condition |
| not | Negation |

Example:

```
http and tcp.port == 80
```

---

# Protocol Filters

Show all packets of a protocol.

| Filter | Description |
|---------|-------------|
| arp | ARP |
| dns | DNS |
| ftp | FTP |
| http | HTTP |
| http2 | HTTP/2 |
| http3 | HTTP/3 |
| icmp | ICMP |
| igmp | IGMP |
| kerberos | Kerberos |
| ldap | LDAP |
| pop | POP3 |
| smtp | SMTP |
| ssh | SSH |
| smb | SMB |
| tls | TLS |
| tcp | TCP |
| udp | UDP |
| quic | QUIC |

---

# IP Address Filters

Specific IP

```
ip.addr == 192.168.1.15
```

Source IP

```
ip.src == 192.168.1.15
```

Destination IP

```
ip.dst == 192.168.1.15
```

Exclude IP

```
ip.addr != 192.168.1.15
```

---

# IPv6 Filters

```
ipv6
```

Specific IPv6

```
ipv6.addr == 2001:db8::1
```

Source

```
ipv6.src == 2001:db8::1
```

Destination

```
ipv6.dst == 2001:db8::1
```

---

# TCP Filters

All TCP

```
tcp
```

Source Port

```
tcp.srcport == 443
```

Destination Port

```
tcp.dstport == 80
```

Specific Port

```
tcp.port == 22
```

---

# UDP Filters

```
udp
```

UDP Port

```
udp.port == 53
```

---

# Port Filters

HTTP

```
tcp.port == 80
```

HTTPS

```
tcp.port == 443
```

SSH

```
tcp.port == 22
```

FTP

```
tcp.port == 21
```

DNS

```
udp.port == 53
```

SMTP

```
tcp.port == 25
```

POP3

```
tcp.port == 110
```

IMAP

```
tcp.port == 143
```

RDP

```
tcp.port == 3389
```

SMB

```
tcp.port == 445
```

Kerberos

```
tcp.port == 88
```

LDAP

```
tcp.port == 389
```

---

# MAC Address Filters

```
eth.addr == aa:bb:cc:dd:ee:ff
```

Source MAC

```
eth.src == aa:bb:cc:dd:ee:ff
```

Destination MAC

```
eth.dst == aa:bb:cc:dd:ee:ff
```

---

# DNS Filters

All DNS

```
dns
```

Queries

```
dns.flags.response == 0
```

Responses

```
dns.flags.response == 1
```

A Records

```
dns.a
```

AAAA Records

```
dns.aaaa
```

MX Records

```
dns.mx
```

---

# HTTP Filters

GET

```
http.request.method == "GET"
```

POST

```
http.request.method == "POST"
```

Responses

```
http.response
```

404

```
http.response.code == 404
```

200 OK

```
http.response.code == 200
```

---

# TLS Filters

All TLS

```
tls
```

Client Hello

```
tls.handshake.type == 1
```

Server Hello

```
tls.handshake.type == 2
```

Certificate

```
tls.handshake.certificate
```

---

# TCP Flags

SYN

```
tcp.flags.syn == 1
```

ACK

```
tcp.flags.ack == 1
```

RST

```
tcp.flags.reset == 1
```

FIN

```
tcp.flags.fin == 1
```

PSH

```
tcp.flags.push == 1
```

URG

```
tcp.flags.urg == 1
```

SYN/ACK

```
tcp.flags.syn == 1 and tcp.flags.ack == 1
```

---

# Packet Length

Large Packets

```
frame.len > 1000
```

Small Packets

```
frame.len < 100
```

---

# Time Filters

Displayed After Specific Time

```
frame.time
```

Relative Time

```
frame.time_relative
```

---

# Error Filters

TCP Retransmissions

```
tcp.analysis.retransmission
```

Duplicate ACK

```
tcp.analysis.duplicate_ack
```

Out of Order

```
tcp.analysis.out_of_order
```

Lost Segment

```
tcp.analysis.lost_segment
```

Bad Checksum

```
tcp.checksum_bad
```

---

# Combine Multiple Filters

HTTP from specific host

```
http and ip.addr == 192.168.1.20
```

HTTPS Traffic

```
tls and tcp.port == 443
```

DNS from one client

```
dns and ip.src == 192.168.1.100
```

SSH to one server

```
ssh and ip.dst == 10.10.10.5
```

---

# Useful Functions

Contains

```
http.host contains "google"
```

Matches

```
http.request.uri matches "login"
```

Starts With

```
http.request.uri contains "/api"
```

---

# Coloring Rules

Display Filters can also be used to create custom coloring rules.

Example:

```
tcp.flags.reset == 1
```

Highlight all TCP Reset packets.

---

# Tips

✔ Use protocol filters first.

✔ Narrow results with IP addresses.

✔ Then filter by ports.

✔ Finally filter specific fields.

This approach makes packet analysis much faster.

---

# Common Mistakes

| Mistake | Correct |
|----------|----------|
| = | == |
| tcp.port=80 | tcp.port == 80 |
| ip=192.168.1.1 | ip.addr == 192.168.1.1 |
| && | and |
| \|\| | or |

---

# Summary

This reference introduced the syntax and structure of Wireshark Display Filters, including protocol filters, address filters, port filters, TCP flags, TLS, DNS, HTTP, packet analysis filters, and logical operators.

Mastering Display Filters is one of the most valuable Wireshark skills, enabling you to quickly isolate relevant traffic and analyze network behavior efficiently.

---

# Next Reference

Continue with **02_Capture_Filters.md** to learn how to capture only the traffic you need using Berkeley Packet Filter (BPF) syntax before packets are recorded.