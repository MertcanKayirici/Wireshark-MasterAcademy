# Wireshark Master Academy

# Course 06

# Understanding Packet Structure

---

## Course Information

**Course Number:** 06

**Difficulty:** Beginner

**Estimated Reading Time:** 45–60 Minutes

**Prerequisites:** Course 05 – Capturing Network Traffic

---

# Table of Contents

1. What is a Packet?
2. Packet vs Frame vs Segment
3. Packet Encapsulation
4. Packet Decapsulation
5. Packet Structure in Wireshark
6. Understanding Protocol Layers
7. Header and Payload
8. Packet Fields
9. Following a Packet Through the Network
10. Why Packet Structure Matters
11. Summary

---

# 1. What is a Packet?

A packet is a small unit of data transmitted across a computer network.

Whenever devices communicate, the information is divided into packets before being sent.

Each packet contains:

- Control information
- Source information
- Destination information
- Actual data

Rather than sending one large block of information, networks transmit many small packets.

---

## Simple Definition

Imagine sending a long book through the mail.

Instead of mailing the entire book in one huge box, you divide it into many smaller packages.

Each package contains:

- Sender information
- Receiver information
- Package number
- Part of the book

Network communication works in the same way.

```text
Large Data
     │
     ▼
Packet 1
Packet 2
Packet 3
Packet 4
     │
     ▼
Destination
```

---

# 2. Packet vs Frame vs Segment

Different network layers use different names for transmitted data.

| Layer | Data Unit |
|--------|-----------|
| Application | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

Although people often say "packet" for simplicity, Wireshark displays data from all layers.

---

# 3. Packet Encapsulation

Before data leaves a device, every network layer adds its own header.

This process is called **Encapsulation**.

Example:

```text
Application Data
        │
        ▼
+----------------------+
| TCP Header           |
+----------------------+
| Application Data     |
+----------------------+

        │
        ▼

+----------------------+
| IP Header            |
+----------------------+
| TCP Header           |
+----------------------+
| Application Data     |
+----------------------+

        │
        ▼

+----------------------+
| Ethernet Header      |
+----------------------+
| IP Header            |
+----------------------+
| TCP Header           |
+----------------------+
| Application Data     |
+----------------------+
```

Each layer adds additional information needed for communication.

---

# 4. Packet Decapsulation

When the destination device receives the frame, the reverse process occurs.

Each layer removes its own header.

```text
Ethernet Header
        │
Removed
        ▼
IP Header
        │
Removed
        ▼
TCP Header
        │
Removed
        ▼
Application Data
```

This process is known as **Decapsulation**.

---

# 5. Packet Structure in Wireshark

When selecting a packet, Wireshark organizes it into protocol layers.

Example:

```text
Frame

Ethernet II

Internet Protocol Version 4

Transmission Control Protocol

Hypertext Transfer Protocol
```

Each layer can be expanded independently.

This makes protocol analysis significantly easier.

---

# 6. Understanding Protocol Layers

Each protocol layer has a different responsibility.

| Layer | Responsibility |
|--------|----------------|
| Ethernet | Local network delivery |
| IP | Routing between networks |
| TCP | Reliable communication |
| UDP | Fast communication |
| HTTP | Web communication |
| DNS | Name resolution |
| TLS | Encryption |

Wireshark decodes each protocol separately.

---

# 7. Header and Payload

Every packet consists of two primary components.

## Header

Contains control information.

Examples include:

- Source address
- Destination address
- Port numbers
- Sequence numbers
- Flags
- Checksums

---

## Payload

Contains the actual transmitted data.

Example:

```text
+---------------------------+
| Header                    |
+---------------------------+
| Payload                   |
+---------------------------+
```

Applications typically interact only with the payload, while network devices rely heavily on the header.

---

# 8. Packet Fields

Each protocol defines its own fields.

Example TCP Header:

| Field | Purpose |
|--------|----------|
| Source Port | Sender application |
| Destination Port | Receiver application |
| Sequence Number | Packet ordering |
| Acknowledgment Number | Reliability |
| Flags | Connection state |
| Window Size | Flow control |
| Checksum | Error detection |

Wireshark automatically decodes these fields into readable values.

---

# 9. Following a Packet Through the Network

A packet travels through multiple devices before reaching its destination.

```text
Application
      │
      ▼
TCP
      │
      ▼
IP
      │
      ▼
Ethernet
      │
      ▼
Switch
      │
      ▼
Router
      │
      ▼
Internet
      │
      ▼
Destination Router
      │
      ▼
Destination Computer
```

At each step, some header information may change while the payload usually remains unchanged.

---

# 10. Why Packet Structure Matters

Understanding packet structure allows analysts to:

- Identify protocol errors
- Detect malformed packets
- Troubleshoot communication problems
- Analyze malware traffic
- Investigate security incidents
- Understand protocol behavior
- Perform packet-level forensic analysis

Without understanding packet structure, Wireshark becomes much harder to use effectively.

---

# 11. Summary

After completing this course, you should understand:

- What a packet is
- The difference between packets, frames, and segments
- Encapsulation
- Decapsulation
- Protocol layers
- Headers and payloads
- Common packet fields
- How packets travel across a network
- Why packet structure is important

These concepts form the foundation for analyzing every protocol discussed throughout the remainder of this academy.

---

# Key Takeaways

✓ Network communication is performed using packets.

✓ Every protocol adds its own header during encapsulation.

✓ Wireshark displays packets layer by layer.

✓ Headers contain control information, while payloads contain application data.

✓ Understanding packet structure is essential for effective packet analysis.

---

# Next Course

## Course 07

**Capture Filters**