# Lab 07 — ARP Analysis

> Capture and analyze Address Resolution Protocol (ARP) traffic to understand how devices discover MAC addresses on a local network.

---

# Overview

Before two devices on the same local network can communicate using Ethernet, they must know each other's MAC address.

The Address Resolution Protocol (ARP) resolves an IPv4 address into its corresponding MAC address.

In this lab, you will generate ARP traffic, capture ARP requests and replies, inspect packet fields, and understand how local devices discover one another.

---

# Learning Objectives

After completing this lab, you will be able to:

- Understand the purpose of ARP.
- Capture ARP traffic.
- Identify ARP Requests and Replies.
- Analyze ARP packet fields.
- Understand MAC address resolution.
- Apply ARP display filters.
- Troubleshoot basic ARP issues.

---

# Difficulty

⭐☆☆☆☆ Beginner

---

# Estimated Time

15–20 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Labs 01–06
- Local network connection

---

# Lab Environment

| Component | Value |
|----------|-------|
| Operating System | Windows / Linux / macOS |
| Tool | Wireshark |
| Protocol | ARP |
| Layer | Data Link (Layer 2) |

---

# Background

ARP maps an IPv4 address to a MAC address.

Typical communication:

```text
Computer A

↓

Who has 192.168.1.1?

↓

Broadcast

↓

Router

↓

192.168.1.1 is at

AA:BB:CC:DD:EE:FF
```

Without ARP, Ethernet communication cannot begin.

---

# Step 1 — Clear the ARP Cache

To ensure new ARP traffic is generated, clear the ARP cache.

Linux

```bash
sudo ip neigh flush all
```

Windows

```cmd
arp -d *
```

> Administrator privileges may be required.

---

# Step 2 — Start Wireshark

Launch Wireshark.

Select the active network interface.

Start packet capture.

---

# Step 3 — Generate ARP Traffic

Open a terminal.

Ping your default gateway.

Linux

```bash
ping 192.168.1.1
```

Windows

```cmd
ping 192.168.1.1
```

Replace the address with your own gateway if necessary.

---

# Step 4 — Stop Packet Capture

Stop packet capture after several packets have been captured.

---

# Step 5 — Filter ARP Packets

Apply the following display filter.

```text
arp
```

Only ARP packets should remain.

---

# Step 6 — Identify ARP Requests

Locate packets similar to:

```text
Who has 192.168.1.1?

Tell 192.168.1.25
```

Observe:

- Sender MAC Address
- Sender IP Address
- Target MAC Address
- Target IP Address

Notice that the destination MAC address is a broadcast address.

---

# Step 7 — Identify ARP Replies

Locate the matching reply.

Example:

```text
192.168.1.1 is at

AA:BB:CC:DD:EE:FF
```

Observe:

- Sender MAC
- Sender IP
- Target MAC
- Target IP

---

# Step 8 — Inspect the ARP Header

Expand:

```text
Address Resolution Protocol
```

Locate:

- Hardware Type
- Protocol Type
- Hardware Size
- Protocol Size
- Opcode
- Sender MAC
- Sender IP
- Target MAC
- Target IP

Questions:

- Which opcode identifies a request?
- Which opcode identifies a reply?

---

# Step 9 — Observe the Ethernet Header

Expand:

```text
Ethernet II
```

Compare:

ARP Request

```text
Destination

FF:FF:FF:FF:FF:FF
```

ARP Reply

```text
Destination

Client MAC Address
```

Why is the request broadcast while the reply is unicast?

---

# Step 10 — Apply Additional Filters

All ARP traffic

```text
arp
```

ARP Requests

```text
arp.opcode == 1
```

ARP Replies

```text
arp.opcode == 2
```

---

# Step 11 — Save the Capture

Save the capture as:

```text
lab07_arp_analysis.pcapng
```

---

# Troubleshooting

## No ARP Packets

Possible causes:

- ARP cache already contains the MAC address.
- Capture started too late.
- Incorrect network interface selected.

Clear the ARP cache and repeat the exercise.

---

## No Reply Received

Possible causes:

- Target device is offline.
- Incorrect IP address.
- Network connectivity issue.

---

# Lab Checklist

Before continuing, ensure that:

- ARP packets were captured.
- Requests were identified.
- Replies were identified.
- Ethernet header was inspected.
- ARP header was analyzed.
- Capture file was saved.

---

# Challenge

Ping three different devices on your local network.

Compare:

- Sender MAC addresses.
- Target MAC addresses.
- Response times.

Do all devices respond with unique MAC addresses?

---

# Bonus Challenge

Open your operating system's ARP table.

Linux

```bash
ip neigh
```

Windows

```cmd
arp -a
```

Compare the ARP table with the packets captured in Wireshark.

Can you match every IP address with its corresponding MAC address?

---

# Key Takeaways

- ARP resolves IPv4 addresses to MAC addresses.
- ARP Requests are broadcast.
- ARP Replies are unicast.
- Ethernet communication depends on successful ARP resolution.
- Wireshark provides complete visibility into the ARP process.

---

# Next Lab

➡ **Lab 08 — DHCP Analysis**

In the next lab, you will analyze the DHCP process, inspect the DORA sequence (Discover, Offer, Request, Acknowledge), and understand how devices automatically obtain network configuration.