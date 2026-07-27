# ARP (Address Resolution Protocol)

OSI Layer 2 • Data Link Layer

---

# Overview

The Address Resolution Protocol (ARP) is responsible for mapping an IPv4 address to a MAC address within a Local Area Network (LAN).

When a device wants to communicate with another device on the same network, it must first know the destination's MAC address. ARP performs this translation automatically.

Without ARP, Ethernet communication between IPv4 devices on a local network would not be possible.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of ARP.
- Explain how ARP resolves MAC addresses.
- Analyze ARP Request and ARP Reply packets.
- Read ARP traffic in Wireshark.
- Identify common ARP-related attacks.

---

# Why ARP Matters

IP addresses identify devices logically, but Ethernet delivers frames using MAC addresses.

Before sending an Ethernet frame, the sender must determine the destination MAC address.

ARP provides that missing information.

Example:

```text
Destination IP:
192.168.1.20

↓

Who owns this IP?

↓

ARP Request

↓

ARP Reply

↓

MAC Address Learned
```

---

# How ARP Works

The ARP process consists of two simple messages.

```text
PC A

Needs MAC of

192.168.1.20

        │
        ▼

Broadcast ARP Request

        │
        ▼

Everyone receives it

        │
        ▼

Correct host replies

        │
        ▼

ARP Reply

        │
        ▼

Communication Begins
```

---

# Step-by-Step Process

## Step 1 — ARP Request

The sender broadcasts a request.

Example:

```text
Who has 192.168.1.20?

Tell 192.168.1.10
```

Destination MAC:

```text
FF:FF:FF:FF:FF:FF
```

Broadcast ensures every device receives the request.

---

## Step 2 — ARP Reply

Only the device that owns the requested IP responds.

Example:

```text
192.168.1.20

is at

A4:5E:60:11:22:33
```

The sender now knows the destination MAC address.

---

# ARP Packet Structure

```text
+----------------------------------+
| Hardware Type                    |
+----------------------------------+
| Protocol Type                    |
+----------------------------------+
| Hardware Size                    |
+----------------------------------+
| Protocol Size                    |
+----------------------------------+
| Opcode                           |
+----------------------------------+
| Sender MAC Address               |
+----------------------------------+
| Sender IP Address                |
+----------------------------------+
| Target MAC Address               |
+----------------------------------+
| Target IP Address                |
+----------------------------------+
```

---

# Important Fields

| Field | Description |
|--------|-------------|
| Hardware Type | Ethernet (usually 1) |
| Protocol Type | IPv4 (0x0800) |
| Opcode | Request or Reply |
| Sender MAC | MAC of the sender |
| Sender IP | IP of the sender |
| Target MAC | Destination MAC |
| Target IP | Requested IP |

---

# Opcode Values

| Value | Meaning |
|-------|---------|
| 1 | ARP Request |
| 2 | ARP Reply |

---

# ARP Cache

Devices store recently learned IP-to-MAC mappings in an ARP cache.

Example:

```text
192.168.1.1

↓

00:50:56:C0:00:08
```

Using the cache avoids sending an ARP request every time communication occurs.

---

# Viewing the ARP Cache

Windows:

```cmd
arp -a
```

Linux:

```bash
ip neigh
```

or

```bash
arp -n
```

---

# ARP in Wireshark

Typical capture:

```text
Ethernet II

↓

ARP

↓

Who has 192.168.1.1?

Tell 192.168.1.10
```

Reply:

```text
192.168.1.1

is at

00:50:56:C0:00:08
```

---

# Common Wireshark Display Filters

Show all ARP packets:

```text
arp
```

ARP Requests only:

```text
arp.opcode == 1
```

ARP Replies only:

```text
arp.opcode == 2
```

Filter by sender IP:

```text
arp.src.proto_ipv4 == 192.168.1.10
```

Filter by target IP:

```text
arp.dst.proto_ipv4 == 192.168.1.20
```

---

# Gratuitous ARP

A Gratuitous ARP is an ARP packet sent without receiving a prior request.

It is commonly used for:

- Detecting duplicate IP addresses
- Updating ARP caches
- High-availability failover systems

---

# Security Considerations

ARP has no built-in authentication.

This makes it vulnerable to attacks such as:

- ARP Spoofing
- ARP Poisoning
- Man-in-the-Middle (MITM)

Attackers can send forged ARP replies to redirect traffic through their own device.

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Clear your ARP cache (optional).
4. Ping your default gateway.
5. Stop the capture.
6. Locate the ARP Request.
7. Locate the ARP Reply.
8. Examine:
   - Sender IP
   - Sender MAC
   - Target IP
   - Target MAC
   - Opcode

---

# Summary

In this chapter, you learned:

- What ARP is
- Why ARP is necessary
- ARP Request and Reply
- ARP packet structure
- ARP cache
- Wireshark ARP analysis
- Common display filters
- Gratuitous ARP
- Basic ARP security risks

Understanding ARP is essential for troubleshooting local network communication and identifying attacks such as ARP spoofing.

---

# Next Chapter

Continue with **03_VLAN.md** to learn how Virtual LANs divide physical networks into multiple logical broadcast domains.