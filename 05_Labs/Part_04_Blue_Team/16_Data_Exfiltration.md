# Lab 16 — Data Exfiltration Detection

> Detect suspicious outbound data transfers and identify possible data exfiltration activity using Wireshark.

---

# Overview

Data exfiltration is the unauthorized transfer of sensitive information from an internal network to an external destination.

After compromising a system, attackers may attempt to steal:

- Documents
- Credentials
- Database files
- Source code
- Personal information
- Business data

Attackers commonly use:

- HTTP/HTTPS uploads
- FTP
- DNS tunneling
- Cloud storage services
- Custom C2 channels

In this lab, you will analyze simulated network traffic and identify indicators of possible data theft.

---

# Learning Objectives

After completing this lab, you will be able to:

- Identify suspicious outbound traffic.
- Analyze large data transfers.
- Detect unusual destinations.
- Investigate upload behavior.
- Analyze network conversations.
- Document possible exfiltration indicators.

---

# Difficulty

⭐⭐⭐⭐☆ Advanced

---

# Estimated Time

45–60 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Labs 01–15
- Network traffic analysis knowledge
- Data exfiltration PCAP sample

---

# Lab Environment

| Component | Value |
|----------|-------|
| Tool | Wireshark |
| Traffic Source | Simulated Exfiltration PCAP |
| Analysis Type | Network Forensics |
| Focus | Outbound Traffic Detection |

---

# Background

Normal user activity usually involves predictable communication patterns.

Example:

```
User

↓

Request Website

↓

Receive Data

↓

Connection Ends
```

Data exfiltration often looks different:

```
Compromised Host

↓

Collect Data

↓

Large Upload

↓

External Server

↓

Attacker Receives Data
```

---

# Step 1 — Open the PCAP File

Open the provided capture file.

Example:

```text
data_exfiltration_sample.pcapng
```

---

# Step 2 — Review Network Overview

Navigate:

```
Statistics

↓

Protocol Hierarchy
```

Observe:

- Protocol distribution
- Transfer volume
- Unusual protocols

Questions:

- Which protocol transferred the most data?
- Is there unexpected outbound traffic?

---

# Step 3 — Analyze Conversations

Navigate:

```
Statistics

↓

Conversations
```

Review:

- Source
- Destination
- Packets
- Bytes
- Duration

Look for:

- Internal host sending large amounts of data.
- Unknown external destinations.
- Long-running connections.

---

# Step 4 — Analyze Endpoints

Navigate:

```
Statistics

↓

Endpoints
```

Identify:

- Most active internal host.
- Most contacted external IP.
- Highest data transfer volume.

---

# Step 5 — Identify Large Transfers

Apply:

```text
frame.len > 1500
```

Observe large packets.

Also inspect:

```
Statistics

↓

Conversations
```

Sort by:

```
Bytes
```

Large outbound transfers may indicate suspicious activity.

---

# Step 6 — Analyze HTTP Uploads

Apply:

```text
http.request.method == "POST"
```

Inspect:

- Host
- URI
- Content-Length
- Uploaded data

Suspicious examples:

```http
POST /upload
```

or

```http
POST /backup
```

---

# Step 7 — Analyze FTP Transfers

Apply:

```text
ftp
```

Inspect:

- FTP commands
- Uploaded files
- Data channels

Common upload commands:

```text
STOR
```

---

# Step 8 — Analyze DNS-Based Exfiltration

Apply:

```text
dns
```

Look for:

- Long subdomains
- Frequent queries
- Encoded values

Example:

```
a8d92jd82jd92.attacker.com
```

---

# Step 9 — Follow Suspicious Streams

Select suspicious traffic.

Navigate:

```
Right Click

↓

Follow

↓

TCP Stream
```

Analyze:

- Data direction
- Upload behavior
- Protocol usage

---

# Step 10 — Identify the Victim Machine

Determine:

```
Source IP:

Destination IP:

Protocol:

Transferred Bytes:
```

Create an incident note.

---

# Step 11 — Apply Additional Filters

Large TCP packets:

```text
tcp.len > 1000
```

HTTP uploads:

```text
http.request.method == "POST"
```

FTP traffic:

```text
ftp
```

DNS:

```text
dns
```

TLS traffic:

```text
tls
```

---

# Step 12 — Save the Capture

Save:

```text
lab16_data_exfiltration_analysis.pcapng
```

---

# Troubleshooting

## No Large Transfers Found

Possible causes:

- Wrong PCAP dataset.
- Transfer occurred over encrypted traffic.
- Capture is incomplete.

---

## HTTPS Traffic Is Encrypted

Even encrypted traffic provides useful metadata:

- Destination IP
- Domain (SNI)
- Transfer size
- Connection duration
- Frequency

---

## Large Traffic Is Not Always Malicious

Examples of legitimate large transfers:

- Cloud backups
- Software updates
- Video streaming
- File synchronization

Always analyze:

- User behavior
- Destination reputation
- Timing
- Context

---

# Lab Checklist

Before continuing, ensure that:

- Network conversations were analyzed.
- Large transfers were identified.
- Outbound connections were investigated.
- HTTP/FTP/DNS traffic was reviewed.
- Victim host was identified.
- IOCs were documented.
- Capture file was saved.

---

# Challenge

Identify a possible data exfiltration event.

Document:

| Field | Value |
|------|------|
| Victim Host | |
| Destination | |
| Protocol | |
| Data Size | |
| Reason for Suspicion | |

---

# Bonus Challenge

Compare:

## Normal File Upload

vs

## Suspicious Exfiltration

Analyze:

- Destination
- Timing
- Data volume
- Protocol
- Frequency

Explain what makes the second scenario suspicious.

---

# Blue Team Notes

Common data exfiltration indicators:

- Unexpected large outbound transfers.
- Communication with unknown external hosts.
- Unusual upload destinations.
- Long-duration connections.
- High outbound bandwidth usage.
- Repeated automated uploads.

Detection usually combines:

- Network monitoring
- DLP systems
- Proxy logs
- Endpoint telemetry
- SIEM correlation

---

# Key Takeaways

- Data exfiltration is the final objective of many attacks.
- Network traffic can reveal suspicious data movement.
- Large outbound transfers require investigation.
- Encrypted traffic still exposes valuable metadata.
- Wireshark is an important tool for network-based incident response.

---

# Part Summary

Congratulations!

You have completed:

# Part 04 — Blue Team

Completed Labs:

- Lab 11 — Port Scan Detection
- Lab 12 — Brute Force Detection
- Lab 13 — Malware Traffic Analysis
- Lab 14 — Ransomware Traffic Analysis
- Lab 15 — DNS Tunneling Detection
- Lab 16 — Data Exfiltration Detection

You can now analyze network traffic from a defensive security perspective.

---

# Next Lab

➡ **Part 05 — CTF**

Continue with **Lab 17 — PCAP Challenge 01**, where you will solve a complete packet analysis challenge by investigating an unknown capture file and finding hidden indicators.