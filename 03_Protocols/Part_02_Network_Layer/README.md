# Part 02 — Network Layer

Learn how packets travel across networks using IPv4, IPv6, ICMP, and IGMP.

---

# About This Part

The Network Layer is responsible for delivering packets between different networks.

Unlike the Link Layer, which only communicates within a local network, the Network Layer enables communication across cities, countries, and even the Internet.

Every website you visit, every cloud service you access, and every remote server you connect to depends on Network Layer protocols.

Understanding these protocols is essential for effective packet analysis with Wireshark.

This section introduces the protocols responsible for:

- Logical Addressing
- Packet Routing
- Network Diagnostics
- Multicast Communication

---

# Learning Objectives

After completing this part, you will be able to:

- Understand IPv4 addressing.
- Understand IPv6 architecture.
- Analyze IP headers.
- Read ICMP messages.
- Understand multicast communication.
- Troubleshoot routing issues.
- Interpret Network Layer packets in Wireshark.

---

# Learning Path

```text
IPv4
   │
   ▼
IPv6
   │
   ▼
ICMP
   │
   ▼
IGMP
```

---

# Chapter Overview

## 04 — IPv4

Learn:

- IPv4 Header
- Source IP
- Destination IP
- TTL
- Fragmentation
- Routing Basics

---

## 05 — IPv6

Learn:

- IPv6 Address Structure
- Header Format
- Extension Headers
- Neighbor Discovery
- Address Types

---

## 06 — ICMP

Learn:

- Echo Request
- Echo Reply
- Destination Unreachable
- Time Exceeded
- Traceroute
- Diagnostic Messages

---

## 07 — IGMP

Learn:

- Multicast Basics
- Membership Reports
- Queries
- Multicast Groups
- Streaming Applications

---

# Layer Overview

```text
OSI Layer 3

+----------------------------+
| IPv4 / IPv6 Header         |
+----------------------------+
| Source Address             |
| Destination Address        |
| TTL / Hop Limit            |
| Protocol                   |
| Payload                    |
+----------------------------+
```

---

# Difficulty

```text
Beginner → Intermediate

██████████████████████
```

This part introduces routing and logical addressing, forming the foundation for Transport and Application Layer protocols.

---

# Estimated Completion Time

| Activity | Time |
|----------|------|
| Reading | 3 Hours |
| Packet Analysis | 3 Hours |
| Practice | 2 Hours |

**Total:** **8 Hours**

---

# Skills You'll Gain

After completing this part, you will understand:

- IPv4 Communication
- IPv6 Communication
- Routing Concepts
- ICMP Diagnostics
- Multicast Networking
- Layer 3 Packet Analysis

---

# Recommended Practice

For each protocol:

1. Read the lesson.
2. Capture real traffic.
3. Expand every header field in Wireshark.
4. Compare multiple packets.
5. Observe how routing affects communication.

---

# Next Part

Continue to **Part 03 — Transport Layer**, where you'll learn how TCP and UDP establish, manage, and deliver reliable communication between applications.