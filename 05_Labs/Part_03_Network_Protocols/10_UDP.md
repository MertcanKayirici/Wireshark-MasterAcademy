# Lab 10 — UDP Analysis

> Capture and analyze UDP traffic to understand connectionless communication and compare it with TCP.

---

# Overview

User Datagram Protocol (UDP) is a lightweight, connectionless transport-layer protocol designed for fast data transmission.

Unlike TCP, UDP does not establish a connection, acknowledge received packets, or retransmit lost data. This makes UDP ideal for applications where speed is more important than guaranteed delivery.

In this lab, you will capture UDP traffic, inspect UDP headers, compare UDP with TCP, and analyze common protocols that rely on UDP.

---

# Learning Objectives

After completing this lab, you will be able to:

- Capture UDP traffic.
- Identify UDP packets.
- Analyze the UDP header.
- Compare UDP and TCP.
- Inspect common UDP-based protocols.
- Apply UDP display filters.
- Understand when UDP is preferred.

---

# Difficulty

⭐⭐☆☆☆ Intermediate

---

# Estimated Time

20–30 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Labs 01–09
- Internet connection

---

# Lab Environment

| Component | Value |
|----------|-------|
| Operating System | Windows / Linux / macOS |
| Tool | Wireshark |
| Protocol | UDP |
| Transport Layer | Layer 4 |

---

# Background

Unlike TCP, UDP sends packets without establishing a connection.

Communication simply begins immediately.

```text
Client

↓

UDP Packet

↓

Server

↓

UDP Packet

↓

Client
```

There is:

- No Three-Way Handshake
- No Sequence Numbers
- No Acknowledgments
- No Retransmissions

This makes UDP significantly faster, but less reliable.

---

# Common UDP Protocols

Many important protocols use UDP.

Examples include:

| Protocol | Default Port |
|----------|-------------:|
| DNS | 53 |
| DHCP | 67 / 68 |
| NTP | 123 |
| SNMP | 161 |
| TFTP | 69 |
| QUIC (HTTP/3) | 443 |
| RTP | Dynamic |

---

# Step 1 — Start Wireshark

Launch Wireshark.

Select the active network interface.

Start packet capture.

---

# Step 2 — Generate UDP Traffic

Generate some UDP traffic.

Examples:

- Browse websites (DNS queries)
- Renew your DHCP lease
- Query an NTP server
- Use an application that supports QUIC/HTTP3

---

# Step 3 — Stop Packet Capture

Stop the capture after sufficient traffic has been generated.

---

# Step 4 — Filter UDP Packets

Apply:

```text
udp
```

Only UDP packets should remain.

---

# Step 5 — Inspect the UDP Header

Expand:

```text
User Datagram Protocol
```

Observe:

- Source Port
- Destination Port
- Length
- Checksum

Questions:

- Which source port is being used?
- Which destination port is being used?
- What is the total UDP length?

---

# Step 6 — Inspect the Encapsulated Protocol

Expand the protocol immediately following UDP.

Examples:

```text
UDP

↓

DNS
```

or

```text
UDP

↓

DHCP
```

or

```text
UDP

↓

QUIC
```

Which application-layer protocol is using UDP?

---

# Step 7 — Compare TCP and UDP

Review the differences.

| Feature | TCP | UDP |
|----------|-----|-----|
| Connection | Yes | No |
| Reliable Delivery | Yes | No |
| Acknowledgments | Yes | No |
| Retransmission | Yes | No |
| Speed | Lower | Higher |
| Header Size | Larger | Smaller |

---

# Step 8 — Apply Additional Filters

All UDP traffic

```text
udp
```

DNS

```text
udp.port == 53
```

DHCP

```text
udp.port == 67 || udp.port == 68
```

NTP

```text
udp.port == 123
```

QUIC

```text
udp.port == 443
```

Specific Source Port

```text
udp.srcport == 53
```

Specific Destination Port

```text
udp.dstport == 53
```

---

# Step 9 — Follow a Conversation

Select a UDP packet.

Navigate to:

```text
Statistics

↓

Conversations

↓

UDP
```

Observe:

- Endpoints
- Packet count
- Bytes transferred

How does this differ from TCP conversations?

---

# Step 10 — Save the Capture

Save the capture as:

```text
lab10_udp_analysis.pcapng
```

---

# Troubleshooting

## No UDP Packets

Possible causes:

- Browser is using cached data.
- No DNS queries occurred.
- Wrong network interface selected.

Generate additional DNS traffic by visiting new websites.

---

## Only DNS Packets Visible

This is normal on many systems.

DNS is one of the most common UDP protocols.

---

## No QUIC Traffic

Possible causes:

- Browser does not support HTTP/3.
- HTTP/3 is disabled.
- Website does not offer QUIC.

---

# Lab Checklist

Before continuing, ensure that:

- UDP packets were captured.
- UDP header was inspected.
- Source and destination ports were identified.
- Encapsulated protocol was identified.
- UDP filters were applied.
- Capture file was saved.

---

# Challenge

Capture traffic from three different UDP-based protocols.

Examples:

- DNS
- DHCP
- NTP

Compare:

- Packet size.
- Source ports.
- Destination ports.
- Number of packets exchanged.

Which protocol generated the largest packets?

---

# Bonus Challenge

Capture both TCP and UDP traffic simultaneously.

Compare:

- Header size.
- Connection establishment.
- Packet exchange.
- Communication behavior.

Can you clearly identify which packets belong to TCP and which belong to UDP without using display filters?

---

# Key Takeaways

- UDP is a connectionless transport-layer protocol.
- UDP prioritizes speed over reliability.
- Many critical network services rely on UDP.
- UDP headers are much smaller than TCP headers.
- Wireshark makes it easy to distinguish TCP and UDP traffic through protocol decoding and display filters.

---

# Part Summary

Congratulations! You have completed **Part 03 — Network Protocols**.

You have successfully analyzed:

- ARP
- DHCP
- TCP
- UDP

These protocols form the foundation of modern network communication and are essential knowledge for packet analysis, troubleshooting, digital forensics, and cybersecurity.

---

# Next Lab

➡ **Part 04 — Blue Team**

Continue with **Lab 11 — Port Scan Detection**, where you will learn how to identify Nmap scans in Wireshark by analyzing SYN packets, connection attempts, scan patterns, and suspicious network behavior.