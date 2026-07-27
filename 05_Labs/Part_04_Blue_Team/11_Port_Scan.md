# Lab 11 — Port Scan Detection

> Detect and analyze Nmap port scans using Wireshark.

---

# Overview

Port scanning is one of the earliest phases of a penetration test or cyber attack. Before attempting exploitation, attackers typically identify which hosts are alive and which services are exposed.

One of the most widely used tools for this purpose is **Nmap**.

In this lab, you will generate Nmap scans against a lab machine, capture the resulting traffic with Wireshark, and identify common scan patterns used by attackers.

By the end of this lab, you will be able to recognize suspicious scanning activity from packet captures.

---

# Learning Objectives

After completing this lab, you will be able to:

- Detect Nmap scans.
- Identify TCP SYN scans.
- Recognize TCP Connect scans.
- Observe scan timing.
- Analyze destination ports.
- Apply Wireshark filters for scan detection.
- Understand reconnaissance behavior.

---

# Difficulty

⭐⭐⭐☆☆ Intermediate

---

# Estimated Time

30–45 Minutes

---

# Prerequisites

- Wireshark installed
- Nmap installed
- Kali Linux (recommended)
- Target virtual machine
- Completion of Labs 01–10

---

# Lab Environment

| Component | Value |
|----------|-------|
| Attacker | Kali Linux |
| Target | Metasploitable / Ubuntu / Windows |
| Tool | Nmap |
| Capture Tool | Wireshark |

---

# Background

Before attacking a target, an attacker usually wants answers to questions such as:

- Is the host online?
- Which ports are open?
- Which services are running?
- Which operating system is being used?

Nmap answers these questions through various scan techniques.

Example:

```text
Attacker

↓

SYN

↓

Port 22

↓

Target

↓

SYN ACK

↓

Open
```

---

# Step 1 — Start Wireshark

Launch Wireshark.

Start capturing packets on the network interface connected to the target.

---

# Step 2 — Verify Connectivity

Ensure the target is reachable.

```bash
ping 192.168.56.20
```

---

# Step 3 — Perform a SYN Scan

Run:

```bash
nmap -sS 192.168.56.20
```

Allow the scan to complete.

Stop packet capture.

---

# Step 4 — Filter TCP Traffic

Apply:

```text
tcp
```

Observe the captured packets.

---

# Step 5 — Identify SYN Packets

Apply:

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

Observe:

- Source IP
- Destination IP
- Destination Port

Questions:

- Which host initiated the scan?
- Which ports were probed?

---

# Step 6 — Identify Open Ports

Locate responses containing:

```text
SYN, ACK
```

Example:

```text
Attacker

↓

SYN

↓

Target

↓

SYN ACK
```

This indicates the destination port is likely open.

---

# Step 7 — Identify Closed Ports

Locate responses containing:

```text
RST, ACK
```

Example:

```text
Target

↓

RST ACK
```

This indicates the destination port is closed.

---

# Step 8 — Observe Scan Behavior

Examine:

- Sequential destination ports
- Time between packets
- Number of connection attempts

Questions:

- Was the scan fast or slow?
- Were ports scanned sequentially?

---

# Step 9 — Follow a Single Scan

Select one SYN packet.

Navigate to:

```text
Follow

↓

TCP Stream
```

Compare the connection behavior of an open port versus a closed port.

---

# Step 10 — Useful Display Filters

All SYN packets

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

Open ports

```text
tcp.flags.syn == 1 and tcp.flags.ack == 1
```

Closed ports

```text
tcp.flags.reset == 1
```

Traffic from the attacker

```text
ip.src == 192.168.56.10
```

Traffic to the target

```text
ip.dst == 192.168.56.20
```

---

# Step 11 — Save the Capture

Save the capture as:

```text
lab11_port_scan_detection.pcapng
```

---

# Troubleshooting

## No Scan Traffic

Possible causes:

- Capture started too late.
- Incorrect interface selected.
- Wrong target IP address.

---

## No SYN Packets

Verify that:

- Nmap completed successfully.
- TCP SYN Scan (`-sS`) was used.
- Firewall is not blocking traffic.

---

## Unexpected Results

Some operating systems respond differently depending on firewall rules or network configuration.

Repeat the scan against another target if necessary.

---

# Lab Checklist

Before continuing, ensure that:

- SYN scan completed successfully.
- SYN packets were identified.
- SYN/ACK packets were identified.
- RST packets were identified.
- Open ports were recognized.
- Closed ports were recognized.
- Capture file was saved.

---

# Challenge

Perform the following scans:

```bash
nmap -sS TARGET
```

```bash
nmap -sT TARGET
```

Compare:

- Packet count
- Connection behavior
- TCP flags
- Scan duration

How does a SYN Scan differ from a TCP Connect Scan?

---

# Bonus Challenge

Perform a scan against two different targets.

Compare:

- Number of open ports
- Response times
- TCP behavior
- Scan duration

Which target exposes more services?

---

# Blue Team Notes

Indicators of a possible port scan include:

- Large number of SYN packets
- Sequential destination ports
- Very short intervals between packets
- Multiple connection attempts from a single source
- High ratio of failed connections

SOC analysts commonly correlate these indicators with firewall and IDS alerts.

---

# Key Takeaways

- Port scanning is a reconnaissance activity.
- Nmap SYN scans leave recognizable packet patterns.
- Open and closed ports generate different TCP responses.
- Wireshark makes scan detection straightforward through protocol analysis.
- Detecting reconnaissance early can help prevent later stages of an attack.

---

# Next Lab

➡ **Lab 12 — Brute Force Detection**

In the next lab, you will analyze repeated authentication attempts against services such as SSH, FTP, HTTP, and RDP to identify brute-force attacks and recognize common indicators of credential guessing.