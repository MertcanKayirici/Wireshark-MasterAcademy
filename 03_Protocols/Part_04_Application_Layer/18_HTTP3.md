# HTTP/3

OSI Layer 7 • Application Layer

---

# Overview

HTTP/3 is the latest major version of the Hypertext Transfer Protocol.

Unlike HTTP/1.1 and HTTP/2, which rely on TCP, HTTP/3 uses the **QUIC** protocol running over **UDP**.

By replacing TCP with QUIC, HTTP/3 provides:

- Faster connection establishment
- Reduced latency
- Improved packet loss recovery
- Better performance on unstable networks
- Connection migration between networks

HTTP/3 is designed to improve the speed, reliability, and efficiency of modern web applications.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand why HTTP/3 was introduced.
- Explain the relationship between HTTP/3 and QUIC.
- Compare HTTP/1.1, HTTP/2, and HTTP/3.
- Understand connection migration.
- Analyze HTTP/3 traffic using Wireshark.

---

# Why HTTP/3?

Although HTTP/2 solved many HTTP/1.1 limitations, it still relied on TCP.

TCP introduces problems such as:

- Head-of-Line (HOL) Blocking
- Slow connection establishment
- Packet retransmission delays

HTTP/3 eliminates these issues by replacing TCP with QUIC.

---

# Evolution of HTTP

```
HTTP/1.1

↓

TCP

↓

HTTP/2

↓

TCP

↓

HTTP/3

↓

QUIC

↓

UDP
```

---

# HTTP Versions Comparison

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
|----------|----------|---------|---------|
| Transport | TCP | TCP | QUIC (UDP) |
| Multiplexing | No | Yes | Yes |
| Header Compression | No | HPACK | QPACK |
| Encryption | Optional | Usually TLS | Mandatory TLS |
| Connection Setup | Slow | Faster | Fastest |

---

# What is QUIC?

QUIC (Quick UDP Internet Connections) is a modern transport protocol originally developed by Google and later standardized by the IETF.

QUIC combines features traditionally handled by:

- TCP
- TLS
- HTTP/2 Multiplexing

into a single protocol.

---

# QUIC Communication

```
Browser

↓

UDP

↓

QUIC

↓

HTTP/3

↓

Web Server
```

---

# Faster Connection Setup

HTTP/1.1:

```
TCP Handshake

↓

TLS Handshake

↓

HTTP Request
```

HTTP/3:

```
QUIC Handshake

↓

Encrypted Communication
```

Fewer round trips mean lower latency.

---

# Multiplexing Without TCP Blocking

HTTP/2 multiplexes streams over TCP.

If one TCP packet is lost:

```
Packet Lost

↓

Entire Connection Waits
```

With QUIC:

```
Packet Lost

↓

Only Affected Stream Waits

↓

Other Streams Continue
```

This significantly improves performance.

---

# Connection Migration

One of QUIC's unique features is connection migration.

Example:

```
Wi-Fi

↓

Mobile Network

↓

Same Connection Continues
```

The user does not need to reconnect when switching networks.

---

# QPACK Header Compression

HTTP/3 replaces HPACK with **QPACK**.

Benefits include:

- Efficient compression
- Reduced latency
- Improved multiplexing
- Better performance over QUIC

---

# Built-in Encryption

Unlike HTTP, encryption is mandatory in HTTP/3.

Every HTTP/3 connection uses TLS 1.3 integrated into QUIC.

```
HTTP

↓

QUIC

↓

TLS 1.3

↓

Encrypted Communication
```

---

# HTTP/3 in Wireshark

Typical protocol stack:

```
Ethernet II

↓

IPv4

↓

UDP

↓

QUIC

↓

HTTP/3
```

Important fields include:

- QUIC Version
- Connection ID
- Stream ID
- Packet Number
- Frame Type
- Stream Data

---

# Common Wireshark Display Filters

Show HTTP/3 traffic:

```text
http3
```

Show QUIC traffic:

```text
quic
```

Show UDP Port 443:

```text
udp.port == 443
```

Client Initial Packets:

```text
quic.packet_type == 0
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Visit a website that supports HTTP/3.
4. Stop the capture.
5. Apply:

```text
quic
```

6. Observe:

- Initial Handshake
- QUIC Connection ID
- Stream IDs
- UDP Port 443
- Encrypted Application Data

---

# Performance Benefits

HTTP/3 provides:

- Lower latency
- Faster page loads
- Improved mobile performance
- Better packet loss recovery
- Reduced connection setup time
- Seamless network switching

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| HTTP/3 Not Used | Server does not support HTTP/3 |
| QUIC Blocked | Firewall blocking UDP 443 |
| Connection Falls Back | Browser switches to HTTP/2 |
| Packet Loss | Network congestion |
| Handshake Failure | TLS or QUIC negotiation failure |

---

# Summary

In this chapter, you learned:

- What HTTP/3 is
- Why HTTP/3 was developed
- QUIC fundamentals
- HTTP version comparisons
- Connection migration
- QPACK
- Built-in TLS
- Wireshark analysis
- Common display filters

HTTP/3 is the next generation of web communication. By replacing TCP with QUIC, it delivers faster, more resilient, and more efficient communication, particularly on mobile and high-latency networks.

---

# Next Chapter

Continue with **19_FTP.md** to learn how the File Transfer Protocol works, including active/passive modes, authentication, data channels, and Wireshark packet analysis.