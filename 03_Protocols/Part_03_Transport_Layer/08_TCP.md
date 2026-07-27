# TCP (Transmission Control Protocol)

OSI Layer 4 • Transport Layer

---

# Overview

Transmission Control Protocol (TCP) is a connection-oriented transport layer protocol designed to provide reliable, ordered, and error-checked delivery of data between applications.

Unlike UDP, TCP guarantees that data arrives completely, in the correct order, and without duplication.

Most Internet services—including web browsing, email, file transfers, and remote administration—depend on TCP.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand how TCP works.
- Explain connection-oriented communication.
- Read TCP headers.
- Analyze TCP sessions.
- Interpret TCP packets in Wireshark.
- Troubleshoot common TCP issues.

---

# Why TCP Matters

Applications often require reliable communication.

Imagine downloading a file:

```text
Server

↓

File

↓

Internet

↓

Your Computer
```

Missing or out-of-order packets would corrupt the file.

TCP prevents this by ensuring reliable delivery.

---

# TCP Characteristics

TCP provides:

- Reliable communication
- Connection-oriented sessions
- Error detection
- Ordered delivery
- Flow control
- Congestion control
- Retransmission of lost packets

---

# TCP Communication

Before data transfer begins:

```text
Client

↓

Connection Established

↓

Server
```

Only after the connection is established does data transmission begin.

---

# TCP Header Structure

```text
+-----------------------------+
| Source Port                 |
+-----------------------------+
| Destination Port            |
+-----------------------------+
| Sequence Number             |
+-----------------------------+
| Acknowledgment Number       |
+-----------------------------+
| Header Length               |
+-----------------------------+
| Flags                       |
+-----------------------------+
| Window Size                 |
+-----------------------------+
| Checksum                    |
+-----------------------------+
| Urgent Pointer              |
+-----------------------------+
| Options (Optional)          |
+-----------------------------+
| Payload                     |
+-----------------------------+
```

---

# Important Header Fields

| Field | Description |
|--------|-------------|
| Source Port | Sending application |
| Destination Port | Receiving application |
| Sequence Number | Packet ordering |
| Acknowledgment Number | Confirms received data |
| Flags | TCP control information |
| Window Size | Flow control |
| Checksum | Error detection |

---

# Port Numbers

TCP identifies applications using port numbers.

Examples:

| Port | Service |
|------|---------|
| 20 | FTP Data |
| 21 | FTP Control |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |

---

# Reliable Delivery

TCP confirms every successfully received segment.

```text
Sender

↓

Segment

↓

Receiver

↓

ACK

↓

Sender
```

If no acknowledgment is received, TCP retransmits the data.

---

# Sequence Numbers

Each transmitted byte is assigned a sequence number.

Example:

```text
Packet 1

Seq = 1000

↓

Packet 2

Seq = 1500

↓

Packet 3

Seq = 2000
```

Sequence numbers allow TCP to reorder packets correctly.

---

# Acknowledgment Numbers

The receiver acknowledges the next expected byte.

Example:

```text
Received:

1000–1499

↓

ACK = 1500
```

This tells the sender which data has been received successfully.

---

# Error Recovery

If a packet is lost:

```text
Packet 1

✓

Packet 2

Lost

Packet 3

Received
```

The receiver detects the missing sequence and requests retransmission.

---

# TCP in Wireshark

Typical protocol stack:

```text
Ethernet II

↓

IPv4

↓

TCP

↓

HTTP
```

Important fields include:

- Source Port
- Destination Port
- Sequence Number
- Acknowledgment Number
- Window Size
- Flags

---

# Common Wireshark Display Filters

Show all TCP traffic:

```text
tcp
```

Source port:

```text
tcp.srcport == 443
```

Destination port:

```text
tcp.dstport == 80
```

Specific TCP conversation:

```text
tcp.stream == 0
```

TCP Retransmissions:

```text
tcp.analysis.retransmission
```

Duplicate ACKs:

```text
tcp.analysis.duplicate_ack
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Visit a website.
4. Stop the capture.
5. Locate a TCP packet.
6. Expand the TCP header.
7. Identify:
   - Source Port
   - Destination Port
   - Sequence Number
   - Acknowledgment Number
   - Window Size
   - Flags

---

# Common Use Cases

TCP is used by:

- HTTP / HTTPS
- SSH
- FTP
- SMTP
- POP3
- IMAP
- Database Connections
- Remote Administration
- File Transfers

---

# Summary

In this chapter, you learned:

- What TCP is
- Why reliable communication is important
- TCP header structure
- Sequence Numbers
- Acknowledgment Numbers
- Port Numbers
- Reliable delivery
- Error recovery
- Wireshark analysis
- Common display filters

TCP is the backbone of reliable communication on the Internet. Understanding TCP is essential for packet analysis, troubleshooting, penetration testing, and network security.

---

# Next Chapter

Continue with **09_UDP.md** to learn how connectionless communication works and why UDP is preferred for real-time applications such as DNS, VoIP, video streaming, and online gaming.