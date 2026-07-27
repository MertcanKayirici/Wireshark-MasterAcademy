# Lab 17 — PCAP Challenge 01

> Investigate an unknown packet capture and discover hidden network activity using Wireshark.

---

# Overview

Real-world network investigations rarely provide complete information.

Security analysts often receive only:

- A suspicious PCAP file
- A time range
- A compromised host
- Limited context

Their task is to investigate the traffic, identify suspicious behavior, and extract useful evidence.

In this challenge, you will analyze an unknown packet capture and answer investigation questions using Wireshark.

---

# Learning Objectives

After completing this lab, you will be able to:

- Perform a complete PCAP investigation.
- Identify suspicious hosts.
- Analyze multiple protocols together.
- Extract Indicators of Compromise (IOCs).
- Use Wireshark statistics tools.
- Write a basic investigation report.

---

# Difficulty

⭐⭐⭐☆☆ Intermediate

---

# Estimated Time

45–60 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Labs 01–16
- Understanding of:
  - TCP
  - UDP
  - DNS
  - HTTP
  - TLS
  - Network analysis

---

# Lab Environment

| Component | Value |
|----------|-------|
| Tool | Wireshark |
| File | challenge01.pcapng |
| Analysis Type | PCAP Investigation |
| Focus | Threat Discovery |

---

# Scenario

The security team received a suspicious capture from an internal workstation.

The following information is available:

```
Incident Type:
Unknown suspicious activity

Affected Host:
192.168.56.105

Capture Time:
Unknown

Objective:
Determine what happened
```

Your task is to analyze the capture and identify suspicious behavior.

---

# Investigation Process

## Step 1 — Open the PCAP

Open:

```text
challenge01.pcapng
```

in Wireshark.

---

# Step 2 — Analyze General Statistics

Navigate:

```
Statistics

↓

Capture File Properties
```

Record:

- Capture duration
- Total packets
- File size

---

# Step 3 — Review Protocol Hierarchy

Navigate:

```
Statistics

↓

Protocol Hierarchy
```

Identify:

- Most common protocols
- Unexpected protocols
- Suspicious traffic types

---

# Step 4 — Identify Active Hosts

Navigate:

```
Statistics

↓

Endpoints
```

Analyze:

- Internal hosts
- External hosts
- Packet counts

Questions:

1. Which internal host generated the most traffic?
2. Which external IP was contacted most frequently?

---

# Step 5 — Analyze Conversations

Navigate:

```
Statistics

↓

Conversations
```

Review:

- TCP conversations
- UDP conversations

Look for:

- Long connections
- Large data transfers
- Suspicious destinations

---

# Step 6 — Investigate DNS Traffic

Apply:

```text
dns
```

Analyze:

- Requested domains
- Query frequency
- Suspicious names

Questions:

- Are any domains unusual?
- Are there repeated queries?

---

# Step 7 — Investigate HTTP Traffic

Apply:

```text
http
```

Inspect:

- Hosts
- URLs
- User-Agent values
- HTTP methods

Questions:

- Is there suspicious communication?
- Are POST requests present?

---

# Step 8 — Investigate TLS Traffic

Apply:

```text
tls
```

Analyze:

- Server Name Indication
- Certificates
- External destinations

---

# Step 9 — Follow Suspicious Streams

For suspicious communication:

```
Right Click

↓

Follow

↓

TCP Stream
```

Document:

- Source
- Destination
- Protocol
- Findings

---

# Step 10 — Extract Evidence

Create an investigation table.

| Category | Finding |
|----------|---------|
| Victim IP | |
| Suspicious IP | |
| Domain | |
| Protocol | |
| Port | |
| Evidence | |

---

# Investigation Questions

Answer the following:

---

## Question 1

What is the IP address of the main internal host?

Answer:

```
_____________
```

---

## Question 2

Which external destination appears suspicious?

Answer:

```
_____________
```

---

## Question 3

Which protocol was used?

Answer:

```
_____________
```

---

## Question 4

Was there evidence of data transfer?

Answer:

```
Yes / No

Evidence:
_____________
```

---

## Question 5

What indicator would you report?

Answer:

```
IOC:

_____________
```

---

# Useful Filters

All traffic:

```text
frame
```

DNS:

```text
dns
```

HTTP:

```text
http
```

TLS:

```text
tls
```

TCP:

```text
tcp
```

UDP:

```text
udp
```

Large packets:

```text
frame.len > 1500
```

---

# Troubleshooting

## Too Much Traffic

Start with:

```
Statistics

↓

Endpoints
```

Identify the most active hosts first.

---

## Cannot Find Suspicious Activity

Check:

- DNS queries
- External IP addresses
- HTTP requests
- TLS SNI values
- Large transfers

---

# Lab Checklist

Before completing this challenge:

- [ ] Opened PCAP file
- [ ] Reviewed statistics
- [ ] Identified active hosts
- [ ] Analyzed conversations
- [ ] Investigated DNS
- [ ] Investigated HTTP/TLS
- [ ] Followed suspicious streams
- [ ] Documented findings

---

# Challenge Report

Create a short analyst report:

```
Incident Summary:

Affected Host:

Suspicious Activity:

Evidence:

IOC:

Recommended Action:
```

---

# Bonus Challenge

Perform the same investigation without using protocol filters.

Only use:

- Endpoints
- Conversations
- Packet details

Can you still identify the suspicious activity?

---

# Key Takeaways

- PCAP analysis requires a structured investigation process.
- Statistics tools help reduce investigation time.
- Analysts combine multiple protocols to understand events.
- Evidence documentation is as important as finding the issue.
- Wireshark can support complete network investigations.

---

# Next Lab

➡ **Lab 18 — PCAP Challenge 02**

In the next challenge, you will analyze a more complex capture involving multiple hosts, encrypted traffic, and hidden indicators.