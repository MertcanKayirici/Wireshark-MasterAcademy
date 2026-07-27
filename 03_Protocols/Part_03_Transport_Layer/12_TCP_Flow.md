# TCP Flow Control

OSI Layer 4 • Transport Layer

---

# Overview

TCP Flow Control is a mechanism that prevents a sender from transmitting data faster than the receiver can process it.

Without flow control, a fast sender could overwhelm a slower receiver, resulting in packet loss, retransmissions, and poor network performance.

TCP solves this problem using the **Sliding Window** mechanism, allowing the sender to transmit only the amount of data the receiver is prepared to accept.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand TCP Flow Control.
- Explain the Sliding Window mechanism.
- Interpret Window Size values.
- Understand retransmissions.
- Explain congestion control.
- Analyze TCP flow using Wireshark.

---

# Why Flow Control Matters

Consider the following scenario:

```text
Fast Server

↓

1 Gbps

↓

Slow Client

↓

100 Mbps
```

If the server transmits data continuously at full speed, the client cannot process it quickly enough.

TCP Flow Control ensures that transmission matches the receiver's capacity.

---

# Sliding Window Concept

The Sliding Window determines how much unacknowledged data may be in transit.

Example:

```text
Sender

[Packet 1]
[Packet 2]
[Packet 3]
[Packet 4]

↓

Receiver

ACK

↓

Window Slides Forward
```

As acknowledgments arrive, the sender is allowed to transmit additional data.

---

# Window Size

The receiver advertises the amount of available buffer space.

Example:

```text
Window Size

65535 Bytes
```

This tells the sender how much data may be transmitted before another acknowledgment is required.

---

# Flow Control Process

```text
Sender

↓

Data

↓

Receiver

↓

ACK

↓

Updated Window

↓

More Data
```

The window is continuously adjusted throughout the connection.

---

# Sliding Window Example

```text
Window

|----1----|
|----2----|
|----3----|
|----4----|

↓

ACK

↓

Window Slides

|----5----|
|----6----|
|----7----|
|----8----|
```

Only packets inside the current window may be transmitted.

---

# Window Scaling

Modern high-speed networks often require windows larger than 65,535 bytes.

TCP Window Scaling extends the available window size.

Example:

```text
Original Window

65535 Bytes

↓

Scaling Factor

×

8

↓

Effective Window

524280 Bytes
```

Window Scaling is negotiated during the TCP Three-Way Handshake.

---

# Zero Window

A receiver may temporarily advertise a window size of zero.

Example:

```text
Receiver

Window = 0

↓

Sender

Stops Sending
```

This indicates that the receiver's buffer is full.

Once buffer space becomes available, communication resumes.

---

# Window Update

When buffer space becomes available again:

```text
Receiver

Window Update

↓

Sender

Resume Transmission
```

Transmission continues without establishing a new connection.

---

# Retransmissions

If acknowledgments are not received within the expected time, TCP assumes that data has been lost.

```text
Packet 1

✓

Packet 2

Lost

↓

Timeout

↓

Retransmit Packet 2
```

Retransmissions improve reliability but increase network latency and bandwidth usage.

---

# Duplicate ACK

If the receiver detects a missing packet, it repeatedly acknowledges the last correctly received byte.

Example:

```text
ACK 5000

ACK 5000

ACK 5000
```

Multiple duplicate acknowledgments may trigger a **Fast Retransmit**, allowing the sender to retransmit the missing packet before the timeout expires.

---

# Congestion Control

Flow Control protects the receiver.

Congestion Control protects the network.

TCP dynamically adjusts its transmission rate based on network conditions.

Common congestion algorithms include:

- Slow Start
- Congestion Avoidance
- Fast Retransmit
- Fast Recovery

---

# Slow Start

A new TCP connection begins cautiously.

```text
1 Packet

↓

2 Packets

↓

4 Packets

↓

8 Packets

↓

16 Packets
```

The transmission rate increases gradually until congestion is detected.

---

# Fast Retransmit

Instead of waiting for a timeout:

```text
Duplicate ACK

×

3

↓

Immediate Retransmission
```

This reduces recovery time significantly.

---

# TCP Flow in Wireshark

Useful TCP analysis fields include:

- Window Size
- Calculated Window Size
- Window Scaling
- Retransmissions
- Duplicate ACKs
- Round Trip Time (RTT)

---

# Common Wireshark Display Filters

Show TCP analysis messages:

```text
tcp.analysis
```

Retransmissions:

```text
tcp.analysis.retransmission
```

Fast Retransmissions:

```text
tcp.analysis.fast_retransmission
```

Duplicate ACKs:

```text
tcp.analysis.duplicate_ack
```

Zero Window:

```text
tcp.analysis.zero_window
```

Window Updates:

```text
tcp.analysis.window_update
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing traffic.
3. Download a large file.
4. Stop the capture.
5. Follow a TCP stream.
6. Observe:
   - Window Size
   - ACK Numbers
   - Retransmissions
   - Duplicate ACKs
   - TCP Analysis messages

---

# Common Troubleshooting Scenarios

| Symptom | Possible Cause |
|---------|----------------|
| Frequent Retransmissions | Packet loss |
| Duplicate ACKs | Missing packets |
| Zero Window | Receiver overloaded |
| Small Window Size | Limited receive buffer |
| High RTT | Network latency |
| Slow Throughput | Congestion or packet loss |

---

# Summary

In this chapter, you learned:

- What TCP Flow Control is
- Sliding Window
- Window Size
- Window Scaling
- Zero Window
- Window Updates
- Retransmissions
- Duplicate ACKs
- Congestion Control
- Slow Start
- Fast Retransmit
- Wireshark analysis
- Common display filters

TCP Flow Control is one of the key mechanisms that enables reliable and efficient communication across modern networks. Understanding how TCP manages data flow is essential for diagnosing performance issues, packet loss, and congestion in real-world environments.

---

# Next Step

You have now completed the **Transport Layer** section.

Continue to **Part_04_Application_Layer** to explore application protocols such as **DNS, DHCP, HTTP, HTTPS/TLS, HTTP/2, HTTP/3, FTP, SSH, SMTP, POP3, IMAP, SMB, Kerberos, LDAP, and RDP**, and learn how they appear in real packet captures.