# Wireshark Master Academy — Labs

> Practical hands-on laboratories designed to transform Wireshark knowledge into real-world network analysis skills.

---

# Overview

The Wireshark Master Academy Labs section provides a practical environment where students apply theoretical knowledge through real packet analysis exercises.

Instead of only learning commands and protocol definitions, students investigate real network traffic, analyze communication patterns, and develop practical skills used by:

- Network Engineers
- SOC Analysts
- Incident Responders
- Penetration Testers
- Security Researchers

Each laboratory includes:

- Scenario description
- Learning objectives
- Required tools
- Step-by-step analysis
- Wireshark filters
- Investigation questions
- Challenges
- Completion checklist
- Key takeaways

---

# Learning Path

The labs progress from beginner concepts to advanced security investigations.

```text
01 — Basic Packet Capture

        ↓

02 — Web Traffic Analysis

        ↓

03 — Network Protocol Analysis

        ↓

04 — Blue Team Detection

        ↓

05 — CTF & Incident Investigation
```

---

# Lab Structure

Every laboratory follows a consistent structure:

```text
Lab

├── Overview
├── Learning Objectives
├── Difficulty
├── Estimated Time
├── Prerequisites
├── Environment Setup
├── Investigation Steps
├── Wireshark Filters
├── Challenges
├── Checklist
└── Key Takeaways
```

---

# Curriculum

## Part 01 — Basic Capture

Introduction to packet capture fundamentals and basic traffic analysis.

Topics:

- Packet capturing
- Wireshark interface
- ICMP analysis
- DNS analysis

Labs:

| Lab | Topic |
|---|---|
| 01 | First Capture |
| 02 | Ping Analysis |
| 03 | DNS Query Analysis |

---

## Part 02 — Web Analysis

Analyze how modern web applications communicate.

Topics:

- HTTP
- HTTPS
- TLS handshake
- File transfers

Labs:

| Lab | Topic |
|---|---|
| 04 | HTTP Analysis |
| 05 | HTTPS & TLS Analysis |
| 06 | File Download Analysis |

---

## Part 03 — Network Protocols

Analyze the protocols that enable network communication.

Topics:

- Ethernet
- ARP
- DHCP
- TCP
- UDP

Labs:

| Lab | Topic |
|---|---|
| 07 | ARP Analysis |
| 08 | DHCP Analysis |
| 09 | TCP Analysis |
| 10 | UDP Analysis |

---

## Part 04 — Blue Team

Develop defensive security and threat detection skills.

Topics:

- Network reconnaissance detection
- Port scan detection
- Brute-force analysis
- Malware traffic analysis
- Ransomware investigation
- DNS tunneling detection
- Data exfiltration detection

Labs:

| Lab | Topic |
|---|---|
| 11 | Port Scan Detection |
| 12 | Brute Force Detection |
| 13 | Malware Traffic Analysis |
| 14 | Ransomware Traffic Analysis |
| 15 | DNS Tunneling Detection |
| 16 | Data Exfiltration Detection |

---

## Part 05 — CTF & Investigation

Advanced packet analysis and incident investigation challenges.

Topics:

- PCAP investigation
- Threat hunting
- Attack reconstruction
- IOC extraction
- Incident reporting

Labs:

| Lab | Topic |
|---|---|
| 17 | PCAP Challenge 01 |
| 18 | PCAP Challenge 02 |
| 19 | HTB PCAP Analysis |
| 20 | Final Investigation |

---

# Required Tools

## Main Tool

```
Wireshark
```

---

## Recommended Tools

```
Kali Linux
Nmap
Hydra
VirtualBox / VMware
Metasploitable
Ubuntu Server
Windows Evaluation VM
```

---

# PCAP Files

Practice packet captures are stored in:

```
PCAP_Files/
```

These files are used throughout the laboratory exercises.

Structure:

```text
PCAP_Files

├── Basic_Capture
├── Web_Analysis
├── Network_Protocols
├── Blue_Team
└── CTF
```

---

# Difficulty Progression

| Level | Description |
|---|---|
| ⭐ | Beginner packet analysis |
| ⭐⭐ | Protocol investigation |
| ⭐⭐⭐ | Security detection |
| ⭐⭐⭐⭐ | Threat hunting |
| ⭐⭐⭐⭐⭐ | Incident response |

---

# Learning Objectives

After completing all laboratories, students will be able to:

- Capture and analyze network traffic.
- Understand common network protocols.
- Investigate suspicious communication.
- Detect reconnaissance activity.
- Analyze malicious network behavior.
- Perform PCAP-based investigations.
- Extract Indicators of Compromise (IOCs).
- Create security incident reports.

---

# Recommended Study Method

For each laboratory:

1. Read the scenario.
2. Understand the related protocol.
3. Open or capture the traffic.
4. Apply Wireshark filters.
5. Analyze packet details.
6. Complete the investigation tasks.
7. Document findings.

---

# Ethics Notice

All exercises must be performed in authorized environments.

Never analyze, scan, or access networks without permission.

The purpose of this academy is:

- Education
- Research
- Defensive security development

---

# Academy Roadmap

```text
Beginner

↓

Network Analysis

↓

Protocol Investigation

↓

Security Monitoring

↓

Threat Hunting

↓

Incident Response

↓

Professional SOC Skills
```

---

# Start Learning

Begin your journey:

➡ **Part 01 — Basic Capture**