# Part 04 — Blue Team

> Detect, investigate, and analyze malicious network activity using Wireshark.

---

# Overview

Network traffic analysis is one of the most important skills for defensive security professionals.

Attackers leave traces during every stage of an attack:

- Reconnaissance
- Authentication attempts
- Malware communication
- Data movement
- Command and Control activity

This section focuses on analyzing network traffic from a **Blue Team perspective**.

Students will learn how to identify suspicious behavior, investigate incidents, and extract Indicators of Compromise (IOCs).

---

# Learning Objectives

After completing this section, you will be able to:

- Detect network reconnaissance.
- Identify port scanning activity.
- Analyze brute-force attacks.
- Investigate malware communication.
- Detect ransomware-related traffic.
- Identify DNS tunneling.
- Analyze possible data exfiltration.
- Create security investigation reports.

---

# Difficulty

⭐⭐⭐☆☆ Intermediate → Advanced

---

# Prerequisites

Before starting this section, you should understand:

- Packet capture
- TCP/IP protocols
- DNS
- HTTP/HTTPS
- TCP and UDP
- Wireshark filters

Recommended completion:

```text
Part 01 — Basic Capture
        |
        ↓
Part 02 — Web Analysis
        |
        ↓
Part 03 — Network Protocols
```

---

# Blue Team Mindset

The goal is not only to answer:

> "What packet is this?"

The goal is to answer:

> "What happened on the network?"

A Blue Team analyst asks:

- Who communicated?
- Where did the traffic go?
- Why did this communication happen?
- Is this behavior normal?
- Is there evidence of compromise?

---

# Labs

This section contains six defensive security laboratories.

| Lab | Topic | Difficulty |
|---|---|---|
| 11 | Port Scan Detection | ⭐⭐⭐ |
| 12 | Brute Force Detection | ⭐⭐⭐ |
| 13 | Malware Traffic Analysis | ⭐⭐⭐⭐ |
| 14 | Ransomware Traffic Analysis | ⭐⭐⭐⭐ |
| 15 | DNS Tunneling Detection | ⭐⭐⭐⭐ |
| 16 | Data Exfiltration Detection | ⭐⭐⭐⭐ |

---

# Learning Path

Follow the recommended order:

```text
11 — Port Scan Detection
        |
        ↓
12 — Brute Force Detection
        |
        ↓
13 — Malware Traffic Analysis
        |
        ↓
14 — Ransomware Analysis
        |
        ↓
15 — DNS Tunneling Detection
        |
        ↓
16 — Data Exfiltration Detection
```

The difficulty increases as you progress.

---

# Lab 11 — Port Scan Detection

## Objective

Detect reconnaissance activity performed by attackers.

You will analyze:

- Nmap scans
- TCP SYN behavior
- Open ports
- Closed ports
- Scanning patterns

Main concepts:

- Reconnaissance
- Network discovery
- Attack preparation

---

# Lab 12 — Brute Force Detection

## Objective

Identify repeated authentication attempts.

You will analyze:

- SSH attacks
- FTP attacks
- HTTP login attempts
- Failed authentication patterns

Main concepts:

- Credential attacks
- Automated behavior
- Authentication monitoring

---

# Lab 13 — Malware Traffic Analysis

## Objective

Investigate malicious communication patterns.

You will analyze:

- Command and Control traffic
- Beaconing
- Suspicious DNS
- HTTP/TLS communication

Main concepts:

- Malware behavior
- IOC extraction
- Threat hunting

---

# Lab 14 — Ransomware Traffic Analysis

## Objective

Analyze ransomware-related network activity.

You will investigate:

- C2 communication
- SMB traffic
- Suspicious transfers
- Encryption-related indicators

Main concepts:

- Incident response
- Malware investigation
- Attack impact analysis

---

# Lab 15 — DNS Tunneling Detection

## Objective

Detect DNS abuse used as a hidden communication channel.

You will analyze:

- Long DNS queries
- Random subdomains
- TXT records
- Suspicious domains

Main concepts:

- Covert channels
- Data exfiltration
- DNS security

---

# Lab 16 — Data Exfiltration Detection

## Objective

Identify unauthorized data transfer.

You will analyze:

- Large outbound transfers
- Suspicious uploads
- External communication
- Data movement patterns

Main concepts:

- Data loss prevention
- Network monitoring
- Incident investigation

---

# Tools Used

## Primary Tool

```
Wireshark
```

---

## Supporting Tools

```
Nmap
Hydra
Kali Linux
Metasploit
Virtual Machines
Threat Intelligence Sources
```

---

# Important Wireshark Filters

## Detect SYN Scans

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

---

## Failed Connections

```text
tcp.flags.reset == 1
```

---

## SSH Traffic

```text
tcp.port == 22
```

---

## FTP Traffic

```text
tcp.port == 21
```

---

## DNS Investigation

```text
dns
```

---

## Suspicious HTTP Uploads

```text
http.request.method == "POST"
```

---

## Large Data Transfers

```text
tcp.len > 1000
```

---

## TLS Analysis

```text
tls
```

---

# PCAP Files

Practice captures are located in:

```
../../PCAP_Files/Blue_Team/
```

Example:

```
PCAP_Files

└── Blue_Team
    ├── nmap_scan.pcapng
    ├── brute_force.pcapng
    ├── malware_analysis.pcapng
    ├── ransomware.pcapng
    ├── dns_tunnel.pcapng
    └── data_exfiltration.pcapng
```

---

# Expected Skills After Completion

After completing this section, you should be able to:

- Recognize attacker behavior.
- Analyze suspicious traffic.
- Perform basic threat hunting.
- Extract IOCs.
- Build attack timelines.
- Write security findings.

---

# SOC Investigation Workflow

A typical investigation:

```text
Alert

↓

Collect Evidence

↓

Analyze Traffic

↓

Identify Threat

↓

Extract IOC

↓

Report Findings

↓

Take Action
```

---

# Common Mistakes

## Looking Only at Payloads

Modern attacks often use encryption.

Always analyze:

- Metadata
- Timing
- Frequency
- Destinations
- Packet size

---

## Assuming All Strange Traffic Is Malicious

Always compare against:

- Normal behavior
- User activity
- Application requirements

---

## Ignoring Context

A single packet rarely proves an attack.

Analyze the complete communication flow.

---

# Mini Challenge

Take a suspicious PCAP.

Identify:

1. Source host
2. Destination host
3. Protocol
4. Suspicious behavior
5. Possible IOC

Write a short SOC analyst note.

---

# Completion Checklist

Before continuing:

- [ ] Port scans detected
- [ ] Brute-force behavior analyzed
- [ ] Malware traffic investigated
- [ ] Ransomware behavior studied
- [ ] DNS tunneling analyzed
- [ ] Data exfiltration investigated
- [ ] IOC reports created

---

# Next Section

Continue with:

➡ **Part 05 — CTF & Investigation**

You will solve realistic packet analysis challenges:

- PCAP investigations
- Attack reconstruction
- Threat hunting scenarios
- Final incident response exercise

---