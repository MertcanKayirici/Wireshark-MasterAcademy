# IPv4 Header

Reference Guide

---

# Overview

The Internet Protocol version 4 (IPv4) header contains the information required to deliver packets across interconnected networks.

Every IPv4 packet includes a header that provides addressing, routing, fragmentation, and protocol information.

Understanding the IPv4 header is essential for:

- Packet Analysis
- Network Troubleshooting
- Routing
- Cybersecurity
- Digital Forensics
- Incident Response

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand every IPv4 header field
- Analyze IPv4 packets in Wireshark
- Interpret TTL values
- Understand fragmentation
- Identify transport protocols
- Troubleshoot IPv4 communication

---

# IPv4 Packet Structure

```
+-------------------+
| IPv4 Header       |
+-------------------+
| TCP / UDP Header  |
+-------------------+
| Application Data  |
+-------------------+
```

---

# IPv4 Header Layout

```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version| IHL | DSCP | ECN |        Total Length                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      Identification           |Flags|    Fragment Offset      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   TTL   |   Protocol  |       Header Checksum                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Source IP Address                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|              Destination IP Address                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Options (Optional) | Padding                                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

---

# IPv4 Header Fields

| Field | Size | Purpose |
|--------|------|----------|
| Version | 4 bits | IP Version |
| IHL | 4 bits | Header Length |
| DSCP | 6 bits | QoS |
| ECN | 2 bits | Congestion Notification |
| Total Length | 16 bits | Entire Packet Length |
| Identification | 16 bits | Fragment Identification |
| Flags | 3 bits | Fragment Control |
| Fragment Offset | 13 bits | Fragment Position |
| TTL | 8 bits | Time To Live |
| Protocol | 8 bits | Next Protocol |
| Header Checksum | 16 bits | Header Integrity |
| Source Address | 32 bits | Sender IP |
| Destination Address | 32 bits | Receiver IP |

---

# Version

Specifies the IP version.

```
4
```

IPv6 packets contain:

```
6
```

---

# Internet Header Length (IHL)

Indicates the size of the IPv4 header.

Minimum:

```
20 Bytes
```

Maximum:

```
60 Bytes
```

Most packets use the minimum header size.

---

# DSCP

Differentiated Services Code Point.

Used for:

- Quality of Service (QoS)
- Traffic Prioritization
- Voice over IP
- Video Streaming

---

# ECN

Explicit Congestion Notification.

Allows routers to signal congestion without dropping packets.

---

# Total Length

Represents the complete IPv4 packet size.

Includes:

- IPv4 Header
- Transport Header
- Payload

Maximum:

```
65,535 Bytes
```

---

# Identification

Every IPv4 packet receives an Identification value.

If fragmentation occurs, every fragment shares the same Identification field.

---

# Flags

Three bits are used.

| Flag | Meaning |
|------|----------|
| Reserved | Always 0 |
| DF | Don't Fragment |
| MF | More Fragments |

---

# Fragment Offset

Specifies where the fragment belongs in the original packet.

Used when fragmented packets are reassembled.

---

# Time To Live (TTL)

TTL prevents packets from looping forever.

Each router decreases TTL by:

```
1
```

When TTL reaches:

```
0
```

The router discards the packet and usually returns an ICMP Time Exceeded message.

Common initial TTL values:

| Operating System | Typical TTL |
|------------------|------------|
| Linux | 64 |
| Windows | 128 |
| Cisco | 255 |

---

# Protocol Field

Identifies the encapsulated Layer 4 protocol.

| Value | Protocol |
|--------|----------|
| 1 | ICMP |
| 2 | IGMP |
| 6 | TCP |
| 17 | UDP |
| 41 | IPv6 |
| 50 | ESP |
| 51 | AH |
| 89 | OSPF |

---

# Header Checksum

Verifies the integrity of the IPv4 header.

Routers recalculate this value whenever header fields (such as TTL) change.

---

# Source IP Address

Example:

```
192.168.1.10
```

Represents the sender of the packet.

---

# Destination IP Address

Example:

```
8.8.8.8
```

Represents the intended receiver.

---

# IPv4 Fragmentation

When a packet exceeds the Maximum Transmission Unit (MTU), it may be divided into fragments.

```
Original Packet

↓

Fragment 1

↓

Fragment 2

↓

Fragment 3
```

The destination host reassembles the fragments.

---

# Encapsulation

```
Ethernet

↓

IPv4

↓

TCP

↓

HTTP
```

IPv4 sits between Layer 2 and Layer 4 protocols.

---

# IPv4 in Wireshark

Typical packet:

```
Frame

↓

Ethernet II

↓

Internet Protocol Version 4

↓

TCP

↓

HTTP
```

Expanding the IPv4 section reveals all header fields.

---

# Common Wireshark Fields

| Field | Description |
|--------|-------------|
| ip.version | IP Version |
| ip.hdr_len | Header Length |
| ip.len | Total Length |
| ip.ttl | Time To Live |
| ip.proto | Encapsulated Protocol |
| ip.src | Source IP |
| ip.dst | Destination IP |
| ip.id | Identification |
| ip.flags | Fragmentation Flags |
| ip.frag_offset | Fragment Offset |

---

# Useful Display Filters

All IPv4 traffic

```text
ip
```

Specific source IP

```text
ip.src == 192.168.1.100
```

Specific destination IP

```text
ip.dst == 192.168.1.100
```

Any packet involving an IP

```text
ip.addr == 192.168.1.100
```

TCP packets

```text
ip.proto == 6
```

UDP packets

```text
ip.proto == 17
```

ICMP packets

```text
ip.proto == 1
```

Packets with low TTL

```text
ip.ttl < 5
```

Fragmented packets

```text
ip.flags.mf == 1
```

Don't Fragment flag

```text
ip.flags.df == 1
```

---

# Common Troubleshooting Scenarios

| Observation | Possible Cause |
|-------------|----------------|
| TTL expired | Routing loop |
| Many fragments | MTU mismatch |
| DF flag set | Path MTU Discovery |
| Invalid checksum | Corrupted packet or checksum offloading |
| Incorrect destination IP | Routing or configuration issue |

---

# Tips

✔ Learn the Protocol field values.

✔ Monitor TTL during routing analysis.

✔ Investigate fragmentation if packet loss occurs.

✔ Remember that most checksum errors in captures are caused by checksum offloading, not actual transmission errors.

---

# Summary

The IPv4 header contains all the information required to deliver packets across IP networks, including addressing, routing, fragmentation, and protocol identification. Understanding each header field is fundamental for efficient packet analysis, troubleshooting, and cybersecurity investigations.

---

# Next Reference

Continue with **09_TCP_Header.md** to examine the TCP header in detail, including sequence numbers, acknowledgment numbers, window size, flags, and connection management.