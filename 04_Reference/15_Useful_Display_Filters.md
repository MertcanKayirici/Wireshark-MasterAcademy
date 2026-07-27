# Useful Display Filters

Reference Guide

---

# Overview

This reference contains a collection of commonly used Wireshark Display Filters organized by category.

Instead of memorizing hundreds of filters, use this document as a quick lookup during:

- Packet Analysis
- Network Troubleshooting
- Digital Forensics
- Penetration Testing
- Incident Response
- Malware Analysis

---

# IP Address Filters

Any packet involving an IP

```text
ip.addr == 192.168.1.10
```

Source IP

```text
ip.src == 192.168.1.10
```

Destination IP

```text
ip.dst == 192.168.1.10
```

Exclude one IP

```text
ip.addr != 192.168.1.10
```

---

# MAC Address Filters

Source

```text
eth.src == 00:11:22:33:44:55
```

Destination

```text
eth.dst == 00:11:22:33:44:55
```

Either

```text
eth.addr == 00:11:22:33:44:55
```

---

# TCP Filters

All TCP

```text
tcp
```

TCP Port

```text
tcp.port == 443
```

Source Port

```text
tcp.srcport == 443
```

Destination Port

```text
tcp.dstport == 80
```

---

# UDP Filters

All UDP

```text
udp
```

UDP Port

```text
udp.port == 53
```

---

# DNS

All DNS

```text
dns
```

Queries

```text
dns.flags.response == 0
```

Responses

```text
dns.flags.response == 1
```

NXDOMAIN

```text
dns.flags.rcode == 3
```

A Records

```text
dns.a
```

AAAA Records

```text
dns.aaaa
```

---

# HTTP

All HTTP

```text
http
```

GET

```text
http.request.method == "GET"
```

POST

```text
http.request.method == "POST"
```

404

```text
http.response.code == 404
```

500

```text
http.response.code == 500
```

---

# HTTPS / TLS

TLS

```text
tls
```

Client Hello

```text
tls.handshake.type == 1
```

Server Hello

```text
tls.handshake.type == 2
```

Certificates

```text
tls.handshake.certificate
```

Alerts

```text
tls.record.content_type == 21
```

---

# ICMP

All ICMP

```text
icmp
```

Echo Request

```text
icmp.type == 8
```

Echo Reply

```text
icmp.type == 0
```

Time Exceeded

```text
icmp.type == 11
```

---

# ARP

All ARP

```text
arp
```

Requests

```text
arp.opcode == 1
```

Replies

```text
arp.opcode == 2
```

---

# DHCP

```text
bootp
```

Client

```text
bootp.option.dhcp == 1
```

Offer

```text
bootp.option.dhcp == 2
```

Request

```text
bootp.option.dhcp == 3
```

ACK

```text
bootp.option.dhcp == 5
```

---

# FTP

```text
ftp
```

Control

```text
tcp.port == 21
```

Data

```text
tcp.port == 20
```

---

# SSH

```text
ssh
```

---

# SMTP

```text
smtp
```

---

# POP3

```text
pop
```

---

# IMAP

```text
imap
```

---

# SMB

```text
smb
```

SMB2

```text
smb2
```

---

# LDAP

```text
ldap
```

---

# Kerberos

```text
kerberos
```

---

# RDP

```text
rdp
```

---

# TCP Flags

SYN

```text
tcp.flags.syn == 1
```

ACK

```text
tcp.flags.ack == 1
```

FIN

```text
tcp.flags.fin == 1
```

RST

```text
tcp.flags.reset == 1
```

PSH

```text
tcp.flags.push == 1
```

URG

```text
tcp.flags.urg == 1
```

SYN/ACK

```text
tcp.flags.syn==1 and tcp.flags.ack==1
```

---

# TCP Analysis

Retransmission

```text
tcp.analysis.retransmission
```

Lost Segment

```text
tcp.analysis.lost_segment
```

Duplicate ACK

```text
tcp.analysis.duplicate_ack
```

Out of Order

```text
tcp.analysis.out_of_order
```

Fast Retransmission

```text
tcp.analysis.fast_retransmission
```

---

# Fragmentation

IPv4 Fragments

```text
ip.flags.mf == 1
```

Don't Fragment

```text
ip.flags.df == 1
```

Fragment Offset

```text
ip.frag_offset > 0
```

---

# Packet Size

Large Packets

```text
frame.len > 1500
```

Small Packets

```text
frame.len < 64
```

---

# Broadcast

```text
eth.dst == ff:ff:ff:ff:ff:ff
```

---

# Multicast

```text
eth.dst[0] & 1
```

---

# Common Ports

HTTP

```text
tcp.port == 80
```

HTTPS

```text
tcp.port == 443
```

DNS

```text
port == 53
```

SSH

```text
tcp.port == 22
```

FTP

```text
tcp.port == 21
```

SMTP

```text
tcp.port == 25
```

POP3

```text
tcp.port == 110
```

IMAP

```text
tcp.port == 143
```

LDAP

```text
tcp.port == 389
```

SMB

```text
tcp.port == 445
```

RDP

```text
tcp.port == 3389
```

---

# Security Hunting

Possible Port Scan

```text
tcp.flags.syn==1 and tcp.flags.ack==0
```

Reset Packets

```text
tcp.flags.reset==1
```

Many DNS Queries

```text
dns.flags.response == 0
```

TLS Alerts

```text
tls.record.content_type == 21
```

Failed HTTP Requests

```text
http.response.code >= 400
```

Server Errors

```text
http.response.code >= 500
```

---

# Combine Filters

HTTPS from one host

```text
ip.addr == 192.168.1.100 and tcp.port == 443
```

DNS from one client

```text
dns and ip.src == 192.168.1.50
```

SSH to one server

```text
ssh and ip.dst == 10.10.10.5
```

HTTP 404 responses

```text
http.response.code == 404
```

TCP Retransmissions from one server

```text
tcp.analysis.retransmission and ip.addr == 192.168.1.100
```

---

# Tips

✔ Start with protocol filters.

✔ Narrow results using IP addresses.

✔ Filter by ports when necessary.

✔ Use TCP Analysis filters to identify network problems.

✔ Combine multiple filters using `and`, `or`, and `not`.

---

# Summary

This reference provides a practical collection of the most frequently used Wireshark Display Filters for protocol analysis, troubleshooting, and cybersecurity investigations. Keeping these filters readily available can significantly improve the speed and efficiency of packet analysis.

---

# End of Reference Section

Congratulations! You have completed the **Reference** section of Wireshark Master Academy.

You now have quick access to:

- Display Filters
- Capture Filters
- TCP Flags
- Common Ports
- OSI Model
- TCP/IP Model
- Ethernet Header
- IPv4 Header
- TCP Header
- UDP Header
- ICMP Header
- DNS Header
- TLS Handshake
- HTTP Status Codes
- Practical Display Filters

These references are intended to serve as a daily companion while analyzing packets, troubleshooting networks, conducting security assessments, and studying networking concepts.