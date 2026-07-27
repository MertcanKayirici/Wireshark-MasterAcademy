# Wireshark Master Academy

# Course 05

# Capturing Network Traffic

---

## Course Information

**Course Number:** 05

**Difficulty:** Beginner

**Estimated Reading Time:** 45–60 Minutes

**Prerequisites:** Course 04 – Understanding the User Interface

---

# Table of Contents

1. What is Packet Capture?
2. Capture Interfaces
3. Selecting the Correct Interface
4. Starting a Capture
5. Stopping a Capture
6. Saving Capture Files
7. Capture File Formats
8. Capture Options
9. Promiscuous Mode
10. Common Capture Problems
11. Summary

---

# 1. What is Packet Capture?

Packet capture is the process of recording network packets as they travel through a network interface.

Wireshark captures these packets and stores them for analysis.

Each captured packet represents a single communication event between two or more devices.

Packet capture enables analysts to:

- Monitor network activity
- Troubleshoot connectivity issues
- Analyze protocols
- Detect malicious behavior
- Investigate security incidents

---

## Simple Definition

Imagine standing beside a highway and writing down every vehicle that passes.

Instead of vehicles, Wireshark records network packets.

```text
Network Traffic
      │
      ▼
Packet Capture
      │
      ▼
Packet Analysis
```

---

# 2. Capture Interfaces

Before capturing traffic, Wireshark must know which network interface to monitor.

Common interfaces include:

- Ethernet
- Wi-Fi
- Loopback
- Virtual Network Adapters
- VPN Adapters
- USB Network Adapters

Each interface captures only the traffic passing through it.

---

# 3. Selecting the Correct Interface

The correct interface depends on your network connection.

| Connection Type | Interface |
|-----------------|-----------|
| Wired Network | Ethernet |
| Wireless Network | Wi-Fi |
| Local Applications | Loopback |
| Virtual Machine | Virtual Adapter |
| VPN Connection | VPN Adapter |

Selecting the wrong interface may result in capturing little or no traffic.

---

# 4. Starting a Capture

To begin capturing packets:

1. Open Wireshark.
2. Select the desired network interface.
3. Double-click the interface or click **Start Capture**.
4. Generate network activity.
5. Observe packets appearing in real time.

Workflow:

```text
Choose Interface
        │
        ▼
Start Capture
        │
        ▼
Generate Traffic
        │
        ▼
Packets Captured
```

Once started, Wireshark immediately begins recording packets.

---

# 5. Stopping a Capture

Packet capture continues until manually stopped.

To stop capturing:

- Click the **Stop** button.
- Select **Capture → Stop**.
- Use the appropriate keyboard shortcut (if configured).

Stopping the capture preserves the collected packets for analysis.

---

# 6. Saving Capture Files

Captured packets can be saved for later analysis.

Choose:

```text
File
    │
    ▼
Save As
```

Recommended naming convention:

```text
YYYY-MM-DD_Description.pcapng
```

Example:

```text
2026-07-27_HTTP_Test.pcapng
```

Using meaningful filenames makes future investigations easier.

---

# 7. Capture File Formats

Wireshark supports multiple capture formats.

| Format | Description |
|---------|-------------|
| PCAPNG | Modern default format |
| PCAP | Legacy format |
| TXT | Exported text output |
| CSV | Packet summary export |
| JSON | Structured export |

---

## PCAPNG

- Default format
- Stores interface information
- Supports comments
- Supports multiple interfaces

---

## PCAP

- Older format
- Widely supported
- Smaller metadata support

Most modern workflows use **PCAPNG**.

---

# 8. Capture Options

Before starting a capture, Wireshark allows several configuration options.

Common options include:

- Capture Filter
- Promiscuous Mode
- Monitor Mode (Wireless)
- Multiple Interface Capture
- Packet Buffer Size
- Capture File Rotation
- Packet Snap Length

These options help optimize captures for different scenarios.

---

# 9. Promiscuous Mode

Normally, a network interface only processes packets addressed to itself.

Promiscuous Mode instructs the interface to accept all packets it can observe.

```text
Normal Mode

Device
   │
Receives Only
Own Traffic

----------------------------

Promiscuous Mode

Device
   │
Receives
All Visible Traffic
```

Promiscuous Mode is useful for:

- Network monitoring
- Troubleshooting
- Security analysis
- Protocol analysis

Note that switched networks may still limit visible traffic.

---

# 10. Common Capture Problems

## No Packets Captured

Possible causes:

- Wrong interface selected
- No network activity
- Driver issues

---

## Missing Traffic

Possible causes:

- Capture filter too restrictive
- Switched network limitations
- VPN routing

---

## Permission Errors

Common on Linux systems.

Possible solution:

```bash
sudo usermod -aG wireshark $USER
```

Then log out and back in.

---

## High Packet Loss

Possible causes:

- Insufficient system resources
- Very high network traffic
- Small capture buffer

---

## Large Capture Files

Long captures can consume significant disk space.

Solutions:

- Use capture filters
- Enable file rotation
- Stop captures when no longer needed

---

# 11. Summary

After completing this course, you should understand:

- What packet capture is
- How capture interfaces work
- How to select the correct interface
- How to start and stop captures
- How to save capture files
- The difference between PCAP and PCAPNG
- Common capture options
- Promiscuous Mode
- Typical capture problems

You are now ready to begin capturing real network traffic for protocol analysis.

---

# Key Takeaways

✓ Packet capture is the foundation of Wireshark analysis.

✓ Always choose the correct network interface.

✓ PCAPNG is the preferred capture format.

✓ Promiscuous Mode allows broader traffic visibility.

✓ Proper capture configuration improves analysis quality.

---

# Next Course

## Course 06

**Understanding Packet Structure**