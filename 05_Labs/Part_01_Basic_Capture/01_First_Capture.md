# Lab 01 — First Capture

> Learn how to capture your first network packets using Wireshark.

---

# Overview

Before analyzing network traffic, you need to understand how to capture packets correctly.

In this lab, you will learn how to select the appropriate network interface, start and stop a capture, inspect captured packets, apply basic display filters, and save your first capture file for future analysis.

This lab establishes the foundation for all upcoming Wireshark laboratories.

---

# Learning Objectives

After completing this lab, you will be able to:

- Launch Wireshark.
- Select the correct network interface.
- Start and stop packet captures.
- Understand the Wireshark interface.
- Inspect captured packets.
- Apply basic display filters.
- Save and reopen capture files.

---

# Difficulty

⭐☆☆☆☆ Beginner

---

# Estimated Time

10–15 Minutes

---

# Prerequisites

- Wireshark installed
- Internet connection
- Basic networking knowledge
- Administrator/root privileges (if required)

---

# Lab Environment

| Component | Value |
|----------|-------|
| Operating System | Windows / Linux / macOS |
| Tool | Wireshark |
| Internet Connection | Required |
| Capture Format | PCAPNG |

---

# Understanding the Wireshark Interface

When Wireshark starts, you will see a list of available network interfaces.

Examples:

- Ethernet
- Wi-Fi
- Loopback

Interfaces displaying live traffic graphs are usually active.

Select the interface currently connected to your network.

---

# Start Your First Capture

Double-click the selected interface.

Packet capture begins immediately.

You should observe packets appearing continuously.

Typical columns include:

```text
No.

Time

Source

Destination

Protocol

Length

Info
```

---

# Generate Network Traffic

To create packets for analysis, perform one or more of the following actions:

- Open a web browser.
- Visit any website.
- Refresh a webpage.
- Search using a search engine.
- Open another application that uses the network.

Observe new packets appearing in real time.

---

# Stop the Capture

Click the red **Stop** button in the toolbar.

The packet list will stop updating.

You are now ready to analyze the captured traffic.

---

# Explore the Three Main Panes

## Packet List

Displays a summary of every captured packet.

Information includes:

- Packet Number
- Timestamp
- Source
- Destination
- Protocol
- Length
- Additional Information

---

## Packet Details

Displays the decoded protocol layers.

Example:

```text
Frame

↓

Ethernet II

↓

IPv4

↓

TCP

↓

TLS

↓

HTTP
```

Expand each protocol layer to inspect its individual fields.

---

## Packet Bytes

Displays the raw packet contents in hexadecimal and ASCII.

This pane represents the actual bytes transmitted across the network.

---

# Apply Display Filters

Try the following filters individually.

DNS

```text
dns
```

TCP

```text
tcp
```

UDP

```text
udp
```

ICMP

```text
icmp
```

HTTPS (TLS)

```text
tls
```

Clear the filter after each test.

---

# Inspect a Packet

Select any captured packet.

Identify the following information:

- Source IP address
- Destination IP address
- Protocol
- Packet length
- Protocol stack

---

# Save the Capture

Select:

```text
File

↓

Save As
```

Save the capture as:

```text
lab01_first_capture.pcapng
```

---

# Reopen the Capture

Close the current capture.

Open the saved `.pcapng` file.

Verify that:

- All packets are available.
- Filters continue to function.
- Packet details remain accessible.

---

# Troubleshooting

## No Packets Captured

Possible causes:

- Incorrect network interface selected
- No active network traffic
- Insufficient privileges

---

## Cannot Start Capture

Possible causes:

- Administrator/root privileges required
- Packet capture driver not installed
- Interface disabled

---

## Empty Filter Results

Possible causes:

- No packets matching the selected protocol
- Incorrect filter syntax

Generate additional network traffic and try again.

---

# Lab Checklist

Before continuing, ensure that:

- Wireshark launches successfully.
- The correct network interface is selected.
- Packet capture starts successfully.
- Network traffic is generated.
- Packet capture is stopped.
- Display filters are working.
- The capture is saved.
- The saved capture can be reopened.

---

# Challenge

Capture traffic while performing the following actions:

- Visit a website.
- Perform a Google search.
- Open another application that uses the Internet.

Can you identify at least one:

- DNS packet
- TCP packet
- TLS packet

---

# Bonus Challenge

Capture traffic for approximately five minutes.

Save the file and determine:

- Total number of packets
- Most frequently observed protocol
- Most active IP address

---

# Key Takeaways

- Packet capture is the first step of network analysis.
- Selecting the correct interface is essential.
- Display filters simplify packet analysis.
- Packet Details reveal protocol internals.
- Saving captures enables future investigation and collaboration.

---

# Next Lab

➡ **Lab 02 — Ping Analysis**

In the next lab, you will generate ICMP traffic using the `ping` command and analyze Echo Requests, Echo Replies, sequence numbers, TTL values, and round-trip times in Wireshark.