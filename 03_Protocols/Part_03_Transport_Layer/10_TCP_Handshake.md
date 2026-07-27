# TCP Three-Way Handshake

OSI Layer 4 • Transport Layer

---

# Overview

Before two devices can exchange data using TCP, they must first establish a reliable connection.

This process is known as the **TCP Three-Way Handshake**.

During the handshake, both devices synchronize their sequence numbers, confirm that they can communicate with each other, and prepare the connection for reliable data transfer.

Every HTTP, HTTPS, SSH, FTP, SMTP, and many other TCP-based communications begin with this process.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand why the Three-Way Handshake is necessary.
- Explain each handshake step.
- Interpret sequence and acknowledgment numbers.
- Analyze TCP handshakes in Wireshark.
- Identify common handshake failures.

---

# Why a Handshake?

Imagine making a phone call.

Before having a conversation:

```text
You

↓

Call

↓

Friend

↓

Answers

↓

Conversation Begins
```

TCP works in a similar way.

Before exchanging data, both sides must agree to communicate.

---

# The Three Steps

```text
Client                Server

SYN   ------------->

      <------------- SYN + ACK

ACK   ------------->

Connection Established
```

After these three packets, both devices are ready to exchange application data.

---

# Step 1 — SYN

The client initiates the connection.

```text
Client

↓

SYN

↓

Server
```

Purpose:

- Request a new connection
- Synchronize sequence numbers
- Inform the server that communication is requested

Typical TCP Flags:

```text
SYN
```

---

# Step 2 — SYN-ACK

The server responds.

```text
Server

↓

SYN + ACK

↓

Client
```

Purpose:

- Accept the connection request
- Send its own initial sequence number
- Acknowledge the client's SYN

TCP Flags:

```text
SYN

ACK
```

---

# Step 3 — ACK

The client confirms receipt.

```text
Client

↓

ACK

↓

Server
```

Purpose:

- Confirm synchronization
- Finalize connection establishment

After this packet, the TCP session is established.

---

# Complete Flow

```text
Client                     Server

SYN  --------------------->

      <------------------- SYN + ACK

ACK  --------------------->

============================

Connection Established

============================

Data Transfer Begins
```

---

# Sequence Numbers

Each side begins with an Initial Sequence Number (ISN).

Example:

```text
Client

Seq = 1000

↓

Server

Seq = 5000
```

These values help maintain packet ordering throughout the session.

---

# Acknowledgment Numbers

Acknowledgments confirm successful reception.

Example:

```text
Client

Seq = 1000

↓

Server

ACK = 1001
```

The acknowledgment number indicates the next expected sequence number.

---

# Why Three Steps?

Three packets ensure:

- Both hosts are reachable.
- Both hosts agree to communicate.
- Initial sequence numbers are synchronized.
- Reliable communication can begin.

Without this process, TCP could not guarantee reliable delivery.

---

# Handshake in Wireshark

Typical packet sequence:

```text
No.    Protocol    Info

1      TCP         SYN

2      TCP         SYN, ACK

3      TCP         ACK
```

Expand the TCP header to inspect:

- Sequence Number
- Acknowledgment Number
- Window Size
- TCP Flags

---

# Common Wireshark Display Filters

Show all TCP packets:

```text
tcp
```

SYN packets:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

SYN-ACK packets:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

ACK packets:

```text
tcp.flags.ack == 1
```

View a specific TCP session:

```text
tcp.stream == 0
```

---

# Common Problems

Handshake failures may occur because of:

- Firewall blocking traffic
- Closed destination port
- Packet loss
- High network latency
- Incorrect routing
- Server not listening
- TCP Reset (RST)

These problems often prevent a TCP connection from being established.

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Visit a website.
4. Stop the capture.
5. Locate the beginning of a TCP session.
6. Identify:
   - SYN
   - SYN-ACK
   - ACK
7. Expand each TCP header and compare:
   - Sequence Numbers
   - Acknowledgment Numbers
   - Window Sizes

---

# Summary

In this chapter, you learned:

- Why TCP requires a handshake
- The Three-Way Handshake process
- SYN packets
- SYN-ACK packets
- ACK packets
- Sequence Numbers
- Acknowledgment Numbers
- Wireshark analysis
- Common display filters
- Common handshake failures

The Three-Way Handshake is one of the most fundamental concepts in networking. Understanding this process is essential for analyzing TCP communications, diagnosing connectivity issues, and performing network troubleshooting.

---

# Next Chapter

Continue with **11_TCP_Flags.md** to learn how TCP flags control connection establishment, data transfer, and connection termination.