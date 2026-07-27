# TCP Flags

OSI Layer 4 • Transport Layer

---

# Overview

TCP Flags are control bits found in the TCP header that manage the lifecycle of a TCP connection.

They indicate whether a connection should be established, acknowledged, terminated, reset, or whether urgent data is being transmitted.

Every TCP packet contains one or more flags that describe its purpose.

Understanding TCP flags is essential for interpreting TCP sessions in Wireshark.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of TCP Flags.
- Identify each TCP Flag.
- Explain how flags control TCP communication.
- Analyze TCP flags in Wireshark.
- Troubleshoot TCP connections using flags.

---

# Why TCP Flags Matter

Unlike UDP, TCP manages a complete communication session.

Flags allow devices to:

- Start a connection
- Confirm received data
- Exchange application data
- Terminate a connection
- Reset failed sessions
- Prioritize urgent data

Without TCP flags, reliable communication would not be possible.

---

# TCP Flags Overview

| Flag | Full Name | Purpose |
|------|-----------|---------|
| SYN | Synchronize | Start a connection |
| ACK | Acknowledgment | Confirm received data |
| FIN | Finish | Gracefully close a connection |
| RST | Reset | Immediately terminate a connection |
| PSH | Push | Deliver data immediately |
| URG | Urgent | Indicates urgent data |
| ECE | ECN Echo | Congestion notification |
| CWR | Congestion Window Reduced | Confirms congestion handling |

---

# SYN Flag

The SYN flag is used to initiate a TCP connection.

Example:

```text
Client

↓

SYN

↓

Server
```

Characteristics:

- Begins the Three-Way Handshake
- Synchronizes sequence numbers
- Requests a new TCP session

---

# ACK Flag

The ACK flag confirms that data has been received successfully.

Example:

```text
Sender

↓

Data

↓

Receiver

↓

ACK
```

Almost every TCP packet after the handshake includes the ACK flag.

---

# FIN Flag

FIN is used to close a TCP connection gracefully.

Example:

```text
Client

↓

FIN

↓

Server

↓

ACK

↓

FIN

↓

ACK
```

This process is commonly known as the **Four-Way Handshake**.

---

# RST Flag

RST immediately terminates a TCP connection.

Common reasons include:

- Closed destination port
- Invalid connection state
- Firewall rejection
- Unexpected packets

Example:

```text
Client

↓

RST

↓

Connection Closed
```

---

# PSH Flag

The PSH (Push) flag instructs the receiver to deliver data to the application immediately rather than waiting for additional packets.

Common use cases:

- Interactive applications
- SSH
- Telnet
- Remote shells

---

# URG Flag

URG indicates that urgent data exists in the packet.

Although still part of the TCP standard, URG is rarely used in modern applications.

---

# ECE Flag

ECE (ECN Echo) is used with Explicit Congestion Notification (ECN).

Purpose:

- Notify the sender of network congestion
- Reduce packet loss without relying solely on retransmissions

---

# CWR Flag

CWR (Congestion Window Reduced) acknowledges that the sender has responded to congestion by reducing its transmission rate.

Together, ECE and CWR support efficient congestion management.

---

# Common Flag Combinations

### SYN

```text
SYN
```

Start connection.

---

### SYN + ACK

```text
SYN

ACK
```

Server accepts the connection request.

---

### ACK

```text
ACK
```

Acknowledges received data.

---

### FIN + ACK

```text
FIN

ACK
```

Gracefully closes a connection.

---

### RST + ACK

```text
RST

ACK
```

Immediately terminates the connection.

---

### PSH + ACK

```text
PSH

ACK
```

Deliver application data immediately.

---

# TCP Flags in Wireshark

Typical packet:

```text
Transmission Control Protocol

Flags:

SYN

ACK
```

Wireshark highlights active flags for every TCP packet.

---

# Common Wireshark Display Filters

Show SYN packets:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Show SYN-ACK packets:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

Show FIN packets:

```text
tcp.flags.fin == 1
```

Show RST packets:

```text
tcp.flags.reset == 1
```

Show PSH packets:

```text
tcp.flags.push == 1
```

Show ACK packets:

```text
tcp.flags.ack == 1
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Visit several websites.
4. Stop the capture.
5. Locate a TCP session.
6. Identify:
   - SYN
   - SYN-ACK
   - ACK
   - PSH
   - FIN
7. Observe when each flag appears during the communication.

---

# Common Troubleshooting Scenarios

| Flag | Possible Meaning |
|------|------------------|
| SYN only | Connection attempt |
| SYN + ACK | Server accepted connection |
| Multiple SYN | Possible packet loss or server unreachable |
| RST | Connection refused or reset |
| FIN | Normal session termination |
| PSH | Immediate application data delivery |

---

# Summary

In this chapter, you learned:

- What TCP Flags are
- The purpose of each TCP Flag
- Common flag combinations
- Connection establishment
- Connection termination
- Congestion notification
- Wireshark packet analysis
- Common display filters

TCP Flags are fundamental to understanding how TCP sessions are established, maintained, and terminated. Recognizing these flags is essential for effective network troubleshooting and packet analysis.

---

# Next Chapter

Continue with **12_TCP_Flow.md** to learn how TCP manages reliable data transfer using flow control, sliding windows, acknowledgments, retransmissions, and congestion control.