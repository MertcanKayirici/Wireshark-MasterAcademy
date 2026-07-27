# Lab 09 — TCP Analysis

> Capture and analyze TCP communication to understand connection establishment, reliable data transfer, and connection termination.

---

# Overview

Transmission Control Protocol (TCP) is the most widely used transport-layer protocol on modern networks.

Unlike UDP, TCP provides reliable, ordered, and error-checked communication between hosts.

In this lab, you will capture TCP traffic, analyze the Three-Way Handshake, inspect sequence and acknowledgment numbers, examine TCP flags, and observe how TCP connections are terminated.

---

# Learning Objectives

After completing this lab, you will be able to:

- Capture TCP traffic.
- Identify the TCP Three-Way Handshake.
- Analyze TCP flags.
- Understand Sequence Numbers.
- Understand Acknowledgment Numbers.
- Inspect TCP Window Size.
- Observe TCP connection termination.

---

# Difficulty

⭐⭐☆☆☆ Intermediate

---

# Estimated Time

25–35 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Labs 01–08
- Internet connection

---

# Lab Environment

| Component | Value |
|----------|-------|
| Operating System | Windows / Linux / macOS |
| Tool | Wireshark |
| Protocol | TCP |
| Transport Layer | Layer 4 |

---

# Background

TCP establishes a reliable connection before transmitting data.

Connection establishment follows the Three-Way Handshake.

```text
Client

↓

SYN

↓

Server

↓

SYN ACK

↓

Client

↓

ACK

↓

Connection Established
```

Every byte transmitted is acknowledged to ensure reliable delivery.

---

# Step 1 — Start Wireshark

Launch Wireshark.

Select the active network interface.

Start packet capture.

---

# Step 2 — Generate TCP Traffic

Visit any website.

Examples:

- https://github.com
- https://example.com
- https://openai.com

Alternatively, establish an SSH connection if available.

---

# Step 3 — Stop Packet Capture

Stop packet capture after the connection has completed.

---

# Step 4 — Filter TCP Packets

Apply:

```text
tcp
```

Only TCP packets should remain.

---

# Step 5 — Identify the Three-Way Handshake

Locate the following packets:

```text
SYN

↓

SYN, ACK

↓

ACK
```

Observe the connection establishment sequence.

---

# Step 6 — Inspect TCP Flags

Expand:

```text
Transmission Control Protocol
```

Locate the Flags field.

Common flags include:

- SYN
- ACK
- FIN
- RST
- PSH
- URG

Questions:

- Which packet contains only the SYN flag?
- Which packet contains both SYN and ACK?
- Which packet completes the handshake?

---

# Step 7 — Inspect Sequence Numbers

Locate:

- Sequence Number
- Next Sequence Number

Observe how sequence numbers increase as data is transmitted.

Questions:

- Which packet starts the sequence?
- How does the sequence number change after data transfer?

---

# Step 8 — Inspect Acknowledgment Numbers

Locate:

```text
Acknowledgment Number
```

Observe how each acknowledgment confirms receipt of data from the other host.

---

# Step 9 — Inspect Window Size

Locate:

```text
Window Size Value
```

Observe the advertised receive window.

Questions:

- What is the initial window size?
- Does it change during communication?

---

# Step 10 — Observe Connection Termination

Locate packets containing:

```text
FIN

ACK
```

or

```text
RST
```

Typical graceful termination:

```text
Client

↓

FIN

↓

ACK

↓

Server

↓

FIN

↓

ACK
```

---

# Step 11 — Apply Additional Filters

SYN

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

SYN ACK

```text
tcp.flags.syn == 1 and tcp.flags.ack == 1
```

ACK

```text
tcp.flags.ack == 1
```

FIN

```text
tcp.flags.fin == 1
```

RST

```text
tcp.flags.reset == 1
```

Retransmissions

```text
tcp.analysis.retransmission
```

Duplicate ACK

```text
tcp.analysis.duplicate_ack
```

Out of Order

```text
tcp.analysis.out_of_order
```

---

# Step 12 — Follow the TCP Stream

Right-click any TCP packet.

Select:

```text
Follow

↓

TCP Stream
```

Observe the complete TCP conversation.

If HTTP is used, application data may also be visible.

---

# Step 13 — Save the Capture

Save the capture as:

```text
lab09_tcp_analysis.pcapng
```

---

# Troubleshooting

## No TCP Packets

Possible causes:

- Incorrect display filter.
- No active network traffic.
- Wrong network interface selected.

---

## No Three-Way Handshake

Possible causes:

- Capture started after the connection was established.
- Existing TCP session reused.

Restart the browser or reconnect to the service.

---

## Connection Reset

Possible causes:

- Server closed the connection.
- Firewall interference.
- Application error.

---

# Lab Checklist

Before continuing, ensure that:

- TCP packets were captured.
- Three-Way Handshake was identified.
- TCP flags were inspected.
- Sequence Numbers were analyzed.
- Acknowledgment Numbers were examined.
- Window Size was inspected.
- Connection termination was identified.
- Capture file was saved.

---

# Challenge

Capture two different TCP connections.

Compare:

- Initial Sequence Numbers.
- Window Sizes.
- Connection duration.
- Number of packets exchanged.

Which connection transferred more data?

---

# Bonus Challenge

Locate a retransmitted packet using:

```text
tcp.analysis.retransmission
```

If no retransmissions are present, explain why the connection completed successfully without packet loss.

---

# Key Takeaways

- TCP provides reliable, connection-oriented communication.
- Every TCP connection begins with a Three-Way Handshake.
- Sequence and acknowledgment numbers ensure reliable delivery.
- TCP flags control the state of the connection.
- Wireshark provides detailed visibility into every stage of TCP communication.

---

# Next Lab

➡ **Lab 10 — UDP Analysis**

In the next lab, you will analyze UDP communication, compare it with TCP, inspect connectionless packet delivery, and observe how protocols such as DNS and DHCP use UDP for efficient communication.