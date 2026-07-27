# UDP Header

Reference Guide

---

# Overview

The **User Datagram Protocol (UDP)** is a lightweight, connectionless transport layer protocol designed for fast and efficient communication.

Unlike TCP, UDP does not establish a connection, acknowledge received packets, retransmit lost data, or guarantee delivery. Instead, it prioritizes **speed and low latency**, making it ideal for real-time applications.

Understanding the UDP header is essential for analyzing protocols such as DNS, DHCP, VoIP, streaming services, online gaming, and QUIC.

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand every UDP header field
- Compare UDP with TCP
- Analyze UDP packets in Wireshark
- Identify common UDP-based protocols
- Troubleshoot UDP communication

---

# UDP Datagram Structure

```
+------------------+
| UDP Header       |
+------------------+
| Application Data |
+------------------+
```

---

# UDP Header Layout

```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Source Port    | Destination Port                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Length         | Checksum                                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

---

# UDP Header Fields

| Field | Size | Description |
|--------|------|-------------|
| Source Port | 16 bits | Sending application |
| Destination Port | 16 bits | Receiving application |
| Length | 16 bits | Total UDP datagram length |
| Checksum | 16 bits | Error detection |

---

# Header Size

The UDP header has a fixed size of:

```
8 Bytes
```

Unlike TCP, UDP has no optional header fields.

---

# Source Port

Identifies the sending application.

Example:

```
53124
```

Usually an ephemeral port assigned by the operating system.

---

# Destination Port

Identifies the target service.

Examples:

| Port | Service |
|------|----------|
| 53 | DNS |
| 67 | DHCP Server |
| 68 | DHCP Client |
| 69 | TFTP |
| 123 | NTP |
| 161 | SNMP |
| 443 | QUIC |
| 514 | Syslog |

---

# Length

Specifies the total length of the UDP datagram.

Includes:

- UDP Header
- Application Data

Minimum value:

```
8 Bytes
```

---

# Checksum

Used to detect transmission errors.

The checksum is calculated over:

- UDP Header
- UDP Payload
- Pseudo Header

For IPv6, the checksum is mandatory.

---

# UDP Communication

Unlike TCP, UDP sends packets immediately.

```
Client

↓

UDP Packet

↓

Server
```

No:

- Handshake
- ACK
- Retransmission
- Connection setup

---

# UDP Characteristics

| Feature | UDP |
|----------|-----|
| Connection | No |
| Reliable Delivery | No |
| Packet Ordering | No |
| Retransmission | No |
| Low Latency | Yes |
| Small Header | Yes |

---

# UDP vs TCP

| Feature | UDP | TCP |
|----------|-----|-----|
| Header Size | 8 Bytes | 20–60 Bytes |
| Connection | Connectionless | Connection-Oriented |
| Reliability | No | Yes |
| Speed | Faster | Slower |
| Ordering | No | Yes |
| Flow Control | No | Yes |
| Congestion Control | No | Yes |

---

# Common UDP Protocols

| Protocol | Port |
|-----------|------|
| DNS | 53 |
| DHCP | 67 / 68 |
| TFTP | 69 |
| NTP | 123 |
| SNMP | 161 |
| Syslog | 514 |
| RIP | 520 |
| QUIC | 443 |

---

# Encapsulation

```
Ethernet

↓

IPv4

↓

UDP

↓

DNS
```

Another example:

```
Ethernet

↓

IPv4

↓

UDP

↓

DHCP
```

---

# UDP in Wireshark

Typical packet:

```
Frame

↓

Ethernet II

↓

IPv4

↓

User Datagram Protocol

↓

DNS
```

Selecting the UDP section reveals all header fields.

---

# Common Wireshark Fields

| Field | Description |
|--------|-------------|
| udp.srcport | Source Port |
| udp.dstport | Destination Port |
| udp.port | Source or Destination Port |
| udp.length | Datagram Length |
| udp.checksum | UDP Checksum |

---

# Useful Display Filters

All UDP traffic

```text
udp
```

Specific UDP port

```text
udp.port == 53
```

Source port

```text
udp.srcport == 53
```

Destination port

```text
udp.dstport == 53
```

DNS traffic

```text
udp.port == 53
```

DHCP traffic

```text
udp.port == 67 or udp.port == 68
```

NTP traffic

```text
udp.port == 123
```

SNMP traffic

```text
udp.port == 161
```

QUIC traffic

```text
udp.port == 443
```

---

# Advantages

- Very low overhead
- Fast transmission
- Minimal latency
- Suitable for real-time applications
- Simple implementation

---

# Limitations

- No guaranteed delivery
- No packet ordering
- No congestion control
- No retransmission
- No built-in flow control

Applications requiring reliability must implement it themselves if needed.

---

# Common Troubleshooting Scenarios

| Observation | Possible Cause |
|-------------|----------------|
| Missing DNS responses | DNS server unavailable |
| Packet loss | Network congestion |
| Choppy VoIP | High latency or packet loss |
| Incorrect destination port | Service configuration issue |
| Invalid checksum | Checksum offloading or packet corruption |

---

# Tips

✔ UDP packet loss is not automatically recovered.

✔ High packet loss directly affects real-time applications.

✔ Always inspect the application protocol when troubleshooting UDP traffic.

✔ Compare request and response packets to verify successful communication.

---

# Summary

The UDP header is intentionally small and simple, providing fast, connectionless communication with minimal overhead. While it sacrifices reliability, its speed makes it the preferred transport protocol for many real-time and latency-sensitive applications.

---

# Next Reference

Continue with **11_ICMP_Header.md** to learn how ICMP messages support diagnostics, error reporting, and network troubleshooting using tools such as **ping** and **traceroute**.