# ICMP Header

Reference Guide

---

# Overview

The **Internet Control Message Protocol (ICMP)** is a network layer protocol used for diagnostics, error reporting, and operational communication between network devices.

Unlike TCP and UDP, ICMP is **not used to transport application data**. Instead, it helps devices report network conditions and troubleshoot connectivity issues.

ICMP powers many familiar networking tools, including:

- ping
- traceroute / tracert
- Path MTU Discovery
- Network diagnostics

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand the purpose of ICMP
- Identify ICMP message types
- Analyze ICMP packets in Wireshark
- Troubleshoot connectivity problems
- Interpret ping and traceroute traffic

---

# ICMP Packet Structure

```
+------------------+
| ICMP Header      |
+------------------+
| ICMP Data        |
+------------------+
```

---

# ICMP Header Layout

```
0                   1                   2                   3
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|     Type      |     Code      |        Checksum               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                Rest of Header (Type Specific)                 |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     Optional Data                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

---

# ICMP Header Fields

| Field | Size | Description |
|--------|------|-------------|
| Type | 8 bits | Message type |
| Code | 8 bits | Additional information |
| Checksum | 16 bits | Error detection |
| Rest of Header | Variable | Depends on Type |
| Data | Variable | Optional payload |

---

# ICMP Message Types

| Type | Description |
|------|-------------|
| 0 | Echo Reply |
| 3 | Destination Unreachable |
| 5 | Redirect |
| 8 | Echo Request |
| 9 | Router Advertisement |
| 10 | Router Solicitation |
| 11 | Time Exceeded |
| 12 | Parameter Problem |
| 13 | Timestamp Request |
| 14 | Timestamp Reply |

---

# Echo Request

Used by:

```
ping
```

Example

```
Host A

↓

Echo Request

↓

Host B
```

Type

```
8
```

---

# Echo Reply

Response to an Echo Request.

```
Host A

←

Echo Reply

←

Host B
```

Type

```
0
```

---

# Destination Unreachable

Generated when a destination cannot be reached.

Common reasons:

- Network unreachable
- Host unreachable
- Port unreachable
- Communication administratively prohibited

Type

```
3
```

---

# Time Exceeded

Occurs when:

```
TTL = 0
```

Routers discard the packet and send an ICMP Time Exceeded message.

Used by:

```
traceroute
```

Type

```
11
```

---

# Redirect

A router informs a host that a better route exists.

Type

```
5
```

Modern networks rarely rely on ICMP Redirect because routing is usually handled dynamically.

---

# Parameter Problem

Generated when an invalid IPv4 header is detected.

Type

```
12
```

---

# ICMP Encapsulation

```
Ethernet

↓

IPv4

↓

ICMP
```

ICMP is carried directly inside an IP packet.

---

# ICMP in Wireshark

Typical packet:

```
Frame

↓

Ethernet II

↓

IPv4

↓

Internet Control Message Protocol
```

---

# Common Wireshark Fields

| Field | Description |
|--------|-------------|
| icmp.type | ICMP Type |
| icmp.code | ICMP Code |
| icmp.checksum | Header Checksum |
| icmp.ident | Identifier |
| icmp.seq | Sequence Number |

---

# Useful Display Filters

All ICMP traffic

```text
icmp
```

Echo Request

```text
icmp.type == 8
```

Echo Reply

```text
icmp.type == 0
```

Destination Unreachable

```text
icmp.type == 3
```

Time Exceeded

```text
icmp.type == 11
```

Redirect

```text
icmp.type == 5
```

---

# Ping Example

```
PC A

↓

Echo Request

↓

Router

↓

Server

↑

Echo Reply

↑

Router

↑

PC A
```

A successful ping exchange consists of:

- Echo Request
- Echo Reply

---

# Traceroute Example

Traceroute sends packets with increasing TTL values.

```
TTL = 1

↓

Router 1

↓

Time Exceeded
```

```
TTL = 2

↓

Router 2

↓

Time Exceeded
```

Eventually:

```
Destination

↓

Echo Reply
```

This reveals each router along the path.

---

# Common Troubleshooting Scenarios

| Observation | Possible Cause |
|-------------|----------------|
| No Echo Reply | Host offline or firewall |
| Destination Unreachable | Routing problem |
| Time Exceeded | Routing loop or traceroute |
| Frequent ICMP Errors | Network instability |
| High Ping Time | Congestion or latency |

---

# Security Considerations

ICMP is useful but may also be abused.

Examples include:

- ICMP Flood (DoS)
- Ping Sweep
- Network Discovery
- Smurf Attack (legacy)

For this reason, many organizations restrict or rate-limit certain ICMP messages.

---

# Tips

✔ Do not block all ICMP traffic without understanding the impact.

✔ ICMP is essential for troubleshooting.

✔ Analyze ICMP together with IPv4 packets.

✔ Compare Echo Requests with Echo Replies to identify packet loss.

---

# Summary

ICMP is a critical network-layer protocol used for diagnostics, error reporting, and troubleshooting. Understanding ICMP message types and their behavior enables analysts to quickly diagnose connectivity problems and interpret tools such as **ping** and **traceroute** in Wireshark.

---

# Next Reference

Continue with **12_DNS_Header.md** to examine the DNS message format, including transaction IDs, flags, questions, answers, and resource records used in domain name resolution.