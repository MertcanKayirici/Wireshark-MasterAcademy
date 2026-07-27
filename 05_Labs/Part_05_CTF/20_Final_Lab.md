# Lab 20 — Final Investigation

> Perform a complete network investigation by analyzing a real-world attack scenario using Wireshark.

---

# Overview

This final laboratory combines all skills learned throughout the Wireshark Master Academy.

You will investigate a complete security incident containing multiple attack stages:

```
Reconnaissance

↓

Network Scanning

↓

Service Discovery

↓

Web Communication

↓

Suspicious Activity

↓

Command & Control

↓

Data Transfer
```

Your mission is to analyze the provided packet capture, identify the attacker behavior, extract evidence, and prepare a professional incident report.

This lab represents a simplified version of a real SOC investigation.

---

# Learning Objectives

After completing this lab, you will be able to:

- Perform a complete PCAP investigation.
- Analyze multiple network protocols.
- Detect reconnaissance activity.
- Identify suspicious communication.
- Investigate malware-like behavior.
- Extract Indicators of Compromise.
- Build an attack timeline.
- Write a security incident report.

---

# Difficulty

⭐⭐⭐⭐⭐ Expert

---

# Estimated Time

2–3 Hours

---

# Prerequisites

Completion of:

- Lab 01 — First Capture
- Lab 02 — Ping Analysis
- Lab 03 — DNS Analysis
- Lab 04 — HTTP Analysis
- Lab 05 — HTTPS/TLS Analysis
- Lab 06 — File Download Analysis
- Lab 07 — ARP Analysis
- Lab 08 — DHCP Analysis
- Lab 09 — TCP Analysis
- Lab 10 — UDP Analysis
- Lab 11 — Port Scan Detection
- Lab 12 — Brute Force Detection
- Lab 13 — Malware Traffic Analysis
- Lab 14 — Ransomware Traffic Analysis
- Lab 15 — DNS Tunneling Detection
- Lab 16 — Data Exfiltration Detection
- Lab 17 — PCAP Challenge 01
- Lab 18 — PCAP Challenge 02
- Lab 19 — HTB PCAP

---

# Lab Environment

| Component | Value |
|----------|-------|
| Tool | Wireshark |
| File | final_investigation.pcapng |
| Analysis Type | Full Incident Response |
| Difficulty | Expert |

---

# Scenario

The security team detected unusual network activity from an internal workstation.

Available information:

```
Incident Type:

Suspected Compromise


Affected Host:

192.168.56.120


Objective:

Determine what happened and provide evidence.
```

You are the analyst responsible for the investigation.

---

# Investigation Workflow

Follow a professional investigation process:

```
Phase 1

Traffic Overview


↓

Phase 2

Host Identification


↓

Phase 3

Attack Detection


↓

Phase 4

Evidence Collection


↓

Phase 5

Incident Report
```

---

# Phase 1 — Traffic Overview

## Step 1 — Open the PCAP

Open:

```text
final_investigation.pcapng
```

---

## Step 2 — Review Capture Information

Navigate:

```
Statistics

↓

Capture File Properties
```

Record:

- Duration
- Packet count
- Capture size

---

## Step 3 — Review Protocol Distribution

Navigate:

```
Statistics

↓

Protocol Hierarchy
```

Analyze:

- TCP
- UDP
- DNS
- HTTP
- TLS
- SMB

Questions:

- Which protocols dominate the traffic?
- Are unusual protocols present?

---

# Phase 2 — Host Identification

## Step 4 — Identify Internal Hosts

Navigate:

```
Statistics

↓

Endpoints
```

Find:

- Most active internal host
- Most contacted external hosts

Document:

```
Victim Host:

_____________

External Hosts:

_____________
```

---

## Step 5 — Analyze Conversations

Navigate:

```
Statistics

↓

Conversations
```

Review:

- Packet count
- Bytes transferred
- Duration

Look for:

- Large transfers
- Persistent connections
- Suspicious destinations

---

# Phase 3 — Attack Detection

## Step 6 — Detect Reconnaissance

Apply:

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

Investigate:

- Source IP
- Target ports
- Scan pattern

---

## Step 7 — Analyze DNS Activity

Apply:

```text
dns
```

Investigate:

- Suspicious domains
- Repeated queries
- Long domain names

---

## Step 8 — Analyze Web Traffic

Apply:

```text
http
```

Review:

- Requests
- Responses
- POST operations
- File transfers

---

## Step 9 — Analyze TLS Traffic

Apply:

```text
tls
```

Inspect:

- SNI
- Certificates
- External destinations

---

## Step 10 — Investigate Possible Malware Behavior

Look for:

- Beaconing
- Periodic connections
- Unknown destinations
- Suspicious User-Agent values

---

## Step 11 — Investigate Data Transfer

Navigate:

```
Statistics

↓

Conversations
```

Sort:

```
Bytes
```

Identify:

- Large outbound transfers
- Possible exfiltration

---

# Phase 4 — Evidence Collection

Create an IOC list.

---

## IP Indicators

```
Internal IP:

_____________

External IP:

_____________
```

---

## Domain Indicators

```
Suspicious Domain:

_____________
```

---

## Network Indicators

```
Protocol:

_____________

Port:

_____________

URI:

_____________
```

---

# Attack Timeline

Create a timeline.

Example:

| Time | Event | Evidence |
|-|-|-|
| | Reconnaissance | |
| | Scan | |
| | Access Attempt | |
| | C2 Communication | |
| | Data Transfer | |

---

# Investigation Questions

## Question 1

Which host was compromised?

```
Answer:

_____________
```

---

## Question 2

What was the first suspicious activity?

```
Answer:

_____________
```

---

## Question 3

Was scanning activity detected?

```
Yes / No

Evidence:

_____________
```

---

## Question 4

Was command and control communication present?

```
Yes / No

Evidence:

_____________
```

---

## Question 5

Was data exfiltration detected?

```
Yes / No

Evidence:

_____________
```

---

# Useful Filters

TCP SYN Scan:

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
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

SMB:

```text
smb || smb2
```

Large Transfers:

```text
tcp.len > 1000
```

POST Requests:

```text
http.request.method == "POST"
```

---

# Final Incident Report

Complete the following:

```
# Incident Report


## Summary

Describe what happened.


## Affected Systems

List compromised hosts.


## Attack Timeline

Describe attacker actions.


## Indicators of Compromise

List:

- IP addresses
- Domains
- Ports
- Hashes (if available)


## Evidence

Explain packet-level findings.


## Recommendations

Suggest defensive actions.
```

---

# Final Checklist

Before completing the academy:

- [ ] PCAP analyzed
- [ ] Hosts identified
- [ ] Suspicious traffic found
- [ ] Protocols analyzed
- [ ] Timeline created
- [ ] IOC list prepared
- [ ] Incident report completed

---

# Final Challenge

Repeat the investigation from the beginning.

This time:

- Do not use predefined steps.
- Start only with the PCAP file.
- Build your own investigation workflow.

Can you identify the complete attack chain without guidance?

---

# Bonus Challenge

Export your findings as a professional SOC report.

Include:

- Executive Summary
- Technical Findings
- Evidence
- Indicators
- Mitigation Steps

---

# Key Takeaways

Congratulations!

You have completed the Wireshark Master Academy.

You can now:

- Capture network traffic.
- Analyze protocols.
- Investigate suspicious behavior.
- Detect attacks.
- Perform PCAP-based threat hunting.
- Create professional security reports.

Wireshark is not only a packet viewer.

It is a complete network investigation tool used by:

- Network Engineers
- SOC Analysts
- Incident Responders
- Penetration Testers
- Security Researchers

---

# Academy Completed 🎓

You have completed:

## Fundamentals

- Packet Capture
- Network Layers
- Protocol Analysis


## Web Analysis

- HTTP
- HTTPS
- TLS


## Network Protocols

- ARP
- DHCP
- TCP
- UDP


## Blue Team

- Port Scan Detection
- Brute Force Detection
- Malware Analysis
- Ransomware Analysis
- DNS Tunneling Detection
- Data Exfiltration Detection


## CTF & Investigation

- PCAP Challenges
- Attack Reconstruction
- Incident Response

---

# Next Step

Continue your cybersecurity journey with:

➡ **Master Academy — Nmap**

Learn:

- Host Discovery
- Port Scanning
- Service Enumeration
- OS Detection
- NSE Scripts
- Vulnerability Discovery
- Professional Reconnaissance Workflows