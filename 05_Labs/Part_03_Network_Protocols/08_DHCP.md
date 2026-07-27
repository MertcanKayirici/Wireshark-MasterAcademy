# Lab 08 — DHCP Analysis

> Capture and analyze the DHCP DORA process to understand how devices automatically obtain network configuration.

---

# Overview

Dynamic Host Configuration Protocol (DHCP) automatically assigns network configuration to clients, eliminating the need for manual IP configuration.

When a device joins a network, it typically performs a four-step exchange known as **DORA**:

- Discover
- Offer
- Request
- Acknowledge

In this lab, you will capture DHCP traffic, identify each stage of the DORA process, inspect DHCP options, and understand how devices obtain network settings.

---

# Learning Objectives

After completing this lab, you will be able to:

- Understand the purpose of DHCP.
- Capture DHCP traffic.
- Identify the DORA process.
- Analyze DHCP packet fields.
- Inspect DHCP options.
- Understand automatic IP address assignment.

---

# Difficulty

⭐☆☆☆☆ Beginner

---

# Estimated Time

20–30 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Labs 01–07
- DHCP-enabled network

---

# Lab Environment

| Component | Value |
|----------|-------|
| Operating System | Windows / Linux / macOS |
| Tool | Wireshark |
| Protocol | DHCP |
| UDP Ports | 67 / 68 |

---

# Background

Before a device can communicate on an IPv4 network, it usually needs an IP address.

DHCP automatically provides:

- IP Address
- Subnet Mask
- Default Gateway
- DNS Server
- Lease Time

The process is commonly called **DORA**.

```text
Client

↓

Discover

↓

DHCP Server

↓

Offer

↓

Client

↓

Request

↓

DHCP Server

↓

Acknowledge
```

---

# Step 1 — Start Wireshark

Launch Wireshark.

Select the active network interface.

Start packet capture.

---

# Step 2 — Generate DHCP Traffic

Generate a new DHCP request.

Linux

```bash
sudo dhclient -r
sudo dhclient
```

Windows

```cmd
ipconfig /release

ipconfig /renew
```

Allow the DHCP exchange to complete.

---

# Step 3 — Stop Packet Capture

Stop the packet capture.

---

# Step 4 — Filter DHCP Packets

Apply the following display filter.

```text
bootp
```

Although the protocol is DHCP, Wireshark uses the historical filter name **bootp**.

---

# Step 5 — Identify the Discover Packet

Locate:

```text
DHCP Discover
```

Observe:

- Source MAC Address
- Destination MAC Address
- Transaction ID

Questions:

- Which device initiated the request?
- Why is the destination a broadcast address?

---

# Step 6 — Identify the Offer Packet

Locate:

```text
DHCP Offer
```

Observe:

- Offered IP Address
- DHCP Server Identifier
- Lease Time

Questions:

- Which IP address was offered?
- Which server sent the offer?

---

# Step 7 — Identify the Request Packet

Locate:

```text
DHCP Request
```

Observe:

- Requested IP Address
- Server Identifier

Why does the client explicitly request the offered address?

---

# Step 8 — Identify the Acknowledge Packet

Locate:

```text
DHCP ACK
```

Observe:

- Assigned IP Address
- Lease Duration
- Gateway
- DNS Server

The client is now ready to communicate on the network.

---

# Step 9 — Inspect DHCP Options

Expand:

```text
Bootstrap Protocol
```

Locate common options such as:

- Option 1 – Subnet Mask
- Option 3 – Router
- Option 6 – DNS Server
- Option 15 – Domain Name
- Option 51 – Lease Time
- Option 53 – DHCP Message Type
- Option 54 – DHCP Server Identifier

---

# Step 10 — Apply Additional Filters

All DHCP traffic

```text
bootp
```

DHCP Discover

```text
bootp.option.dhcp == 1
```

DHCP Offer

```text
bootp.option.dhcp == 2
```

DHCP Request

```text
bootp.option.dhcp == 3
```

DHCP ACK

```text
bootp.option.dhcp == 5
```

---

# Step 11 — Save the Capture

Save the capture as:

```text
lab08_dhcp_analysis.pcapng
```

---

# Troubleshooting

## No DHCP Packets

Possible causes:

- Device already has a valid lease.
- Packet capture started too late.
- Incorrect network interface selected.

Release and renew the IP address again.

---

## No DHCP Offer

Possible causes:

- DHCP server unavailable.
- Network connectivity issue.
- DHCP service disabled.

---

## No DHCP ACK

Possible causes:

- Address conflict.
- DHCP server rejected the request.
- Network interruption.

---

# Lab Checklist

Before continuing, ensure that:

- DHCP packets were captured.
- Discover packet was identified.
- Offer packet was identified.
- Request packet was identified.
- ACK packet was identified.
- DHCP options were inspected.
- Capture file was saved.

---

# Challenge

Capture DHCP traffic from two different devices.

Compare:

- Offered IP addresses.
- Lease times.
- DNS server addresses.
- Gateway addresses.

Do both devices receive identical network configuration?

---

# Bonus Challenge

Inspect the DHCP lease information on your operating system.

Linux

```bash
ip addr
```

Windows

```cmd
ipconfig /all
```

Compare the displayed configuration with the values observed in the DHCP ACK packet.

Can you match every assigned value?

---

# Key Takeaways

- DHCP automatically configures network clients.
- The DORA process consists of Discover, Offer, Request, and Acknowledge.
- DHCP commonly uses UDP ports 67 and 68.
- DHCP options provide important network configuration information.
- Wireshark clearly visualizes the complete DHCP negotiation process.

---

# Next Lab

➡ **Lab 09 — TCP Analysis**

In the next lab, you will analyze the TCP three-way handshake, sequence numbers, acknowledgments, window sizes, and connection termination process.