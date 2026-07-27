# Lab 14 — Ransomware Traffic Analysis

> Analyze simulated ransomware network traffic and identify indicators associated with ransomware activity.

---

# Overview

Ransomware is a type of malware that encrypts files and demands payment from victims.

Although the encryption process usually happens locally on the infected machine, ransomware families often communicate with external infrastructure before, during, or after encryption.

This communication may include:

- Command and Control (C2) communication
- Victim identification
- Key exchange
- Data theft
- Ransom note delivery
- Lateral movement attempts

In this lab, you will analyze simulated ransomware traffic using Wireshark and identify network indicators that may reveal malicious activity.

---

# Learning Objectives

After completing this lab, you will be able to:

- Identify suspicious ransomware-related traffic.
- Analyze C2 communication.
- Detect unusual outbound connections.
- Investigate SMB activity.
- Analyze DNS behavior.
- Identify possible data exfiltration.
- Document Indicators of Compromise (IOCs).

---

# Difficulty

⭐⭐⭐⭐☆ Advanced

---

# Estimated Time

45–60 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Labs 01–13
- Malware analysis fundamentals
- Ransomware PCAP sample

---

# Lab Environment

| Component | Value |
|----------|-------|
| Tool | Wireshark |
| Traffic Source | Simulated Ransomware PCAP |
| Analysis Type | Network Forensics |
| Focus | Detection & Investigation |

---

# Background

A typical ransomware attack may follow this pattern:

```text
Initial Infection

↓

C2 Communication

↓

System Discovery

↓

Key Exchange

↓

File Encryption

↓

Data Exfiltration

↓

Ransom Demand
```

Network traffic can reveal several stages of this process.

---

# Step 1 — Open the PCAP File

Open the provided capture file.

Example:

```text
ransomware_sample.pcapng
```

Navigate to:

```text
File

↓

Open
```

---

# Step 2 — Review Protocol Statistics

Navigate to:

```text
Statistics

↓

Protocol Hierarchy
```

Observe:

- TCP
- UDP
- DNS
- SMB
- HTTP
- TLS

Questions:

- Which protocols are most active?
- Are unusual protocols present?

---

# Step 3 — Analyze DNS Activity

Apply:

```text
dns
```

Investigate:

- Requested domains
- Query frequency
- Suspicious domain names
- Newly registered-looking domains

Look for:

- Random-looking domain names
- Excessive queries
- Repeated connections

Example:

```
aj39dk2la.example.com
```

Possible indicator:

- Domain Generation Algorithm (DGA)

---

# Step 4 — Investigate C2 Communication

Apply:

```text
tcp
```

Review:

- External IP addresses
- Connection frequency
- Destination ports

Look for:

- Periodic outbound communication
- Unknown external servers
- Long-running connections

---

# Step 5 — Analyze HTTP Traffic

Apply:

```text
http
```

Inspect:

- Host header
- URI
- User-Agent
- POST requests

Suspicious examples:

```text
POST /upload
```

or

```text
POST /command
```

---

# Step 6 — Analyze TLS Traffic

Apply:

```text
tls
```

Inspect:

- Server Name Indication (SNI)
- Certificate information
- Connection timing

Even encrypted traffic may reveal:

- Destination
- Frequency
- Communication pattern

---

# Step 7 — Investigate SMB Traffic

Ransomware commonly spreads through network shares.

Apply:

```text
smb || smb2
```

Inspect:

- File access
- Share connections
- Remote systems

Possible indicators:

- Large number of file operations
- Multiple hosts accessed
- Unusual SMB sessions

---

# Step 8 — Analyze Data Transfer

Navigate to:

```text
Statistics

↓

Conversations
```

Review:

- Bytes transferred
- Duration
- External connections

Look for:

- Large outbound transfers
- Unexpected data uploads

---

# Step 9 — Follow Suspicious Streams

Select suspicious traffic.

Navigate:

```text
Right Click

↓

Follow

↓

TCP Stream
```

Analyze:

- Communication structure
- Commands
- Responses
- Encoded content

---

# Step 10 — Apply Detection Filters

DNS Queries

```text
dns.flags.response == 0
```

HTTP POST Requests

```text
http.request.method == "POST"
```

SMB Traffic

```text
smb || smb2
```

Large Packets

```text
frame.len > 1500
```

External Connections

```text
ip.dst != 192.168.1.0/24
```

---

# Step 11 — Document Findings

Create an investigation report.

Record:

| Category | Value |
|----------|-------|
| Victim IP | |
| Suspicious IP | |
| Domain | |
| Protocol | |
| Port | |
| Evidence | |

---

# Step 12 — Save the Capture

Save the analysis file:

```text
lab14_ransomware_analysis.pcapng
```

---

# Troubleshooting

## No Suspicious Traffic

Possible causes:

- Incorrect PCAP selected.
- Dataset contains only partial activity.

---

## Traffic Is Encrypted

Encrypted traffic still provides valuable metadata:

- IP addresses
- Domains
- Timing
- Packet sizes
- Certificates

---

## No SMB Traffic

Not all ransomware uses SMB.

Some families focus only on local encryption and C2 communication.

---

# Lab Checklist

Before continuing, ensure that:

- DNS traffic was analyzed.
- C2 communication was investigated.
- TLS traffic was inspected.
- SMB traffic was reviewed.
- Data transfer patterns were examined.
- IOCs were documented.
- Capture file was saved.

---

# Challenge

Identify the following:

1. The suspected infected host.
2. The external communication endpoint.
3. The protocol used.
4. The reason why the traffic appears suspicious.

Write a short SOC incident note.

---

# Bonus Challenge

Compare normal user activity with ransomware behavior.

Analyze differences in:

- Connection frequency
- Destination diversity
- Data volume
- Protocol usage

Explain how an analyst could detect ransomware faster.

---

# Blue Team Notes

Common ransomware network indicators:

- Communication with suspicious external infrastructure.
- Unusual DNS requests.
- Large outbound transfers.
- Unexpected SMB activity.
- Periodic beaconing.
- Connections to newly observed domains.

Network detection alone is not enough. SOC teams combine:

- Network logs
- Endpoint telemetry
- File activity
- Authentication events
- Threat intelligence

to confirm ransomware incidents.

---

# Key Takeaways

- Ransomware often leaves network traces.
- Encryption hides content but not all metadata.
- DNS, TLS, SMB, and traffic patterns provide valuable evidence.
- Wireshark can support ransomware investigations during incident response.

---

# Next Lab

➡ **Lab 15 — DNS Tunneling Detection**

In the next lab, you will analyze DNS traffic used as a covert communication channel, identify abnormal query patterns, and detect possible data exfiltration through DNS.