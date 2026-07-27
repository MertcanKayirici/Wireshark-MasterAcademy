# HTTP/2

OSI Layer 7 • Application Layer

---

# Overview

HTTP/2 is the second major version of the Hypertext Transfer Protocol.

Unlike HTTP/1.1, HTTP/2 introduces binary framing, multiplexing, header compression, and server push to significantly improve web performance.

Although applications continue using familiar HTTP methods such as GET and POST, the underlying communication mechanism is entirely different.

HTTP/2 operates over TCP and is almost always used together with TLS.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand why HTTP/2 was developed.
- Explain binary framing.
- Understand multiplexing.
- Explain HPACK header compression.
- Understand Server Push.
- Analyze HTTP/2 traffic in Wireshark.

---

# Why HTTP/2?

HTTP/1.1 suffers from several limitations.

Example:

```
Request 1

↓

Wait

↓

Response 1

↓

Request 2

↓

Wait

↓

Response 2
```

Multiple requests often block one another.

HTTP/2 removes many of these bottlenecks.

---

# HTTP/1.1 vs HTTP/2

| Feature | HTTP/1.1 | HTTP/2 |
|----------|----------|---------|
| Data Format | Text | Binary |
| Multiplexing | No | Yes |
| Header Compression | No | Yes |
| Server Push | No | Yes |
| Performance | Moderate | High |

---

# Binary Framing

Unlike HTTP/1.1, HTTP/2 does not send plain-text messages.

Instead, all communication is divided into binary frames.

```
HTTP Request

↓

Binary Frame

↓

Network

↓

Binary Frame

↓

HTTP Response
```

Binary framing improves parsing efficiency and reduces protocol overhead.

---

# Streams

A stream is a bidirectional communication channel within a single TCP connection.

```
TCP Connection

├── Stream 1
├── Stream 3
├── Stream 5
└── Stream 7
```

Each request-response pair uses its own stream.

---

# Multiplexing

HTTP/2 allows multiple streams to share a single TCP connection simultaneously.

```
One TCP Connection

↓

Request 1

↓

Request 2

↓

Request 3

↓

Request 4

↓

Responses arrive independently
```

This eliminates much of the head-of-line blocking found in HTTP/1.1.

---

# HTTP/2 Frame Types

Common frame types include:

| Frame | Purpose |
|---------|---------|
| DATA | Transfers application data |
| HEADERS | HTTP headers |
| SETTINGS | Connection settings |
| WINDOW_UPDATE | Flow control |
| PING | Connectivity check |
| PRIORITY | Stream priority |
| GOAWAY | Graceful connection shutdown |
| RST_STREAM | Terminates a stream |

---

# HPACK Header Compression

HTTP requests often contain repetitive headers.

Example:

```
User-Agent

Accept

Host

Cookie
```

Instead of sending identical headers repeatedly, HTTP/2 compresses them using HPACK.

Benefits include:

- Reduced bandwidth usage
- Faster communication
- Lower latency

---

# Server Push

HTTP/2 allows the server to proactively send resources before the client requests them.

Example:

```
Browser

↓

GET index.html

↓

Server

↓

index.html

style.css

script.js

logo.png
```

This reduces page load time.

---

# Flow Control

HTTP/2 includes flow control for each stream.

This prevents a sender from overwhelming the receiver.

Flow control is managed independently for every active stream.

---

# Stream Priority

Some resources are more important than others.

Example:

```
High Priority

↓

HTML

↓

CSS

↓

JavaScript

↓

Images
```

HTTP/2 allows streams to be prioritized for improved rendering performance.

---

# HTTP/2 in Wireshark

Typical protocol stack:

```
Ethernet II

↓

IPv4

↓

TCP

↓

TLS

↓

HTTP/2
```

Common fields include:

- Stream ID
- Frame Type
- Flags
- Length
- Headers
- Settings

---

# Common Wireshark Display Filters

Show all HTTP/2 traffic:

```text
http2
```

HEADERS frames:

```text
http2.type == 1
```

DATA frames:

```text
http2.type == 0
```

SETTINGS frames:

```text
http2.type == 4
```

GOAWAY frames:

```text
http2.type == 7
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Visit a website that supports HTTP/2.
4. Stop the capture.
5. Apply:

```text
http2
```

6. Observe:

- Stream IDs
- Frame Types
- SETTINGS Frames
- HEADERS Frames
- DATA Frames

Notice how multiple streams share the same TCP connection.

---

# Performance Advantages

HTTP/2 offers several improvements:

- Lower latency
- Fewer TCP connections
- Better bandwidth utilization
- Reduced protocol overhead
- Faster page loading
- Improved scalability

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| HTTP/2 Not Used | Server does not support HTTP/2 |
| Slow Performance | Packet loss or TCP congestion |
| Stream Reset | Application or server error |
| SETTINGS Errors | Protocol negotiation failure |
| Connection Closed | GOAWAY frame received |

---

# Summary

In this chapter, you learned:

- What HTTP/2 is
- Binary Framing
- Streams
- Multiplexing
- HPACK Header Compression
- Server Push
- Flow Control
- Stream Prioritization
- Wireshark packet analysis
- Common display filters

HTTP/2 significantly improves web performance by allowing multiple requests and responses to share a single TCP connection efficiently. Understanding HTTP/2 is essential for analyzing modern web traffic and diagnosing performance issues.

---

# Next Chapter

Continue with **18_HTTP3.md** to learn how HTTP/3 replaces TCP with QUIC over UDP, reducing latency and improving connection reliability.