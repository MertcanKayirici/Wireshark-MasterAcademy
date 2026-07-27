# Ethernet Header

Reference Guide

---

# Overview

The Ethernet Header is the first protocol header encountered in most local area network (LAN) communications.

Operating at **Layer 2 (Data Link Layer)** of both the OSI and TCP/IP models, Ethernet is responsible for delivering frames between devices on the same physical network using **MAC addresses**.

Whenever Wireshark captures traffic on a standard Ethernet network, the Ethernet header is usually the first protocol shown after the Frame information.

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand the Ethernet frame structure
- Identify every Ethernet header field
- Recognize source and destination MAC addresses
- Interpret the EtherType field
- Analyze Ethernet frames in Wireshark

---

# Ethernet Frame Structure

```
+-----------+-----------+-----------+---------+------+
| Dest MAC  | Src MAC   | EtherType | Payload | FCS  |
+-----------+-----------+-----------+---------+------+
```

---

# Ethernet Header Layout

```
0                   6                  12          14
+-------------------+------------------+-----------+
| Destination MAC   | Source MAC       | EtherType |
+-------------------+------------------+-----------+
```

---

# Ethernet Header Fields

| Field | Size | Description |
|-------|------|-------------|
| Destination MAC | 6 Bytes | Receiver's MAC address |
| Source MAC | 6 Bytes | Sender's MAC address |
| EtherType | 2 Bytes | Identifies the payload protocol |

Header Size:

```
14 Bytes
```

---

# Destination MAC Address

Specifies the intended receiver.

Example:

```
00:1A:2B:3C:4D:5E
```

Possible values:

- Unicast
- Multicast
- Broadcast

Broadcast example:

```
FF:FF:FF:FF:FF:FF
```

---

# Source MAC Address

Identifies the sender.

Example:

```
34:17:EB:52:9A:10
```

The source MAC uniquely identifies the transmitting network interface on the local network.

---

# EtherType

EtherType identifies which protocol follows the Ethernet header.

Common values:

| EtherType | Protocol |
|-----------|----------|
| 0x0800 | IPv4 |
| 0x0806 | ARP |
| 0x86DD | IPv6 |
| 0x8100 | VLAN (802.1Q) |
| 0x88CC | LLDP |

---

# Payload

Contains the encapsulated Layer 3 protocol.

Examples:

- IPv4 Packet
- IPv6 Packet
- ARP Packet

Example:

```
Ethernet

↓

IPv4

↓

TCP

↓

HTTP
```

---

# Frame Check Sequence (FCS)

Located at the end of the Ethernet frame.

Purpose:

- Detect transmission errors
- Verify frame integrity

Uses:

- CRC-32

Size:

```
4 Bytes
```

> **Note:** Most operating systems and network interface cards remove the FCS before passing frames to Wireshark, so it is often not visible in captures.

---

# Ethernet Frame Size

| Item | Size |
|------|------|
| Minimum Frame | 64 Bytes |
| Maximum Standard Frame | 1518 Bytes |
| Jumbo Frame | Typically up to 9000 Bytes |

---

# Ethernet Encapsulation

```
Application Data

↓

TCP

↓

IPv4

↓

Ethernet

↓

Physical Network
```

Every higher-layer protocol is encapsulated inside an Ethernet frame before transmission on a LAN.

---

# Ethernet in Wireshark

Typical protocol stack:

```
Frame

↓

Ethernet II

↓

Internet Protocol Version 4

↓

Transmission Control Protocol

↓

Application Protocol
```

Selecting the Ethernet II section reveals:

- Destination
- Source
- Type

---

# Common Wireshark Fields

| Field | Description |
|--------|-------------|
| eth.dst | Destination MAC |
| eth.src | Source MAC |
| eth.addr | Either source or destination MAC |
| eth.type | EtherType |
| eth.len | Ethernet payload length |

---

# Useful Display Filters

Show Ethernet traffic

```text
eth
```

Specific MAC address

```text
eth.addr == 00:11:22:33:44:55
```

Source MAC

```text
eth.src == 00:11:22:33:44:55
```

Destination MAC

```text
eth.dst == 00:11:22:33:44:55
```

IPv4 frames

```text
eth.type == 0x0800
```

ARP frames

```text
eth.type == 0x0806
```

IPv6 frames

```text
eth.type == 0x86dd
```

VLAN-tagged frames

```text
eth.type == 0x8100
```

---

# Broadcast Traffic

Broadcast frames are sent to every device on the local network.

MAC Address:

```
FF:FF:FF:FF:FF:FF
```

Common examples:

- ARP Requests
- DHCP Discover
- Some network discovery protocols

---

# Multicast Traffic

Multicast frames are delivered only to devices that have joined a specific multicast group.

Examples:

- IPv6 Neighbor Discovery
- mDNS
- Streaming protocols

---

# Ethernet II vs IEEE 802.3

| Ethernet II | IEEE 802.3 |
|--------------|------------|
| Uses EtherType | Uses Length Field |
| Most common today | Mostly legacy/specialized environments |
| Carries IP directly | Uses LLC/SNAP for protocol identification |

Modern Ethernet networks almost always use **Ethernet II**.

---

# Troubleshooting Tips

Common observations:

| Observation | Possible Cause |
|-------------|----------------|
| Broadcast storm | Excessive broadcast traffic |
| Unknown MAC | New device or spoofing |
| Duplicate MAC | Address conflict |
| High ARP traffic | Network discovery or misconfiguration |
| VLAN tag present | Trunk or VLAN-enabled network |

---

# Summary

The Ethernet header provides Layer 2 addressing and identifies the protocol carried inside the frame. Understanding MAC addresses, EtherType values, and frame structure is fundamental for analyzing local network traffic in Wireshark.

---

# Next Reference

Continue with **08_IP_Header.md** to explore the structure of the IPv4 header, including addressing, fragmentation, TTL, protocol identification, and routing-related fields.