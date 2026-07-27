# ICMP (Internet Control Message Protocol)

OSI Layer 3 • Network Layer

---

# Overview

The Internet Control Message Protocol (ICMP) is a supporting protocol for IP networks.

Unlike TCP or UDP, ICMP does not transport application data. Instead, it is used to report errors, diagnose network problems, and exchange control information between network devices.

Commands such as **ping** and **traceroute** rely heavily on ICMP.

ICMP is one of the most important protocols for troubleshooting network connectivity.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of ICMP.
- Explain how ICMP differs from TCP and UDP.
- Analyze ICMP messages.
- Use ICMP for network troubleshooting.
- Interpret ICMP packets in Wireshark.

---

# Why ICMP Matters

Routers and hosts use ICMP to report problems during packet delivery.

For example:

- Destination cannot be reached.
- Packet lifetime expired.
- Network is unreachable.
- Host is unreachable.
- Echo request/reply for connectivity testing.

Without ICMP, diagnosing network issues would be significantly more difficult.

---

# ICMP Communication

Example:

```text
PC A

Ping

↓

ICMP Echo Request

↓

Router

↓

Server

↓

ICMP Echo Reply

↓

PC A
```

---

# ICMP Message Structure

```text
+-----------------------------+
| Type                        |
+-----------------------------+
| Code                        |
+-----------------------------+
| Checksum                    |
+-----------------------------+
| Message Body                |
+-----------------------------+
```

---

# Header Fields

| Field | Description |
|--------|-------------|
| Type | Identifies the ICMP message |
| Code | Provides additional details |
| Checksum | Error detection |
| Data | Message-specific information |

---

# Common ICMP Message Types

| Type | Description |
|------|-------------|
| 0 | Echo Reply |
| 3 | Destination Unreachable |
| 5 | Redirect |
| 8 | Echo Request |
| 11 | Time Exceeded |
| 12 | Parameter Problem |

---

# Echo Request

Sent by a device to verify connectivity.

Example:

```text
Ping 8.8.8.8

↓

Echo Request
```

---

# Echo Reply

Returned when the destination receives the Echo Request successfully.

```text
Echo Request

↓

Echo Reply
```

Successful replies indicate that the destination is reachable.

---

# Destination Unreachable

Generated when a packet cannot reach its destination.

Possible reasons include:

- Network unreachable
- Host unreachable
- Port unreachable
- Communication administratively prohibited

Example:

```text
Destination Unreachable

↓

Host Unreachable
```

---

# Time Exceeded

Generated when the packet's Time To Live (TTL) reaches zero.

```text
TTL = 1

↓

Router

↓

TTL = 0

↓

Packet Dropped

↓

ICMP Time Exceeded
```

Traceroute depends on this behavior to discover the path to a destination.

---

# Redirect Message

Routers may send ICMP Redirect messages to inform a host that a better route exists.

Example:

```text
Host

↓

Router A

↓

Router B

↓

Better Route Available

↓

ICMP Redirect
```

---

# Ping

The `ping` utility uses:

- ICMP Echo Request
- ICMP Echo Reply

Example:

```bash
ping google.com
```

Typical output:

```text
Reply from 142.250.x.x

Time = 18 ms

TTL = 117
```

---

# Traceroute

Traceroute discovers every router between the source and destination.

Example:

```text
PC

↓

Router 1

↓

Router 2

↓

Router 3

↓

Destination
```

It works by sending packets with gradually increasing TTL values and observing ICMP Time Exceeded responses.

---

# ICMP in Wireshark

Typical protocol stack:

```text
Ethernet II

↓

IPv4

↓

ICMP
```

Useful fields include:

- Type
- Code
- Checksum
- Identifier
- Sequence Number

---

# Common Wireshark Display Filters

Show all ICMP packets:

```text
icmp
```

Echo Requests:

```text
icmp.type == 8
```

Echo Replies:

```text
icmp.type == 0
```

Destination Unreachable:

```text
icmp.type == 3
```

Time Exceeded:

```text
icmp.type == 11
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Run:

```bash
ping 8.8.8.8
```

4. Stop the capture.
5. Locate the ICMP packets.
6. Examine:
   - Type
   - Code
   - Identifier
   - Sequence Number
7. Compare the Echo Request and Echo Reply packets.

---

# Common Use Cases

ICMP is commonly used for:

- Connectivity testing
- Network troubleshooting
- Path discovery
- Error reporting
- Network monitoring
- Performance diagnostics

---

# Summary

In this chapter, you learned:

- What ICMP is
- Why ICMP is important
- Echo Request and Echo Reply
- Destination Unreachable
- Time Exceeded
- Redirect messages
- Ping
- Traceroute
- Wireshark packet analysis
- Common display filters

ICMP is an essential protocol for diagnosing and troubleshooting IP networks. A solid understanding of ICMP helps identify connectivity issues, routing problems, and packet delivery failures.

---

# Next Chapter

Continue with **07_IGMP.md** to learn how multicast communication works and how hosts join and leave multicast groups in IPv4 networks.