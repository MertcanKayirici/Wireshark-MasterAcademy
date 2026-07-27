# TCP/IP Model

Reference Guide

---

# Overview

The **TCP/IP Model** is the practical networking model used by the Internet and modern computer networks.

Unlike the seven-layer OSI model, the TCP/IP model simplifies networking into **four layers**, making it easier to implement while providing the same fundamental communication capabilities.

Every packet analyzed in Wireshark follows the TCP/IP model.

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand the four TCP/IP layers
- Compare the TCP/IP model with the OSI model
- Identify common protocols at each layer
- Map captured packets to TCP/IP layers
- Understand packet encapsulation and decapsulation

---

# TCP/IP Layers

```
+------------------------------+
| Application                  |
+------------------------------+
| Transport                    |
+------------------------------+
| Internet                     |
+------------------------------+
| Network Access               |
+------------------------------+
```

---

# Layer Responsibilities

| Layer | Responsibility |
|--------|----------------|
| Application | User services and application protocols |
| Transport | End-to-end communication |
| Internet | Logical addressing and routing |
| Network Access | Local network communication |

---

# Application Layer

Provides services directly to user applications.

Common protocols:

- HTTP
- HTTPS
- DNS
- FTP
- SSH
- SMTP
- POP3
- IMAP
- LDAP
- SMB
- RDP
- DHCP
- NTP

Responsibilities:

- Web communication
- Email
- File transfer
- Authentication
- Remote administration
- Name resolution

---

# Transport Layer

Responsible for communication between applications.

Protocols:

- TCP
- UDP

Responsibilities:

- Reliability
- Segmentation
- Error recovery
- Flow control
- Port addressing

Example:

```
Client

↓

TCP Port 443

↓

HTTPS Server
```

---

# Internet Layer

Provides logical addressing and routing.

Protocols:

- IPv4
- IPv6
- ICMP
- IGMP
- IPsec

Responsibilities:

- Routing
- Packet forwarding
- Addressing
- Fragmentation

Example Address

```
192.168.10.15
```

---

# Network Access Layer

Responsible for communication on the local network.

Protocols:

- Ethernet
- Wi-Fi (802.11)
- PPP
- ARP

Responsibilities:

- Frame delivery
- MAC addressing
- Physical transmission
- Error detection

Example MAC

```
00:1A:2B:3C:4D:5E
```

---

# Encapsulation

Data moves down the protocol stack before transmission.

```
Application Data

↓

TCP Header

↓

IP Header

↓

Ethernet Header

↓

Physical Transmission
```

Each layer adds its own header.

---

# Decapsulation

At the destination, each layer removes its own header.

```
Physical Transmission

↓

Ethernet

↓

IP

↓

TCP

↓

Application Data
```

---

# TCP/IP Protocol Stack Example

Opening a website:

```
HTTP

↓

TCP

↓

IPv4

↓

Ethernet

↓

Physical Network
```

Sending an email:

```
SMTP

↓

TCP

↓

IPv4

↓

Ethernet
```

DNS lookup:

```
DNS

↓

UDP

↓

IPv4

↓

Ethernet
```

---

# TCP/IP in Wireshark

A typical HTTPS packet appears as:

```
Frame

↓

Ethernet II

↓

Internet Protocol Version 4

↓

Transmission Control Protocol

↓

Transport Layer Security

↓

Hypertext Transfer Protocol
```

Each protocol belongs to one TCP/IP layer.

---

# Protocol Mapping

| Layer | Common Protocols |
|--------|------------------|
| Application | HTTP, HTTPS, DNS, FTP, SMTP, SSH, SMB, LDAP |
| Transport | TCP, UDP |
| Internet | IPv4, IPv6, ICMP |
| Network Access | Ethernet, ARP, Wi-Fi |

---

# TCP/IP vs OSI

| TCP/IP | OSI |
|---------|-----|
| 4 Layers | 7 Layers |
| Practical Model | Reference Model |
| Used on the Internet | Educational Framework |
| Protocol-Oriented | Concept-Oriented |

---

# Layer Mapping

| OSI Layer | TCP/IP Layer |
|------------|--------------|
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Network Access |
| Physical | Network Access |

---

# Packet Flow

```
Browser

↓

HTTP

↓

TCP

↓

IPv4

↓

Ethernet

↓

Switch

↓

Router

↓

Internet

↓

Destination Server
```

---

# PDU Names

| Layer | PDU |
|--------|-----|
| Application | Data |
| Transport | Segment / Datagram |
| Internet | Packet |
| Network Access | Frame |

---

# Troubleshooting by Layer

| Problem | Likely Layer |
|----------|--------------|
| Website unavailable | Application |
| Connection timeout | Transport |
| No route to host | Internet |
| Cable unplugged | Network Access |

---

# Why TCP/IP Matters

TCP/IP is the foundation of nearly every modern network.

It enables:

- Internet communication
- Cloud computing
- Enterprise networking
- Remote access
- Web applications
- Streaming services
- IoT devices

Understanding the TCP/IP model is essential for network engineers, system administrators, cybersecurity professionals, and digital forensics analysts.

---

# Tips

✔ Learn the four layers thoroughly.

✔ Focus on how protocols interact.

✔ Use Wireshark to visualize encapsulation.

✔ Compare the TCP/IP and OSI models to strengthen troubleshooting skills.

---

# Summary

The TCP/IP model provides the practical architecture behind modern networking. Its four-layer design simplifies communication while supporting the protocols that power the Internet. Understanding these layers makes it easier to analyze packets, troubleshoot connectivity issues, and understand how data moves across networks.

---

# Next Reference

Continue with **07_Ethernet_Header.md** to examine the structure of an Ethernet frame, including MAC addresses, EtherType, Frame Check Sequence (FCS), and how Layer 2 information appears in Wireshark.