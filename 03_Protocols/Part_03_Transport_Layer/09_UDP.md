# UDP (User Datagram Protocol)

OSI Layer 4 • Transport Layer

---

# Overview

User Datagram Protocol (UDP) is a connectionless transport layer protocol designed for fast and lightweight communication.

Unlike TCP, UDP does not establish a connection before transmitting data, does not guarantee packet delivery, ordering, or error recovery.

Because of its low overhead and minimal latency, UDP is widely used in applications where speed is more important than perfect reliability.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand how UDP works.
- Explain connectionless communication.
- Read UDP headers.
- Compare UDP with TCP.
- Analyze UDP traffic in Wireshark.
- Identify common UDP-based protocols.

---

# Why UDP Matters

Many real-time applications cannot tolerate delays caused by retransmissions.

Examples include:

- Voice Calls (VoIP)
- Video Streaming
- Online Gaming
- Live Broadcasting

In these scenarios, receiving data quickly is more important than receiving every packet.

---

# TCP vs UDP

| Feature | TCP | UDP |
|----------|-----|-----|
| Connection | Yes | No |
| Reliable Delivery | Yes | No |
| Ordered Delivery | Yes | No |
| Error Recovery | Yes | No |
| Speed | Slower | Faster |
| Header Size | 20–60 Bytes | 8 Bytes |

---

# UDP Communication

Unlike TCP, UDP sends data immediately.

```text
Client

↓

UDP Datagram

↓

Server
```

There is no connection establishment or acknowledgment process.

---

# UDP Header Structure

```text
+-----------------------------+
| Source Port                 |
+-----------------------------+
| Destination Port            |
+-----------------------------+
| Length                      |
+-----------------------------+
| Checksum                    |
+-----------------------------+
| Payload                     |
+-----------------------------+
```

---

# Header Fields

| Field | Description |
|--------|-------------|
| Source Port | Sending application |
| Destination Port | Receiving application |
| Length | Datagram length |
| Checksum | Error detection |
| Payload | Application data |

---

# Connectionless Communication

UDP does not perform:

- Three-Way Handshake
- Acknowledgments (ACK)
- Retransmissions
- Flow Control
- Congestion Control

Packets are sent independently.

---

# Packet Loss

If a UDP packet is lost:

```text
Packet 1

✓

Packet 2

Lost

Packet 3

✓
```

The receiver does not request retransmission.

Whether recovery occurs depends on the application.

---

# Common UDP Applications

| Port | Protocol |
|------|----------|
| 53 | DNS |
| 67 | DHCP Server |
| 68 | DHCP Client |
| 69 | TFTP |
| 123 | NTP |
| 161 | SNMP |
| 162 | SNMP Trap |
| 514 | Syslog |

Other common uses include:

- RTP
- QUIC (HTTP/3)
- Video Streaming
- Online Gaming
- VPN Protocols

---

# Advantages of UDP

- Very fast
- Small header
- Low latency
- Minimal overhead
- Efficient for multicast
- Suitable for real-time applications

---

# Disadvantages of UDP

- No reliability
- No packet ordering
- No retransmissions
- No congestion control
- Possible packet loss

Applications must handle reliability if required.

---

# UDP in Wireshark

Typical protocol stack:

```text
Ethernet II

↓

IPv4

↓

UDP

↓

DNS
```

Useful fields include:

- Source Port
- Destination Port
- Length
- Checksum

---

# Common Wireshark Display Filters

Show all UDP traffic:

```text
udp
```

Source Port:

```text
udp.srcport == 53
```

Destination Port:

```text
udp.dstport == 53
```

DNS over UDP:

```text
udp.port == 53
```

DHCP:

```text
bootp
```

NTP:

```text
ntp
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Run:

```bash
nslookup google.com
```

or

```bash
dig google.com
```

4. Stop the capture.
5. Locate the DNS packets.
6. Expand the UDP header.
7. Identify:
   - Source Port
   - Destination Port
   - Length
   - Checksum

---

# TCP vs UDP Example

Downloading a file:

```text
TCP

Reliable

↓

Every byte matters.
```

Watching a live football match:

```text
UDP

Fast

↓

Occasional packet loss is acceptable.
```

---

# Summary

In this chapter, you learned:

- What UDP is
- How UDP works
- Connectionless communication
- UDP header structure
- Advantages and disadvantages
- Common UDP protocols
- Wireshark packet analysis
- Common display filters

UDP prioritizes speed and efficiency over reliability, making it the preferred protocol for latency-sensitive applications.

---

# Next Chapter

Continue with **10_TCP_Handshake.md** to explore how TCP establishes reliable connections using the Three-Way Handshake process before transmitting data.