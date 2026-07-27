# TCP Header

Reference Guide

---

# Overview

The **Transmission Control Protocol (TCP)** is a connection-oriented transport layer protocol that provides reliable, ordered, and error-checked communication between applications.

Every TCP segment contains a header that manages connection establishment, reliability, sequencing, acknowledgments, flow control, and congestion control.

Understanding the TCP header is one of the most important skills when analyzing network traffic with Wireshark.

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand every TCP header field
- Analyze TCP communication
- Interpret sequence and acknowledgment numbers
- Understand TCP flow control
- Analyze TCP sessions in Wireshark
- Troubleshoot TCP communication problems

---

# TCP Segment Structure

```
+------------------+
| TCP Header       |
+------------------+
| Application Data |
+------------------+
```

---

# TCP Header Layout

```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Source Port    | Destination Port                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Sequence Number                                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Acknowledgment Number                                       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Data | Res | Flags | Window Size                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Checksum      | Urgent Pointer                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Options (Optional)                                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

---

# TCP Header Fields

| Field | Size | Description |
|--------|------|-------------|
| Source Port | 16 bits | Sender application |
| Destination Port | 16 bits | Receiver application |
| Sequence Number | 32 bits | Position of transmitted data |
| Acknowledgment Number | 32 bits | Next expected byte |
| Data Offset | 4 bits | Header length |
| Reserved | 3 bits | Reserved |
| Flags | 9 bits | Connection control |
| Window Size | 16 bits | Receive buffer size |
| Checksum | 16 bits | Error detection |
| Urgent Pointer | 16 bits | Urgent data indicator |
| Options | Variable | Additional TCP features |

---

# Source Port

Identifies the sending application.

Example:

```
54321
```

Usually an ephemeral (temporary) port chosen by the client.

---

# Destination Port

Identifies the receiving service.

Examples:

| Port | Service |
|------|----------|
| 80 | HTTP |
| 443 | HTTPS |
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS |
| 445 | SMB |

---

# Sequence Number

Every transmitted byte receives a sequence number.

```
Sequence = 1000
```

The next transmitted byte becomes:

```
1001
```

Sequence numbers allow TCP to:

- Detect lost packets
- Reorder packets
- Ensure reliable delivery

---

# Acknowledgment Number

Acknowledges successfully received data.

Example:

```
ACK = 5001
```

Meaning:

```
I have received everything up to byte 5000.
I expect byte 5001 next.
```

---

# Data Offset

Indicates where application data begins.

Minimum header size:

```
20 Bytes
```

Maximum header size:

```
60 Bytes
```

---

# TCP Flags

TCP flags control connection behavior.

| Flag | Purpose |
|------|----------|
| SYN | Open connection |
| ACK | Acknowledge data |
| FIN | Close connection |
| RST | Reset connection |
| PSH | Deliver immediately |
| URG | Urgent data |
| ECE | Congestion notification |
| CWR | Congestion response |

See **03_TCP_Flags.md** for a detailed explanation.

---

# Window Size

Indicates how much data the receiver is currently willing to accept.

Example:

```
Window = 65535 Bytes
```

A larger window generally allows higher throughput on fast networks.

---

# Checksum

Verifies TCP header and payload integrity.

If verification fails:

```
Packet Discarded
```

> **Note:** Checksum errors displayed in Wireshark are often caused by checksum offloading on the sender's network interface rather than actual network corruption.

---

# Urgent Pointer

Used together with the URG flag.

Indicates where urgent data ends.

Rarely used in modern applications.

---

# TCP Options

Optional fields provide additional capabilities.

Common options:

- MSS (Maximum Segment Size)
- Window Scale
- SACK Permitted
- Timestamps
- NOP (No Operation)

---

# Maximum Segment Size (MSS)

Defines the maximum TCP payload size.

Typical value:

```
1460 Bytes
```

Calculated as:

```
1500 (Ethernet MTU)

-

20 (IPv4 Header)

-

20 (TCP Header)

=

1460 Bytes
```

---

# Window Scaling

Allows TCP windows larger than 65,535 bytes.

Essential for:

- High-speed networks
- Long-distance connections
- Large file transfers

---

# Selective Acknowledgment (SACK)

Allows receivers to acknowledge only the missing portions of data.

Benefits:

- Faster recovery
- Less retransmission
- Improved performance

---

# TCP Connection Lifecycle

```
SYN

↓

SYN/ACK

↓

ACK

↓

Data Transfer

↓

FIN

↓

ACK

↓

Connection Closed
```

---

# TCP Encapsulation

```
Ethernet

↓

IPv4

↓

TCP

↓

HTTP
```

TCP transports application-layer protocols.

---

# TCP in Wireshark

Typical packet:

```
Frame

↓

Ethernet II

↓

IPv4

↓

Transmission Control Protocol

↓

HTTP
```

Expanding the TCP section displays every header field.

---

# Common Wireshark Fields

| Field | Description |
|--------|-------------|
| tcp.srcport | Source Port |
| tcp.dstport | Destination Port |
| tcp.port | Either Source or Destination Port |
| tcp.seq | Sequence Number |
| tcp.ack | Acknowledgment Number |
| tcp.window_size | Advertised Window |
| tcp.flags | TCP Flags |
| tcp.len | TCP Payload Length |
| tcp.checksum | TCP Checksum |

---

# Useful Display Filters

All TCP traffic

```text
tcp
```

Specific port

```text
tcp.port == 443
```

Source port

```text
tcp.srcport == 443
```

Destination port

```text
tcp.dstport == 80
```

Sequence number

```text
tcp.seq
```

Acknowledgment number

```text
tcp.ack
```

SYN packets

```text
tcp.flags.syn == 1
```

RST packets

```text
tcp.flags.reset == 1
```

Retransmissions

```text
tcp.analysis.retransmission
```

---

# Common Troubleshooting Scenarios

| Observation | Possible Cause |
|-------------|----------------|
| Repeated SYN packets | Server unavailable |
| Numerous Retransmissions | Packet loss |
| Zero Window | Receiver buffer full |
| Duplicate ACKs | Missing packet |
| Frequent RST packets | Closed service or firewall |
| Small Window Size | Slow receiver |

---

# Tips

✔ Follow the Sequence and ACK numbers together.

✔ Monitor Window Size during performance analysis.

✔ Check TCP Options when diagnosing throughput issues.

✔ Use **Follow TCP Stream** in Wireshark to reconstruct application conversations.

---

# Summary

The TCP header provides the mechanisms that make TCP reliable, including sequencing, acknowledgments, flow control, error detection, and connection management. Understanding each field allows analysts to troubleshoot communication problems, optimize performance, and investigate suspicious network activity.

---

# Next Reference

Continue with **10_UDP_Header.md** to examine the lightweight UDP header, compare it with TCP, and understand why UDP is widely used for DNS, VoIP, streaming, and real-time applications.