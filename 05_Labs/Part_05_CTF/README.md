# Part 05 — CTF & Investigation

> Apply complete Wireshark knowledge to solve realistic packet analysis challenges and perform incident investigations.

---

# Overview

Real-world network investigations do not provide step-by-step instructions.

Security analysts often receive:

- Unknown PCAP files
- Limited incident information
- Suspicious network captures
- Security alerts

Their responsibility is to investigate the evidence, identify malicious activity, and explain what happened.

This section transforms previous knowledge into practical investigation skills through challenge-based laboratories.

---

# Learning Objectives

After completing this section, you will be able to:

- Investigate unknown PCAP files.
- Build attack timelines.
- Correlate multiple protocols.
- Identify attacker behavior.
- Extract Indicators of Compromise (IOCs).
- Write professional investigation reports.
- Perform complete packet-based threat analysis.

---

# Difficulty

⭐⭐⭐⭐⭐ Expert

---

# Prerequisites

Before starting this section, you should understand:

- Packet capture
- Network protocols
- TCP/IP communication
- HTTP/HTTPS
- DNS
- TLS
- Blue Team analysis
- Threat detection concepts

Recommended completion:

```text
Part 01 — Basic Capture
        |
        ↓
Part 02 — Web Analysis
        |
        ↓
Part 03 — Network Protocols
        |
        ↓
Part 04 — Blue Team
```

---

# CTF Mindset

The goal is no longer:

> "Find this packet."

The goal becomes:

> "Understand the complete story behind the traffic."

A security analyst should answer:

- Who communicated?
- What happened?
- When did it happen?
- How did the attacker operate?
- What evidence proves the activity?

---

# Labs

This section contains four advanced investigation challenges.

| Lab | Topic | Difficulty |
|---|---|---|
| 17 | PCAP Challenge 01 | ⭐⭐⭐ |
| 18 | PCAP Challenge 02 | ⭐⭐⭐⭐ |
| 19 | HTB PCAP Analysis | ⭐⭐⭐⭐⭐ |
| 20 | Final Investigation | ⭐⭐⭐⭐⭐ |

---

# Learning Path

Follow the recommended order:

```text
17 — PCAP Challenge 01
        |
        ↓
18 — PCAP Challenge 02
        |
        ↓
19 — HTB PCAP Analysis
        |
        ↓
20 — Final Investigation
```

---

# Lab 17 — PCAP Challenge 01

## Objective

Perform your first complete packet investigation.

You will analyze:

- Unknown traffic
- Suspicious hosts
- Protocol usage
- Basic indicators

Main concepts:

- PCAP investigation
- Evidence collection
- Network analysis workflow

---

# Lab 18 — PCAP Challenge 02

## Objective

Investigate a more complex network capture.

You will analyze:

- Multiple hosts
- Encrypted communication
- Suspicious patterns
- Possible malicious activity

Main concepts:

- Threat hunting
- Correlation
- Investigation methodology

---

# Lab 19 — HTB PCAP Analysis

## Objective

Analyze a realistic attack scenario.

You will investigate:

- Reconnaissance
- Port scanning
- Service discovery
- Exploitation evidence
- Post-compromise communication

Main concepts:

- Attack lifecycle
- Timeline creation
- Incident analysis

---

# Lab 20 — Final Investigation

## Objective

Complete a full security investigation from start to finish.

You will combine:

- Protocol analysis
- Threat detection
- IOC extraction
- Incident reporting

Main concepts:

- Incident response
- SOC workflow
- Professional reporting

---

# Tools Used

## Primary Tool

```
Wireshark
```

---

## Supporting Tools

```
Kali Linux
Nmap
Hydra
Network Utilities
Threat Intelligence Platforms
```

---

# Investigation Workflow

Professional analysts follow a structured approach:

```text
Receive PCAP

↓

Understand Environment

↓

Identify Hosts

↓

Analyze Protocols

↓

Find Suspicious Activity

↓

Extract Evidence

↓

Create Report
```

---

# Important Wireshark Features

## Statistics

Used for:

- Endpoints
- Conversations
- Protocol hierarchy
- Traffic volume

---

## Filters

Used for:

- Protocol isolation
- Suspicious traffic detection
- Timeline investigation

---

## Follow Stream

Used for:

- Communication reconstruction
- Payload analysis
- Conversation understanding

---

## Export Objects

Used for:

- Recovering transferred files
- HTTP object analysis

---

# PCAP Files

Challenge files are located in:

```
../../PCAP_Files/CTF/
```

Example:

```
PCAP_Files

└── CTF
    ├── challenge01.pcapng
    ├── challenge02.pcapng
    ├── htb_challenge.pcapng
    └── final_investigation.pcapng
```

---

# Investigation Report Template

Every challenge should produce a report.

## Incident Report

### Summary

Describe the event.

### Affected Hosts

List involved systems.

### Timeline

Describe attacker actions.

### Evidence

Explain packet findings.

### Indicators of Compromise

List:

- IP addresses
- Domains
- Ports
- URLs

### Recommendations

Suggest defensive actions.

---

# Expected Skills After Completion

After completing this section, you should be able to:

- Analyze unknown packet captures.
- Investigate security incidents.
- Detect attacker behavior.
- Extract meaningful evidence.
- Communicate findings professionally.

---

# Common Mistakes

## Searching Randomly

Do not inspect packets one by one.

Start with:

```text
Statistics

↓

Endpoints

↓

Conversations

↓

Protocols
```

---

## Ignoring Timeline

Always understand:

- What happened first?
- What happened next?
- What was the result?

---

## Reporting Without Evidence

Every conclusion should have:

- Packet evidence
- Protocol evidence
- Communication evidence

---

# Final Challenge

Take an unknown PCAP file.

Without instructions:

1. Identify important hosts.
2. Find suspicious activity.
3. Build a timeline.
4. Extract IOCs.
5. Write a professional report.

---

# Completion Checklist

Before completing the academy:

- [ ] PCAP challenges completed
- [ ] Attack timelines created
- [ ] Evidence documented
- [ ] IOC extraction completed
- [ ] Final investigation report written

---

# Academy Completion

Congratulations!

After completing this section, you have completed the practical side of:

# Wireshark Master Academy

Skills achieved:

- Packet Analysis
- Protocol Investigation
- Threat Hunting
- Blue Team Detection
- Incident Response
- PCAP Investigation

---

# Next Step

Continue your cybersecurity journey with:

➡ **Master Academy — Nmap**

Recommended progression:

```text
Wireshark

↓

Nmap

↓

Burp Suite

↓

SQLMap

↓

Metasploit

↓

Active Directory

↓

Privilege Escalation
```

---