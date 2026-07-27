# Lab 18 — PCAP Challenge 02

> Investigate a complex packet capture containing multiple hosts, encrypted traffic, and hidden indicators.

---

# Overview

Advanced network investigations often involve large packet captures containing normal user activity mixed with suspicious behavior.

Analysts must separate:

- Normal communication
- Suspicious connections
- Malicious infrastructure
- Possible data theft
- Hidden attacker activity

In this challenge, you will analyze a larger PCAP file and investigate a possible security incident from start to finish.

---

# Learning Objectives

After completing this lab, you will be able to:

- Analyze complex PCAP files.
- Identify suspicious communication patterns.
- Correlate multiple protocols.
- Investigate encrypted traffic metadata.
- Extract Indicators of Compromise (IOCs).
- Create a professional incident summary.

---

# Difficulty

⭐⭐⭐⭐☆ Advanced

---

# Estimated Time

60–90 Minutes

---

# Prerequisites

- Completion of Labs 01–17
- Strong understanding of:
  - TCP
  - DNS
  - HTTP
  - TLS
  - Malware traffic
  - Blue Team analysis

---

# Lab Environment

| Component | Value |
|----------|-------|
| Tool | Wireshark |
| File | challenge02.pcapng |
| Analysis Type | Advanced PCAP Investigation |
| Focus | Threat Hunting |

---

# Scenario

The SOC team received a network capture after detecting unusual outbound traffic.

Available information:

```
Incident:

Possible compromised workstation

Affected Network:

Internal Corporate Network

Objective:

Identify attacker activity and collect evidence
```

You are responsible for analyzing the capture.

---

# Investigation Methodology

Follow a structured investigation process:

```
1. Understand Traffic

↓

2. Identify Hosts

↓

3. Find Suspicious Communication

↓

4. Analyze Protocol Details

↓

5. Extract Evidence

↓

6. Create Report
```

---

# Step 1 — Open the Capture

Open:

```text
challenge02.pcapng
```

---

# Step 2 — Analyze Capture Information

Navigate:

```
Statistics

↓

Capture File Properties
```

Record:

- Capture duration
- Packet count
- Time range

---

# Step 3 — Identify Main Hosts

Navigate:

```
Statistics

↓

Endpoints
```

Analyze:

- Most active internal hosts
- External destinations
- Packet volume

Questions:

1. Which host generated the most traffic?
2. Which external IPs are unusual?

---

# Step 4 — Analyze Conversations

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

- Long sessions
- High byte transfers
- Unknown destinations

---

# Step 5 — Investigate DNS Activity

Apply:

```text
dns
```

Analyze:

- Query names
- Query frequency
- Domain patterns

Look for:

- Random subdomains
- Suspicious domains
- Repeated lookups

---

# Step 6 — Investigate Web Traffic

Apply:

```text
http
```

Analyze:

- GET requests
- POST requests
- Host headers
- User-Agent strings

Questions:

- Is any communication suspicious?
- Are uploads occurring?

---

# Step 7 — Investigate TLS Metadata

Apply:

```text
tls
```

Analyze:

- SNI values
- Certificates
- External servers

Remember:

Encrypted traffic hides content but reveals metadata.

---

# Step 8 — Analyze Possible Command and Control

Look for:

- Periodic connections
- Fixed intervals
- Same destination
- Similar packet sizes

Example:

```
10 seconds

↓

Connection

↓

10 seconds

↓

Connection
```

This may indicate beaconing.

---

# Step 9 — Investigate Data Movement

Navigate:

```
Statistics

↓

Conversations
```

Sort by:

```
Bytes
```

Identify:

- Large outbound transfers
- Suspicious destinations

---

# Step 10 — Follow Suspicious Traffic

Use:

```
Right Click

↓

Follow

↓

TCP Stream
```

Document:

- Communication type
- Source
- Destination
- Findings

---

# Step 11 — Extract Indicators

Create an IOC list.

Example:

| Type | Value |
|------|-------|
| IP Address | |
| Domain | |
| Port | |
| Protocol | |
| URI | |
| User-Agent | |

---

# Investigation Questions

## Question 1

Which internal host appears suspicious?

```
Answer:

_____________
```

---

## Question 2

What external destination is involved?

```
Answer:

_____________
```

---

## Question 3

What protocol is used?

```
Answer:

_____________
```

---

## Question 4

Is encrypted communication present?

```
Yes / No

Evidence:

_____________
```

---

## Question 5

What behavior indicates possible malicious activity?

```
Answer:

_____________
```

---

# Useful Filters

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

Large packets:

```text
frame.len > 1500
```

POST requests:

```text
http.request.method == "POST"
```

TCP connections:

```text
tcp.flags.syn == 1
```

---

# Troubleshooting

## Too Many Packets

Start with:

```
Statistics

↓

Endpoints
```

Then investigate the most active hosts.

---

## Encrypted Traffic Only

Analyze:

- IP addresses
- SNI
- Certificates
- Timing
- Packet sizes

---

## Cannot Find Evidence

Review:

- DNS
- HTTP
- TLS
- Conversations
- Export Objects

---

# Lab Checklist

Before completing:

- [ ] Capture opened
- [ ] Hosts identified
- [ ] Conversations analyzed
- [ ] DNS investigated
- [ ] HTTP investigated
- [ ] TLS investigated
- [ ] Suspicious streams followed
- [ ] IOC list created

---

# Incident Report

Create a final report:

```
Incident:

Affected Host:

Attack Type:

Evidence:

Indicators:

Recommended Response:
```

---

# Bonus Challenge

Try solving the challenge using only:

- Statistics
- Display Filters
- Packet Details

Avoid opening every packet manually.

Can you reduce investigation time?

---

# Key Takeaways

- Complex PCAP analysis requires a structured workflow.
- Network evidence is often distributed across multiple protocols.
- Encrypted traffic still provides valuable intelligence.
- Professional analysts document findings clearly.
- Wireshark is a powerful threat hunting tool.

---

# Next Lab

➡ **Lab 19 — HTB PCAP**

In the next lab, you will analyze a Hack The Box style capture and investigate a realistic attack scenario involving reconnaissance, exploitation, and post-compromise activity.