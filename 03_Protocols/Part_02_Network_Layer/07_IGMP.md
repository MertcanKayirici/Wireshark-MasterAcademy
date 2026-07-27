# IGMP (Internet Group Management Protocol)

OSI Layer 3 • Network Layer

---

# Overview

The Internet Group Management Protocol (IGMP) is used by IPv4 hosts and routers to manage multicast group memberships.

Unlike unicast communication, where data is sent to a single destination, multicast allows one sender to deliver the same data efficiently to multiple receivers that have joined a multicast group.

IGMP enables hosts to join, leave, and maintain membership in these multicast groups.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of IGMP.
- Explain multicast communication.
- Understand IGMP group management.
- Differentiate IGMP versions.
- Analyze IGMP packets in Wireshark.
- Troubleshoot multicast communication.

---

# Why IGMP Matters

Imagine a company broadcasting a live training session to 500 employees.

Without multicast:

```text
Server

↓

500 Individual Streams

↓

500 Clients
```

This consumes significant bandwidth.

With multicast:

```text
Server

↓

One Multicast Stream

↓

Network

↓

500 Subscribers
```

Only one stream is transmitted until network devices replicate it where necessary.

---

# Communication Types

## Unicast

One sender → One receiver

```text
PC

↓

Server
```

---

## Broadcast

One sender → Everyone

```text
PC

↓

All Devices
```

---

## Multicast

One sender → Interested receivers only

```text
Server

↓

Multicast Group

↓

Subscribed Clients
```

---

# What is a Multicast Group?

A multicast group is a logical collection of devices interested in receiving the same traffic.

Example:

```text
Multicast Address

239.1.1.1
```

Devices explicitly join this group using IGMP.

---

# Multicast Address Range

IPv4 multicast addresses:

```text
224.0.0.0

↓

239.255.255.255
```

Examples:

| Address | Purpose |
|----------|---------|
| 224.0.0.1 | All Hosts |
| 224.0.0.2 | All Routers |
| 224.0.0.5 | OSPF Routers |
| 239.x.x.x | Private Multicast |

---

# IGMP Versions

| Version | Features |
|----------|----------|
| IGMPv1 | Basic Membership |
| IGMPv2 | Leave Group Messages |
| IGMPv3 | Source-Specific Multicast (SSM) |

IGMPv3 is the most feature-rich version and is commonly deployed in modern enterprise networks.

---

# How IGMP Works

### Step 1 — Join

A host joins a multicast group.

```text
PC

↓

IGMP Membership Report

↓

Router
```

---

### Step 2 — Query

The router periodically checks whether members still exist.

```text
Router

↓

IGMP Query

↓

Clients
```

---

### Step 3 — Membership Report

Active members respond.

```text
Client

↓

Membership Report

↓

Router
```

---

### Step 4 — Leave

When a device no longer wishes to receive multicast traffic:

```text
Leave Group

↓

Router
```

The router updates its multicast forwarding information.

---

# Common IGMP Messages

| Message | Description |
|----------|-------------|
| Membership Query | Sent by routers |
| Membership Report | Sent by hosts |
| Leave Group | Sent when leaving a group |

---

# IGMP Packet Structure

```text
+-----------------------------+
| Type                        |
+-----------------------------+
| Maximum Response Time       |
+-----------------------------+
| Checksum                    |
+-----------------------------+
| Group Address               |
+-----------------------------+
```

---

# Common Applications

IGMP is frequently used by:

- IPTV
- Live Video Streaming
- Video Conferencing
- Online Education
- Financial Market Data
- Enterprise Broadcasting

---

# IGMP in Wireshark

Typical packet structure:

```text
Ethernet II

↓

IPv4

↓

IGMP
```

Common fields include:

- Type
- Group Address
- Version
- Maximum Response Time

---

# Common Wireshark Display Filters

Show all IGMP packets:

```text
igmp
```

Membership Reports:

```text
igmp.type == 0x16
```

Membership Queries:

```text
igmp.type == 0x11
```

Leave Group:

```text
igmp.type == 0x17
```

Filter by multicast address:

```text
ip.dst == 239.1.1.1
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Join a multicast-enabled application (or analyze a sample capture).
4. Locate IGMP packets.
5. Expand the IGMP header.
6. Identify:
   - Version
   - Type
   - Group Address
   - Response Time
7. Observe the Membership Report and Query messages.

---

# Troubleshooting Tips

Common multicast issues include:

- Clients not joining the correct group
- IGMP Snooping disabled on switches
- Router multicast configuration errors
- Incorrect multicast routing
- Firewall rules blocking multicast traffic

Wireshark is an effective tool for identifying these issues by inspecting IGMP exchanges.

---

# Summary

In this chapter, you learned:

- What IGMP is
- How multicast communication works
- Multicast address ranges
- IGMP versions
- Membership Query
- Membership Report
- Leave Group
- IGMP packet structure
- Wireshark packet analysis
- Common display filters

IGMP is the protocol that enables efficient multicast communication in IPv4 networks, making it essential for applications that distribute the same content to many receivers simultaneously.

---

# Next Step

You have now completed the **Network Layer** section.

Continue to **Part_03_Transport_Layer** to explore TCP, UDP, connection establishment, flow control, retransmissions, and reliable end-to-end communication.