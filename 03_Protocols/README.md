# Wireshark Master Academy — Protocols

Master the network protocols that power modern communication, from Ethernet and TCP/IP to DNS, HTTP, TLS, Kerberos, and enterprise authentication protocols.

---

# About This Section

Understanding protocols is the foundation of effective packet analysis.

Wireshark does not simply capture packets—it decodes protocols.

To interpret packet captures correctly, you must understand how each protocol works, what its purpose is, and how it appears on the network.

This section provides a structured learning path through the most important protocols encountered in enterprise networks, cybersecurity operations, and penetration testing.

Rather than memorizing packet fields, you will learn:

- Why each protocol exists
- How it operates
- How Wireshark decodes it
- Common packet structures
- Typical communication flows
- Security considerations
- Troubleshooting techniques

---

# Learning Objectives

After completing this section, you will be able to:

- Understand the TCP/IP protocol suite.
- Analyze Layer 2 through Layer 7 protocols.
- Recognize protocol headers.
- Interpret protocol conversations.
- Troubleshoot protocol-related issues.
- Identify abnormal protocol behavior.
- Understand authentication protocols.
- Analyze encrypted and unencrypted traffic.
- Read enterprise network communications.

---

# Learning Path

```text
Link Layer
      │
      ▼
Network Layer
      │
      ▼
Transport Layer
      │
      ▼
Application Layer
```

---

# Section Structure

## Part 01 — Link Layer

Learn the protocols responsible for local network communication.

Topics:

- Ethernet
- ARP
- VLAN

---

## Part 02 — Network Layer

Learn how devices communicate across networks.

Topics:

- IPv4
- IPv6
- ICMP
- IGMP

---

## Part 03 — Transport Layer

Understand reliable and unreliable communication.

Topics:

- TCP
- UDP
- TCP Three-Way Handshake
- TCP Flags
- TCP Flow

---

## Part 04 — Application Layer

Learn the protocols most commonly analyzed during real investigations.

Topics:

- DNS
- DHCP
- HTTP
- HTTPS / TLS
- HTTP/2
- HTTP/3
- FTP
- SSH
- SMTP
- POP3
- IMAP
- SMB
- Kerberos
- LDAP
- RDP

---

# Protocol Stack Overview

```text
Application Layer
│
├── HTTP
├── HTTPS
├── DNS
├── DHCP
├── FTP
├── SSH
├── SMTP
├── POP3
├── IMAP
├── SMB
├── Kerberos
├── LDAP
└── RDP

────────────────────────

Transport Layer

├── TCP
└── UDP

────────────────────────

Network Layer

├── IPv4
├── IPv6
├── ICMP
└── IGMP

────────────────────────

Link Layer

├── Ethernet
├── ARP
└── VLAN
```

---

# Difficulty Progression

```text
Beginner

████████□□□□□□□□□□□□□□

Intermediate

████████████████□□□□□□

Advanced

████████████████████████
```

The protocols become increasingly complex as you progress through the section.

For the best learning experience, study them in order.

---

# Estimated Completion Time

| Activity | Estimated Time |
|-----------|----------------|
| Reading | 12–15 Hours |
| Packet Analysis Practice | 10–15 Hours |
| Lab Exercises | 8–12 Hours |

**Total Recommended Time:** **30–40 Hours**

---

# Skills You'll Gain

By completing this section, you will learn how to analyze:

- Ethernet Frames
- ARP Resolution
- VLAN Tagging
- IPv4 Routing
- IPv6 Communication
- ICMP Diagnostics
- TCP Sessions
- UDP Traffic
- DNS Queries
- DHCP Negotiation
- HTTP Requests
- HTTPS Handshakes
- TLS Certificates
- SSH Sessions
- Email Protocols
- Windows Authentication
- Active Directory Communication
- Remote Desktop Traffic

---

# Recommended Study Method

For every protocol:

1. Read the lesson.
2. Capture live traffic.
3. Locate the protocol in Wireshark.
4. Examine packet fields.
5. Follow the communication flow.
6. Compare with related protocols.
7. Complete the corresponding lab.

Learning protocols is most effective through real packet analysis rather than theory alone.

---

# Prerequisites

Before starting this section, you should complete:

- Wireshark Course
- Network Basics
- Packet Structure
- Capture Filters
- Display Filters

---

# After Completing This Section

You will be prepared to:

- Analyze enterprise network traffic.
- Troubleshoot protocol issues.
- Investigate malware communications.
- Understand Active Directory traffic.
- Perform incident response investigations.
- Analyze penetration testing traffic.
- Read complex packet captures with confidence.

---

# Next Step

Begin with **Part 01 — Link Layer**, where you'll explore Ethernet, ARP, and VLAN communication—the foundation of every packet captured by Wireshark.

Happy Learning!