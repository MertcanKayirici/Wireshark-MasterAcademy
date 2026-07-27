# Ethernet

OSI Layer 2 • Data Link Layer

---

# Overview

Ethernet is the world's most widely used Local Area Network (LAN) technology.

It defines how devices communicate over a wired network by specifying frame formats, addressing, error detection, and media access methods.

Almost every packet captured in Wireshark begins with an Ethernet frame, making it one of the first protocols every analyst should understand.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand how Ethernet works.
- Read Ethernet frames.
- Identify MAC addresses.
- Analyze Ethernet headers.
- Understand EtherType values.
- Interpret Ethernet traffic in Wireshark.

---

# Why Ethernet Matters

Before an IP packet can travel across a network, it must first be encapsulated inside an Ethernet frame.

Without Ethernet:

- Devices cannot communicate on a LAN.
- Switches cannot forward traffic.
- ARP cannot resolve MAC addresses.
- IP communication cannot begin.

Ethernet serves as the foundation of almost all modern wired networks.

---

# Ethernet Frame Structure

```text
+-------------------------------------------------------------+
| Destination MAC (6 Bytes)                                  |
+-------------------------------------------------------------+
| Source MAC (6 Bytes)                                       |
+-------------------------------------------------------------+
| EtherType (2 Bytes)                                        |
+-------------------------------------------------------------+
| Payload (46–1500 Bytes)                                    |
+-------------------------------------------------------------+
| Frame Check Sequence (4 Bytes)                             |
+-------------------------------------------------------------+
```

---

# Ethernet Header Fields

| Field | Description |
|--------|-------------|
| Destination MAC | Recipient's hardware address |
| Source MAC | Sender's hardware address |
| EtherType | Indicates the encapsulated protocol |
| Payload | Actual transmitted data |
| FCS | Error detection using CRC |

---

# MAC Address

Every Ethernet device has a unique physical address called a **MAC Address**.

Example:

```text
00:1A:2B:3C:4D:5E
```

Characteristics:

- 48 bits
- 6 bytes
- Hexadecimal format
- Burned into network hardware (typically)

Example:

```text
Source MAC:
A8:5E:45:11:22:33

Destination MAC:
F4:5C:89:44:55:66
```

---

# EtherType

EtherType identifies which protocol is encapsulated inside the Ethernet frame.

Common values:

| EtherType | Protocol |
|-----------|----------|
| 0x0800 | IPv4 |
| 0x0806 | ARP |
| 0x86DD | IPv6 |
| 0x8100 | VLAN (802.1Q) |

Example:

```text
EtherType:
0x0800

↓

IPv4 Packet
```

---

# Maximum Transmission Unit (MTU)

Default Ethernet MTU:

```text
1500 Bytes
```

If the payload exceeds the MTU, the packet may be fragmented (depending on the protocol and network configuration).

---

# Broadcast Frame

Broadcast frames are delivered to every device on the local network.

Broadcast MAC Address:

```text
FF:FF:FF:FF:FF:FF
```

Common examples:

- ARP Requests
- DHCP Discover Messages

---

# Unicast, Multicast, and Broadcast

## Unicast

One sender → One receiver

```text
PC A
 │
 ▼
PC B
```

---

## Broadcast

One sender → All devices

```text
PC
 │
 ▼
Everyone
```

---

## Multicast

One sender → Selected group

```text
Server
 │
 ▼
Subscribed Devices
```

---

# Ethernet II vs IEEE 802.3

Ethernet II is the modern standard used on almost all networks.

| Ethernet II | IEEE 802.3 |
|--------------|------------|
| Uses EtherType | Uses Length Field |
| Most Common | Less Common |

Wireshark usually displays Ethernet II frames.

---

# Ethernet in Wireshark

Typical packet view:

```text
Frame

Ethernet II
    Destination
    Source
    Type

Internet Protocol

TCP

HTTP
```

Expanding the **Ethernet II** section reveals:

- Source MAC
- Destination MAC
- EtherType

---

# Common Wireshark Display Filters

Show all Ethernet traffic:

```text
eth
```

Source MAC:

```text
eth.src
```

Destination MAC:

```text
eth.dst
```

Specific MAC:

```text
eth.addr == 00:11:22:33:44:55
```

IPv4 frames only:

```text
eth.type == 0x0800
```

ARP frames:

```text
eth.type == 0x0806
```

IPv6 frames:

```text
eth.type == 0x86dd
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing on your Ethernet or Wi-Fi interface.
3. Visit a website.
4. Stop the capture.
5. Expand the Ethernet II section.
6. Identify:
   - Source MAC
   - Destination MAC
   - EtherType
7. Observe which protocol follows the Ethernet header.

---

# Summary

In this chapter, you learned:

- What Ethernet is
- Ethernet frame structure
- MAC addressing
- EtherType values
- Broadcast, multicast, and unicast communication
- MTU concepts
- Ethernet analysis in Wireshark
- Common display filters

Ethernet is the foundation of packet analysis. A solid understanding of Ethernet makes it much easier to analyze higher-layer protocols such as ARP, IPv4, TCP, and HTTP.

---

# Next Chapter

Continue with **02_ARP.md** to learn how devices discover each other's MAC addresses before communication begins.