# Part 03 — Network Protocols

> Analyze the fundamental protocols that enable communication between devices using Wireshark.

---

# Overview

Modern networks rely on many protocols working together across different layers.

Understanding these protocols is essential for:

- Network troubleshooting
- Security monitoring
- Packet analysis
- Incident response
- Penetration testing

This section focuses on the core protocols used in everyday communication:

- ARP
- DHCP
- TCP
- UDP

Students will analyze how devices discover each other, obtain network configuration, establish connections, and exchange data.

---

# Learning Objectives

After completing this section, you will be able to:

- Understand Layer 2 communication.
- Analyze MAC address resolution.
- Understand automatic IP assignment.
- Analyze TCP connection establishment.
- Understand UDP communication.
- Inspect protocol headers.
- Identify abnormal protocol behavior.

---

# Difficulty

⭐⭐☆☆☆ Intermediate

---

# Prerequisites

Before starting this section, you should understand:

- Basic packet capture
- Wireshark interface
- Display filters
- TCP/IP fundamentals

Recommended completion:

```text
Part 01 — Basic Capture
        |
        ↓
Part 02 — Web Analysis
```

---

# Labs

This section contains four protocol analysis laboratories.

| Lab | Topic | Difficulty |
|---|---|---|
| 07 | ARP Analysis | ⭐⭐ |
| 08 | DHCP Analysis | ⭐⭐ |
| 09 | TCP Analysis | ⭐⭐ |
| 10 | UDP Analysis | ⭐⭐ |

---

# Learning Path

Follow the recommended order:

```text
07 — ARP Analysis
        |
        ↓
08 — DHCP Analysis
        |
        ↓
09 — TCP Analysis
        |
        ↓
10 — UDP Analysis
```

Each protocol builds the foundation for the next one.

---

# Lab 07 — ARP Analysis

## Objective

Understand how devices discover MAC addresses on a local network.

You will analyze:

- ARP Requests
- ARP Replies
- MAC address resolution
- Broadcast communication

Main concepts:

- Layer 2 communication
- Ethernet frames
- Local network discovery

---

# Lab 08 — DHCP Analysis

## Objective

Understand how devices automatically receive network configuration.

You will analyze:

- DHCP Discover
- DHCP Offer
- DHCP Request
- DHCP ACK

Main concepts:

- DORA process
- IP assignment
- Network configuration

---

# Lab 09 — TCP Analysis

## Objective

Understand reliable communication using TCP.

You will analyze:

- Three-Way Handshake
- SYN packets
- ACK packets
- Sequence numbers
- Connection termination

Main concepts:

- Connection-oriented communication
- Reliability
- Flow control

---

# Lab 10 — UDP Analysis

## Objective

Understand fast connectionless communication using UDP.

You will analyze:

- UDP headers
- Source and destination ports
- DNS traffic
- UDP-based applications

Main concepts:

- Connectionless communication
- Speed vs reliability
- Transport layer behavior

---

# Tools Used

## Primary Tool

```
Wireshark
```

---

## Supporting Tools

```
ping

ipconfig / ifconfig

dhclient

netstat

ss
```

---

# Important Wireshark Filters

## ARP Traffic

```
arp
```

---

## ARP Requests

```
arp.opcode == 1
```

---

## ARP Replies

```
arp.opcode == 2
```

---

## DHCP Traffic

```
bootp
```

---

## TCP Traffic

```
tcp
```

---

## TCP SYN Packets

```
tcp.flags.syn == 1
```

---

## TCP SYN + ACK

```
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

---

## TCP Reset

```
tcp.flags.reset == 1
```

---

## UDP Traffic

```
udp
```

---

# PCAP Files

Practice captures are located in:

```
../../PCAP_Files/Network_Protocols/
```

Example structure:

```
PCAP_Files

└── Network_Protocols
    ├── arp_analysis.pcapng
    ├── dhcp_analysis.pcapng
    ├── tcp_analysis.pcapng
    └── udp_analysis.pcapng
```

---

# Expected Skills After Completion

After finishing this section, you should understand:

- How devices communicate on local networks.
- How IP addresses are assigned.
- How TCP connections are established.
- How UDP communication works.
- How to identify protocol behavior in packets.

---

# Security Perspective

Understanding network protocols is critical for:

## Blue Team

Detect:

- ARP spoofing
- DHCP attacks
- Suspicious TCP behavior
- Abnormal UDP traffic

---

## Red Team

Understand:

- Network discovery
- Service communication
- Attack traffic patterns

---

## Incident Response

Analyze:

- Communication timeline
- Suspicious connections
- Protocol anomalies

---

# Common Mistakes

## Confusing IP and MAC Addresses

Remember:

```text
IP Address

↓

Logical Address


MAC Address

↓

Physical Address
```

---

## Ignoring Layer Relationships

A complete communication usually involves:

```text
Ethernet

↓

IP

↓

TCP / UDP

↓

Application Protocol
```

---

## Analyzing Only One Packet

Always examine:

- Request
- Response
- Communication flow

---

# Mini Challenge

Capture traffic from your own machine.

Analyze:

1. ARP request when connecting to gateway.
2. DHCP renewal process.
3. TCP connection to a website.
4. UDP DNS query.

Create a small protocol map.

---

# Completion Checklist

Before continuing:

- [ ] ARP analyzed
- [ ] DHCP DORA process understood
- [ ] TCP handshake analyzed
- [ ] UDP traffic analyzed
- [ ] Headers inspected
- [ ] Filters applied
- [ ] PCAP files reviewed

---

# Next Section

Continue with:

➡ **Part 04 — Blue Team**

You will move from protocol analysis to defensive security operations:

- Port Scan Detection
- Brute Force Detection
- Malware Traffic Analysis
- Ransomware Investigation
- DNS Tunneling Detection
- Data Exfiltration Detection

---