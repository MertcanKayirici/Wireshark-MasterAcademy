# TCP Flags

Reference Guide

---

# Overview

TCP Flags are control bits located in the TCP header that define the state and behavior of a TCP connection.

Every TCP packet contains a set of flags that instruct the receiving device how to process the packet.

Understanding TCP Flags is essential for:

- Packet Analysis
- Network Troubleshooting
- Wireshark Analysis
- Digital Forensics
- Penetration Testing
- Incident Response

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand every TCP flag
- Identify TCP connection stages
- Analyze TCP handshakes
- Recognize abnormal TCP behavior
- Detect network attacks using TCP flags

---

# TCP Header

```
+---------------------------------------+
| Source Port        Destination Port   |
+---------------------------------------+
| Sequence Number                      |
+---------------------------------------+
| Acknowledgment Number                |
+---------------------------------------+
| Data Offset | Flags | Window Size    |
+---------------------------------------+
```

The TCP Flags field consists of individual control bits.

---

# TCP Flags

| Flag | Name | Purpose |
|------|------|----------|
| SYN | Synchronize | Start a connection |
| ACK | Acknowledgment | Confirm received data |
| FIN | Finish | Gracefully close a connection |
| RST | Reset | Immediately terminate a connection |
| PSH | Push | Deliver data immediately |
| URG | Urgent | Urgent data present |
| ECE | ECN Echo | Congestion notification |
| CWR | Congestion Window Reduced | Respond to congestion |

---

# SYN

Purpose:

Start a new TCP connection.

Example:

```
Client

↓

SYN

↓

Server
```

Wireshark Filter

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

---

# ACK

Purpose:

Acknowledges received packets.

```
Client

↓

ACK

↓

Server
```

Every established TCP connection uses ACK packets continuously.

Wireshark Filter

```text
tcp.flags.ack == 1
```

---

# FIN

Purpose:

Gracefully closes an existing TCP connection.

```
Client

↓

FIN

↓

Server
```

The peer responds with ACK before completing the termination process.

Wireshark Filter

```text
tcp.flags.fin == 1
```

---

# RST

Purpose:

Immediately terminates a TCP connection.

Common reasons:

- Closed Port
- Connection Error
- Firewall
- Application Crash

```
RST

↓

Connection Closed Immediately
```

Wireshark Filter

```text
tcp.flags.reset == 1
```

---

# PSH

Purpose:

Requests immediate delivery of buffered data to the application.

Commonly seen during:

- Interactive SSH sessions
- Telnet
- HTTP requests
- API communication

Wireshark Filter

```text
tcp.flags.push == 1
```

---

# URG

Purpose:

Indicates urgent data.

Historically used by protocols such as Telnet.

Rarely observed in modern networks.

Wireshark Filter

```text
tcp.flags.urg == 1
```

---

# ECE

Purpose:

Indicates network congestion using Explicit Congestion Notification (ECN).

Instead of dropping packets, devices notify each other about congestion.

Wireshark Filter

```text
tcp.flags.ece == 1
```

---

# CWR

Purpose:

Sent after receiving an ECE notification.

Indicates that the sender has reduced its transmission rate.

Wireshark Filter

```text
tcp.flags.cwr == 1
```

---

# Three-Way Handshake

TCP connections begin with a three-step handshake.

```
Client                      Server

SYN ----------------------->

          <--------------- SYN, ACK

ACK ----------------------->
```

Sequence:

1. SYN
2. SYN/ACK
3. ACK

Connection Established

---

# Connection Termination

TCP normally closes connections gracefully.

```
Client                      Server

FIN ----------------------->

          <--------------- ACK

          <--------------- FIN

ACK ----------------------->
```

---

# Common Flag Combinations

| Combination | Meaning |
|-------------|---------|
| SYN | Connection Request |
| SYN + ACK | Connection Accepted |
| ACK | Acknowledgment |
| FIN + ACK | Graceful Close |
| PSH + ACK | Immediate Data Delivery |
| RST + ACK | Connection Reset |

---

# TCP Connection States

```
LISTEN

↓

SYN_SENT

↓

SYN_RECEIVED

↓

ESTABLISHED

↓

FIN_WAIT

↓

TIME_WAIT

↓

CLOSED
```

---

# TCP Flags in Wireshark

Display only SYN packets:

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

Display SYN/ACK:

```text
tcp.flags.syn == 1 and tcp.flags.ack == 1
```

Display FIN packets:

```text
tcp.flags.fin == 1
```

Display RST packets:

```text
tcp.flags.reset == 1
```

Display PSH packets:

```text
tcp.flags.push == 1
```

Display URG packets:

```text
tcp.flags.urg == 1
```

Display ECE packets:

```text
tcp.flags.ece == 1
```

Display CWR packets:

```text
tcp.flags.cwr == 1
```

---

# Detecting Common Network Events

| Event | Typical Flags |
|--------|---------------|
| New Connection | SYN |
| Successful Handshake | SYN → SYN/ACK → ACK |
| Data Transfer | ACK, PSH |
| Graceful Disconnect | FIN, ACK |
| Connection Reset | RST |
| Congestion Notification | ECE, CWR |

---

# TCP Flag Usage in Cybersecurity

Analysts often examine TCP flags to detect:

- SYN Flood Attacks
- Port Scanning
- Connection Resets
- Network Congestion
- Unexpected Session Termination
- Firewall Filtering
- Service Availability

---

# Common Troubleshooting Scenarios

| Observation | Possible Cause |
|-------------|----------------|
| Many SYN packets, no SYN/ACK | Host unavailable or firewall |
| Numerous RST packets | Closed port or application error |
| Frequent Retransmissions | Packet loss |
| Continuous FIN packets | Normal connection termination |
| Repeated SYN attempts | Network timeout or scanning activity |

---

# Quick Reference Table

| Flag | Purpose | Common Usage |
|------|----------|--------------|
| SYN | Open Connection | Three-Way Handshake |
| ACK | Acknowledge Data | Every TCP Session |
| FIN | Close Connection | Graceful Shutdown |
| RST | Abort Connection | Errors / Closed Ports |
| PSH | Deliver Immediately | Interactive Traffic |
| URG | Urgent Data | Legacy Applications |
| ECE | Congestion Notification | ECN |
| CWR | Congestion Response | ECN |

---

# Summary

TCP Flags control every stage of a TCP connection, from establishment to termination. Recognizing their meaning allows analysts to troubleshoot network issues, understand protocol behavior, detect malicious activity, and interpret packet captures more effectively.

---

# Next Reference

Continue with **04_Common_Ports.md** to explore the most frequently used TCP and UDP ports, associated services, and their importance in packet analysis and cybersecurity.