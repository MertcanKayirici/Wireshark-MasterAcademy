# Wireshark Master Academy

# Course 04

# Understanding the User Interface

---

## Course Information

**Course Number:** 04

**Difficulty:** Beginner

**Estimated Reading Time:** 30–45 Minutes

**Prerequisites:** Course 03 – Installing Wireshark

---

# Table of Contents

1. Launching Wireshark
2. Main Window Overview
3. Welcome Screen
4. Packet List Pane
5. Packet Details Pane
6. Packet Bytes Pane
7. Display Filter Toolbar
8. Status Bar
9. Toolbar and Menus
10. Customizing the Interface
11. Summary

---

# 1. Launching Wireshark

When Wireshark starts, the Welcome Screen appears.

From here you can:

- Select a network interface
- Open an existing PCAP file
- Start a new capture
- View recent capture files
- Access capture options

The Welcome Screen acts as the starting point for all packet analysis.

---

# 2. Main Window Overview

The Wireshark interface is divided into several sections.

```text
+---------------------------------------------------------+
| Menu Bar                                                |
+---------------------------------------------------------+
| Toolbar                                                  |
+---------------------------------------------------------+
| Display Filter Toolbar                                   |
+---------------------------------------------------------+
| Packet List Pane                                         |
+---------------------------------------------------------+
| Packet Details Pane                                      |
+---------------------------------------------------------+
| Packet Bytes Pane                                        |
+---------------------------------------------------------+
| Status Bar                                               |
+---------------------------------------------------------+
```

Each section has a specific purpose during packet analysis.

---

# 3. Welcome Screen

The Welcome Screen provides quick access to important features.

Main components include:

- Available network interfaces
- Capture options
- Recently opened files
- Online documentation
- Sample captures

Before starting a capture, choose the interface carrying the traffic you want to analyze.

---

# 4. Packet List Pane

The Packet List Pane displays every captured packet.

Each row represents one packet.

Typical columns include:

| Column | Description |
|---------|-------------|
| No. | Packet number |
| Time | Capture timestamp |
| Source | Sender IP address |
| Destination | Receiver IP address |
| Protocol | Detected protocol |
| Length | Packet size |
| Info | Brief packet description |

Example:

```text
No.  Time      Source        Destination    Protocol   Length
1    0.000000  192.168.1.10  8.8.8.8        DNS        78
2    0.015642  8.8.8.8       192.168.1.10   DNS        94
3    0.028115  192.168.1.10  142.250.x.x    TCP        66
```

Selecting a packet updates the lower panes automatically.

---

# 5. Packet Details Pane

The Packet Details Pane displays the decoded structure of the selected packet.

Information is organized into protocol layers.

Example:

```text
Frame
└── Ethernet II
    └── Internet Protocol Version 4
        └── Transmission Control Protocol
            └── Hypertext Transfer Protocol
```

Each protocol can be expanded to inspect:

- Header fields
- Flags
- Checksums
- Sequence numbers
- Addresses
- Options

This pane is the primary location for protocol analysis.

---

# 6. Packet Bytes Pane

The Packet Bytes Pane shows the raw packet data.

It consists of two sections:

- Hexadecimal values
- ASCII representation

Example:

```text
0000  00 15 5d 8b 42 01 3c 52 ...
0010  45 00 00 34 ...
```

Selecting a field in the Packet Details Pane highlights its corresponding bytes here.

This helps analysts understand how protocol fields are represented at the binary level.

---

# 7. Display Filter Toolbar

The Display Filter Toolbar allows analysts to show only packets matching specific criteria.

Example filters:

```text
http
```

```text
dns
```

```text
ip.addr == 192.168.1.10
```

```text
tcp.port == 443
```

The toolbar also provides syntax validation.

A green background indicates a valid filter.

A red background indicates an invalid filter.

Display filters never modify captured packets—they only control what is displayed.

---

# 8. Status Bar

The Status Bar provides information about the current capture.

Typical information includes:

- Total packets
- Displayed packets
- Marked packets
- Dropped packets
- Capture duration
- Selected packet length

Monitoring the Status Bar helps verify that filters and captures are working as expected.

---

# 9. Toolbar and Menus

The Menu Bar provides access to Wireshark's major features.

Common menus include:

| Menu | Purpose |
|------|----------|
| File | Open, Save, Export |
| Edit | Preferences, Find |
| View | Interface customization |
| Capture | Start and Stop capture |
| Analyze | Decode and Analyze packets |
| Statistics | Graphs and Reports |
| Telephony | VoIP analysis |
| Wireless | Wireless analysis |
| Help | Documentation |

The Toolbar provides shortcuts for frequently used actions.

Examples include:

- Start Capture
- Stop Capture
- Restart Capture
- Open File
- Save Capture
- Zoom Controls

---

# 10. Customizing the Interface

Wireshark allows users to customize the interface for improved productivity.

Common customizations include:

- Rearranging columns
- Hiding unused columns
- Creating custom profiles
- Changing fonts
- Applying coloring rules
- Switching between light and dark themes (when supported)

Experienced analysts often configure the interface according to their workflow.

---

# 11. Summary

After completing this course, you should understand:

- The Welcome Screen
- The Main Window layout
- The Packet List Pane
- The Packet Details Pane
- The Packet Bytes Pane
- The Display Filter Toolbar
- The Status Bar
- The Menu Bar
- Basic interface customization

A solid understanding of the interface is essential before learning how to capture and analyze network traffic.

---

# Key Takeaways

✓ Every packet appears first in the Packet List Pane.

✓ Detailed protocol analysis is performed in the Packet Details Pane.

✓ Raw hexadecimal data is displayed in the Packet Bytes Pane.

✓ Display Filters control visibility without changing captured data.

✓ Learning the interface improves analysis speed and efficiency.

---

# Next Course

## Course 05

**Capturing Network Traffic**