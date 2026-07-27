# OSI Model

Reference Guide

---

# Overview

The **Open Systems Interconnection (OSI) Model** is a conceptual framework developed by ISO to standardize network communication.

Rather than describing how a specific protocol works, the OSI Model divides network communication into seven independent layers. Each layer has its own responsibilities and communicates with the layers directly above and below it.

Although the modern Internet primarily uses the TCP/IP model, the OSI model remains one of the most important concepts in networking, cybersecurity, and packet analysis.

---

# Learning Objectives

After reading this reference, you will be able to:

- Identify all seven OSI layers
- Understand the responsibility of each layer
- Recognize common protocols at every layer
- Map Wireshark packets to OSI layers
- Troubleshoot networks using the layered model

---

# OSI Layers

```
+---------------------------+
| Layer 7 | Application     |
+---------------------------+
| Layer 6 | Presentation    |
+---------------------------+
| Layer 5 | Session         |
+---------------------------+
| Layer 4 | Transport       |
+---------------------------+
| Layer 3 | Network         |
+---------------------------+
| Layer 2 | Data Link       |
+---------------------------+
| Layer 1 | Physical        |
+---------------------------+
```

---

# Layer Responsibilities

| Layer | Name | Main Responsibility |
|-------|------|---------------------|
| 7 | Application | User-facing network services |
| 6 | Presentation | Data formatting and encryption |
| 5 | Session | Session establishment and management |
| 4 | Transport | Reliable end-to-end communication |
| 3 | Network | Logical addressing and routing |
| 2 | Data Link | Local network communication |
| 1 | Physical | Transmission of bits |

---

# Layer 7 — Application

Provides network services directly to applications.

Examples:

- HTTP
- HTTPS
- FTP
- DNS
- SMTP
- POP3
- IMAP
- LDAP
- SMB
- SSH
- RDP

Responsibilities:

- Web browsing
- Email
- File sharing
- Remote administration
- Authentication

---

# Layer 6 — Presentation

Responsible for data representation.

Functions include:

- Encryption
- Compression
- Character encoding
- Serialization

Examples:

- TLS
- SSL
- JPEG
- PNG
- UTF-8

---

# Layer 5 — Session

Manages communication sessions between devices.

Responsibilities:

- Session establishment
- Session maintenance
- Session recovery
- Session termination

Examples:

- NetBIOS Session Service
- RPC
- SMB Session

---

# Layer 4 — Transport

Provides end-to-end communication.

Protocols:

- TCP
- UDP

Responsibilities:

- Segmentation
- Flow control
- Error detection
- Reliability
- Port addressing

Example:

```
TCP Port 443

↓

HTTPS
```

---

# Layer 3 — Network

Responsible for routing packets across networks.

Protocols:

- IPv4
- IPv6
- ICMP
- IPsec

Responsibilities:

- Routing
- Logical addressing
- Fragmentation
- Packet forwarding

Example Address:

```
192.168.1.20
```

---

# Layer 2 — Data Link

Responsible for communication within the local network.

Protocols:

- Ethernet
- Wi-Fi (802.11)
- PPP

Responsibilities:

- MAC addressing
- Frame delivery
- Error detection (CRC)

Example MAC:

```
00:11:22:33:44:55
```

---

# Layer 1 — Physical

Responsible for transmitting raw bits.

Examples:

- Copper Ethernet
- Fiber Optic
- Wireless Radio
- Coaxial Cable

Responsibilities:

- Electrical signaling
- Optical transmission
- Radio transmission

---

# Encapsulation

As data moves down the network stack, each layer adds its own header.

```
Application Data

↓

TCP Header

↓

IP Header

↓

Ethernet Header

↓

Bits
```

Each layer contributes information required for successful communication.

---

# Decapsulation

When data reaches the destination, the headers are removed in reverse order.

```
Bits

↓

Ethernet

↓

IP

↓

TCP

↓

Application
```

---

# OSI in Wireshark

Wireshark displays protocols according to the OSI stack.

Example:

```
Frame

↓

Ethernet II

↓

IPv4

↓

TCP

↓

TLS

↓

HTTP
```

Each protocol corresponds to one or more OSI layers.

---

# Common Protocol Mapping

| Layer | Common Protocols |
|-------|------------------|
| 7 | HTTP, DNS, FTP, SMTP, SSH, LDAP |
| 6 | TLS, SSL |
| 5 | NetBIOS, RPC |
| 4 | TCP, UDP |
| 3 | IPv4, IPv6, ICMP |
| 2 | Ethernet, Wi-Fi |
| 1 | Cable, Fiber, Radio |

---

# PDU Names

Each layer uses a different Protocol Data Unit (PDU).

| Layer | PDU |
|-------|-----|
| Application | Data |
| Presentation | Data |
| Session | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

---

# Troubleshooting by Layer

| Symptom | Possible Layer |
|----------|----------------|
| Cable disconnected | Physical |
| MAC conflict | Data Link |
| Cannot reach another network | Network |
| Port blocked | Transport |
| Website unavailable | Application |

Using the OSI model helps isolate problems systematically.

---

# OSI vs TCP/IP

| OSI | TCP/IP |
|------|---------|
| 7 Layers | 4 Layers |
| Reference Model | Practical Internet Model |
| Conceptual | Protocol-based |
| Educational | Production Networks |

---

# Tips

✔ Troubleshoot from the lowest layer upward.

✔ Do not assume every issue is application-related.

✔ Wireshark reveals protocols from multiple layers simultaneously.

✔ Understanding layer boundaries makes packet analysis much easier.

---

# Summary

The OSI Model provides a structured way to understand network communication by dividing it into seven layers. Each layer has a specific responsibility, from transmitting raw bits to delivering application services. Mastering the OSI model enables more effective troubleshooting, packet analysis, and cybersecurity investigations.

---

# Next Reference

Continue with **06_TCP_IP_Model.md** to learn how the Internet's practical networking model compares to the OSI model and how modern protocols are organized.