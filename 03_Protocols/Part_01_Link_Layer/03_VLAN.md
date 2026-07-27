# VLAN (Virtual Local Area Network)

OSI Layer 2 • Data Link Layer

---

# Overview

A Virtual Local Area Network (VLAN) is a logical segmentation of a physical network.

Instead of placing every device into the same broadcast domain, VLANs divide a network into multiple isolated logical networks while using the same physical switches.

VLANs improve security, reduce broadcast traffic, simplify network management, and are widely used in enterprise environments.

When capturing traffic with Wireshark, VLAN-tagged packets include an additional IEEE 802.1Q header.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand what a VLAN is.
- Explain why VLANs are used.
- Differentiate Access and Trunk ports.
- Understand IEEE 802.1Q tagging.
- Analyze VLAN-tagged traffic in Wireshark.
- Troubleshoot common VLAN issues.

---

# Why VLANs Matter

Without VLANs, every device connected to a switch belongs to the same broadcast domain.

Example:

```text
Switch

├── PC 1
├── PC 2
├── PC 3
├── Printer
├── Camera
└── Server
```

Every broadcast packet reaches every device.

As networks grow, this becomes inefficient and increases security risks.

VLANs solve this problem by creating separate logical networks.

---

# Example VLAN Design

```text
Switch

├── VLAN 10 → Finance
├── VLAN 20 → HR
├── VLAN 30 → IT
└── VLAN 40 → Guest
```

Although all devices use the same physical switch, each VLAN behaves as an independent network.

---

# Benefits of VLANs

- Improved security
- Reduced broadcast traffic
- Better performance
- Easier network management
- Department isolation
- Flexible network design

---

# Broadcast Domains

Without VLANs:

```text
One Broadcast Domain

+----------------------+
| All Devices          |
+----------------------+
```

With VLANs:

```text
Broadcast Domain 1
Finance

Broadcast Domain 2
HR

Broadcast Domain 3
IT

Broadcast Domain 4
Guest
```

Broadcast traffic remains within its own VLAN.

---

# VLAN ID

Each VLAN has a unique identifier.

Example:

| VLAN ID | Department |
|---------|------------|
| 10 | Finance |
| 20 | Human Resources |
| 30 | IT |
| 40 | Guest |

Valid VLAN IDs:

```text
1–4094
```

---

# Access Port

An Access Port belongs to only one VLAN.

Example:

```text
PC

↓

Access Port

↓

VLAN 20
```

Characteristics:

- One VLAN only
- End-user devices
- No VLAN tags sent to the connected device

---

# Trunk Port

A Trunk Port carries traffic for multiple VLANs simultaneously.

Example:

```text
Switch A

==== Trunk ====

Switch B
```

Characteristics:

- Multiple VLANs
- VLAN tagging
- Switch-to-switch communication
- Switch-to-router communication

---

# IEEE 802.1Q Tag

Trunk links insert a VLAN tag into the Ethernet frame.

Frame format:

```text
Ethernet Header

↓

802.1Q Tag

↓

Payload
```

The VLAN tag contains:

- VLAN ID
- Priority
- Tag Protocol Identifier (TPID)

---

# 802.1Q Frame Structure

```text
+-----------------------------+
| Destination MAC             |
+-----------------------------+
| Source MAC                  |
+-----------------------------+
| TPID                        |
+-----------------------------+
| TCI                         |
+-----------------------------+
| EtherType                   |
+-----------------------------+
| Payload                     |
+-----------------------------+
```

---

# Native VLAN

The Native VLAN is the VLAN whose traffic is sent **without an 802.1Q tag** on a trunk link.

Important points:

- Default Native VLAN is usually VLAN 1.
- Both ends of a trunk should use the same Native VLAN.
- Mismatched Native VLANs can cause connectivity issues.

---

# VLAN in Wireshark

Typical packet:

```text
Ethernet II

↓

802.1Q Virtual LAN

↓

IPv4

↓

TCP

↓

HTTP
```

Wireshark displays fields such as:

- VLAN ID
- Priority
- Drop Eligible Indicator (DEI)
- Encapsulated EtherType

---

# Common Wireshark Display Filters

Show VLAN traffic:

```text
vlan
```

Filter a specific VLAN:

```text
vlan.id == 10
```

Filter VLAN Priority:

```text
vlan.priority
```

Filter VLAN-tagged IPv4 packets:

```text
vlan && ip
```

---

# Common VLAN Problems

Typical issues include:

- Incorrect VLAN assignment
- Trunk misconfiguration
- Native VLAN mismatch
- Missing allowed VLANs
- Incorrect switchport mode
- VLAN database inconsistencies

Symptoms may include:

- Devices unable to communicate
- Intermittent connectivity
- Broadcast leakage
- Packet drops

---

# Practical Exercise

1. Open Wireshark.
2. Capture traffic on a VLAN-enabled network (or use a sample capture file).
3. Locate a VLAN-tagged packet.
4. Expand the **IEEE 802.1Q** section.
5. Identify:
   - VLAN ID
   - Priority
   - Encapsulated EtherType
6. Compare tagged and untagged Ethernet frames.

---

# Summary

In this chapter, you learned:

- What a VLAN is
- Why VLANs are used
- Broadcast domain segmentation
- VLAN IDs
- Access ports
- Trunk ports
- IEEE 802.1Q tagging
- Native VLAN
- VLAN analysis in Wireshark
- Common display filters
- Common VLAN troubleshooting scenarios

VLANs are a core technology in modern enterprise networks and are essential for network segmentation, security, and efficient traffic management.

---

# Next Chapter

Continue with **Part_02_Network_Layer** to explore IPv4, IPv6, ICMP, and IGMP, and learn how packets are routed across different networks.