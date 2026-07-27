# Part 01 — Link Layer

Learn how devices communicate on the local network by understanding Ethernet, ARP, and VLAN technologies.

---

# About This Part

The Link Layer is the foundation of every network communication.

Before IP addresses, DNS queries, or HTTP requests can exist, devices must first communicate over the local network.

This section introduces the protocols responsible for delivering frames between devices connected to the same physical or virtual network.

Understanding the Link Layer helps explain:

- How computers find each other
- How switches forward traffic
- How MAC addresses are used
- How VLANs separate networks
- Why ARP is required before IP communication

These concepts form the basis for everything analyzed in Wireshark.

---

# Learning Objectives

After completing this part, you will be able to:

- Understand Ethernet frames.
- Read MAC addresses.
- Explain ARP communication.
- Understand VLAN tagging.
- Analyze Layer 2 traffic in Wireshark.
- Troubleshoot local network issues.

---

# Learning Path

```text
Ethernet
     │
     ▼
ARP
     │
     ▼
VLAN
```

---

# Chapter Overview

## 01 — Ethernet

Learn:

- Ethernet Frame Structure
- Source MAC
- Destination MAC
- EtherType
- Frame Check Sequence
- Broadcast Frames

---

## 02 — ARP

Learn:

- Why ARP exists
- ARP Request
- ARP Reply
- ARP Cache
- Gratuitous ARP
- ARP Spoofing

---

## 03 — VLAN

Learn:

- VLAN Basics
- 802.1Q Tagging
- Access Ports
- Trunk Ports
- Native VLAN
- VLAN Communication

---

# Layer Overview

```text
OSI Layer 2

+-----------------------+
| Ethernet Frame        |
+-----------------------+
| Destination MAC       |
| Source MAC            |
| EtherType             |
| Payload               |
| FCS                   |
+-----------------------+
```

---

# Difficulty

```text
Beginner

████████████████████
```

This part introduces the core concepts required before studying higher-layer protocols.

---

# Estimated Completion Time

| Activity | Time |
|----------|------|
| Reading | 2 Hours |
| Packet Analysis | 2 Hours |
| Practice | 1 Hour |

**Total:** **5 Hours**

---

# Skills You'll Gain

After completing this part, you will understand:

- Ethernet Communication
- MAC Addressing
- ARP Resolution
- Broadcast Traffic
- VLAN Segmentation
- Layer 2 Packet Analysis

---

# Recommended Practice

For every lesson:

1. Read the chapter.
2. Capture packets.
3. Locate the protocol in Wireshark.
4. Expand every protocol field.
5. Compare multiple packets.

---

# Next Part

Continue to **Part 02 — Network Layer**, where communication moves beyond the local network using IPv4, IPv6, ICMP, and IGMP.