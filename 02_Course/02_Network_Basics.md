# Wireshark Master Academy

# Course 02

# Network Basics

---

## Course Information

**Course Number:** 02

**Difficulty:** Beginner

**Estimated Reading Time:** 45–60 Minutes

**Prerequisites:** Course 01 – Introduction to Wireshark

---

# Table of Contents

1. What is a Computer Network?
2. Types of Networks
3. Network Devices
4. The OSI Model
5. The TCP/IP Model
6. Packets, Frames, and Segments
7. IP Addressing
8. Ports and Protocols
9. Client-Server Communication
10. Network Communication Workflow
11. Summary

---

# 1. What is a Computer Network?

A computer network is a collection of interconnected devices that communicate with one another to exchange data and share resources.

These devices may include computers, servers, smartphones, printers, routers, switches, virtual machines, IoT devices, and cloud services.

Networks allow users to:

- Share files
- Access the Internet
- Communicate with other devices
- Access shared applications
- Manage centralized resources
- Exchange information securely

Every packet analyzed in Wireshark exists because devices are communicating across a network.

---

## Simple Definition

Imagine a postal system.

People send letters through roads and post offices until they reach the recipient.

A computer network works similarly:

```text
Computer A
      │
      ▼
 Network
      │
      ▼
Computer B
```

Instead of letters, networks transmit packets.

---

# 2. Types of Networks

Networks can be classified according to their size and purpose.

| Type | Description |
|------|-------------|
| PAN | Personal Area Network |
| LAN | Local Area Network |
| WLAN | Wireless Local Area Network |
| MAN | Metropolitan Area Network |
| WAN | Wide Area Network |
| VPN | Virtual Private Network |

---

## Local Area Network (LAN)

A LAN connects devices within a limited geographical area such as:

- Homes
- Offices
- Schools
- Data centers

LANs typically provide high-speed communication with low latency.

---

## Wide Area Network (WAN)

A WAN connects multiple LANs across large geographical distances.

Examples include:

- The Internet
- Corporate branch networks
- Cloud infrastructure

---

# 3. Network Devices

Several devices work together to deliver network communication.

| Device | Function |
|---------|----------|
| Router | Connects different networks |
| Switch | Connects devices within the same LAN |
| Hub | Broadcasts traffic to every connected device |
| Firewall | Filters network traffic |
| Access Point | Provides wireless connectivity |
| Modem | Connects local networks to an ISP |
| Server | Provides services to clients |
| Client | Requests services from servers |

---

## Typical Network Layout

```text
                Internet
                    │
               ISP Modem
                    │
                 Firewall
                    │
                 Router
                    │
             ┌──────┴──────┐
             ▼             ▼
         Switch        Access Point
             │             │
     ┌───────┼───────┐     │
     ▼       ▼       ▼     ▼
    PC    Printer  Server Laptop
```

---

# 4. The OSI Model

The Open Systems Interconnection (OSI) Model divides network communication into seven logical layers.

| Layer | Name | Example Protocols |
|------|------------------|----------------|
| 7 | Application | HTTP, DNS, FTP |
| 6 | Presentation | TLS, SSL |
| 5 | Session | NetBIOS |
| 4 | Transport | TCP, UDP |
| 3 | Network | IPv4, IPv6, ICMP |
| 2 | Data Link | Ethernet, ARP |
| 1 | Physical | Cable, Fiber, Wireless |

The OSI Model helps engineers understand where problems occur during communication.

---

# 5. The TCP/IP Model

Modern networks primarily follow the TCP/IP model.

| Layer | Example Protocols |
|------|--------------------|
| Application | HTTP, DNS, SSH |
| Transport | TCP, UDP |
| Internet | IPv4, IPv6 |
| Network Access | Ethernet, Wi-Fi |

Wireshark displays protocols according to these communication layers.

---

# 6. Packets, Frames, and Segments

Different layers use different names for transmitted data.

| Layer | Data Unit |
|------|-----------|
| Application | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

---

## Encapsulation

Before data leaves a computer, every layer adds its own header.

```text
Application Data
        │
        ▼
TCP Header
        │
        ▼
IP Header
        │
        ▼
Ethernet Header
        │
        ▼
Frame Sent Across Network
```

Wireshark displays each of these layers separately.

---

# 7. IP Addressing

Every device connected to a network requires an IP address.

An IP address uniquely identifies a device for communication.

There are two major versions:

| Version | Length |
|---------|---------|
| IPv4 | 32-bit |
| IPv6 | 128-bit |

Example IPv4:

```text
192.168.1.10
```

Example IPv6:

```text
2001:db8::10
```

---

# 8. Ports and Protocols

Applications communicate through port numbers.

| Port | Protocol |
|------|----------|
| 20/21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67/68 | DHCP |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 161 | SNMP |
| 389 | LDAP |
| 443 | HTTPS |

Wireshark uses port numbers together with protocol detection to decode captured traffic.

---

# 9. Client-Server Communication

Most modern applications follow the client-server model.

```text
Client
   │
   │ Request
   ▼
Server
   │
   │ Response
   ▼
Client
```

Examples include:

- Web browsing
- Email
- File transfers
- API communication
- Database access

Wireshark captures both requests and responses, enabling complete conversation analysis.

---

# 10. Network Communication Workflow

A simplified communication process is shown below.

```text
User Action
      │
      ▼
Application
      │
      ▼
TCP / UDP
      │
      ▼
IP
      │
      ▼
Ethernet
      │
      ▼
Network
      │
      ▼
Destination Device
```

Each step generates information that Wireshark can capture and analyze.

---

# 11. Summary

After completing this course, you should understand:

- What a computer network is
- Common network types
- The purpose of network devices
- The OSI Model
- The TCP/IP Model
- How encapsulation works
- The difference between frames, packets, and segments
- Basic IP addressing
- Common ports and protocols
- The client-server communication model

These networking fundamentals provide the foundation required for effective packet analysis throughout the remainder of the Wireshark Master Academy.

---

# Key Takeaways

✓ Every packet exists because two devices are communicating.

✓ Network communication follows layered models such as OSI and TCP/IP.

✓ Wireshark displays communication layer by layer.

✓ Understanding encapsulation makes packet analysis significantly easier.

✓ Strong networking fundamentals are essential for mastering Wireshark.

---

# Next Course

## Course 03

**Installing Wireshark**