# Lab 19 — HTB PCAP Analysis

> Analyze a realistic attack scenario by investigating reconnaissance, exploitation, and post-compromise network activity.

---

# Overview

Real-world security investigations rarely contain a single suspicious packet.

An attacker may perform multiple stages:

```
Reconnaissance

↓

Scanning

↓

Service Enumeration

↓

Exploitation

↓

Command and Control

↓

Data Transfer
```

In this lab, you will analyze a Hack The Box style PCAP capture and reconstruct the attacker’s actions using Wireshark.

Your goal is to think like both:

- A penetration tester
- A SOC analyst

---

# Learning Objectives

After completing this lab, you will be able to:

- Analyze a realistic attack timeline.
- Identify reconnaissance activity.
- Detect suspicious service access.
- Analyze exploitation-related traffic.
- Investigate post-compromise communication.
- Extract attack indicators.
- Create an incident timeline.

---

# Difficulty

⭐⭐⭐⭐⭐ Advanced

---

# Estimated Time

90–120 Minutes

---

# Prerequisites

- Completion of Labs 01–18
- Strong knowledge of:

  - TCP
  - UDP
  - DNS
  - HTTP
  - TLS
  - Port scanning
  - Malware analysis
  - Blue Team investigation

---

# Lab Environment

| Component | Value |
|----------|-------|
| Tool | Wireshark |
| File | htb_challenge.pcapng |
| Analysis Type | Attack Investigation |
| Focus | Full Attack Lifecycle |

---

# Scenario

The security team detected suspicious activity against an internal server.

You received:

```
PCAP File:

htb_challenge.pcapng
```

Your mission:

Determine:

- Who attacked the system?
- What services were targeted?
- What happened after access was gained?
- What evidence remains?

---

# Investigation Workflow

Follow the attack lifecycle:

```
1. Initial Discovery

↓

2. Service Enumeration

↓

3. Exploitation Evidence

↓

4. Post-Compromise Activity

↓

5. Data Transfer

↓

6. Reporting
```

---

# Step 1 — Open the Capture

Open:

```text
htb_challenge.pcapng
```

---

# Step 2 — Establish a Timeline

Navigate:

```
Statistics

↓

Capture File Properties
```

Record:

- Start time
- End time
- Duration

Create a timeline:

```
Time

↓

Event

↓

Evidence
```

---

# Step 3 — Identify the Attacker

Navigate:

```
Statistics

↓

Endpoints
```

Look for:

- External IP addresses
- Unusual traffic sources
- High packet counts

Document:

```
Attacker IP:

_____________
```

---

# Step 4 — Detect Reconnaissance

Apply:

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

Look for:

- Many destination ports
- Sequential scans
- Multiple connection attempts

Questions:

- Was a port scan performed?
- Which ports were targeted?

---

# Step 5 — Identify Open Services

Analyze responses:

SYN/ACK:

```text
tcp.flags.syn == 1 and tcp.flags.ack == 1
```

RST:

```text
tcp.flags.reset == 1
```

Create a service table:

| Port | Service | Status |
|------|---------|--------|
| | | |

---

# Step 6 — Analyze Application Traffic

Investigate common services:

HTTP:

```text
http
```

SSH:

```text
ssh
```

FTP:

```text
ftp
```

SMB:

```text
smb || smb2
```

Look for:

- Login attempts
- Commands
- File access
- Suspicious requests

---

# Step 7 — Investigate Exploitation

Look for:

- Abnormal requests
- Suspicious payloads
- Unexpected parameters
- Command execution attempts

Useful filters:

HTTP requests:

```text
http.request
```

POST requests:

```text
http.request.method == "POST"
```

---

# Step 8 — Analyze Post-Compromise Activity

After successful access, attackers often:

- Open reverse shells
- Download tools
- Communicate with C2 servers
- Transfer files

Investigate:

```text
tcp
```

```text
udp
```

```text
dns
```

---

# Step 9 — Investigate Data Transfer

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

Look for:

- Large outbound transfers
- Suspicious destinations
- Long sessions

---

# Step 10 — Follow Important Streams

For suspicious communication:

```
Right Click

↓

Follow

↓

TCP Stream
```

Record:

- Commands
- Responses
- Transferred data
- Evidence

---

# Step 11 — Build Attack Timeline

Complete:

| Stage | Finding |
|------|---------|
| Recon | |
| Scan | |
| Exploit | |
| Access | |
| C2 | |
| Transfer | |

---

# Investigation Questions

## Question 1

What was the attacker IP?

```
Answer:

_____________
```

---

## Question 2

Which ports were targeted?

```
Answer:

_____________
```

---

## Question 3

Which service was exploited?

```
Answer:

_____________
```

---

## Question 4

Was post-compromise communication detected?

```
Yes / No

Evidence:

_____________
```

---

## Question 5

Was data transferred?

```
Yes / No

Evidence:

_____________
```

---

# Useful Filters

Port scanning:

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

HTTP:

```text
http
```

DNS:

```text
dns
```

TLS:

```text
tls
```

SMB:

```text
smb || smb2
```

Large transfers:

```text
tcp.len > 1000
```

---

# Troubleshooting

## Too Much Data

Start with:

```
Statistics

↓

Endpoints
```

Then narrow investigation.

---

## Cannot Identify Attack

Review in order:

1. DNS
2. TCP Connections
3. HTTP
4. Services
5. Large Transfers

---

## Encrypted Traffic

Analyze:

- IP addresses
- SNI
- Certificates
- Timing
- Packet size

---

# Lab Checklist

Before completing:

- [ ] Attacker identified
- [ ] Scan activity detected
- [ ] Services identified
- [ ] Exploitation analyzed
- [ ] Post-compromise activity reviewed
- [ ] Data transfers investigated
- [ ] Timeline created
- [ ] Report completed

---

# Final Report

Write:

```
Incident Summary:

Attacker:

Target:

Attack Method:

Evidence:

Indicators:

Recommended Mitigation:
```

---

# Bonus Challenge

Perform the investigation using only:

- Statistics
- Filters
- Conversations

Avoid manually opening every packet.

How quickly can you identify the attack path?

---

# Key Takeaways

- Real attacks happen in multiple stages.
- PCAP analysis requires connecting individual events into a timeline.
- Reconnaissance patterns reveal attacker behavior.
- Post-compromise traffic often exposes attacker infrastructure.
- A good analyst focuses on evidence, not assumptions.

---

# Next Lab

➡ **Lab 20 — Final Lab**

In the final laboratory, you will perform a complete network investigation combining all skills learned throughout Wireshark Master Academy.