# Part 02 — Threat Hunting

> Learn how security analysts proactively search for hidden threats, suspicious behavior, and attacker activity inside an environment.

---

# Overview

Threat Hunting is a proactive security process where analysts search for threats that may not have triggered existing security alerts.

Traditional security monitoring depends on:

Alerts

↓

Investigation

Threat Hunting focuses on:

Hypothesis

↓

Search

↓

Analysis

↓

Detection Improvement

---

# Learning Objectives

After completing this section, students will be able to:

- Understand threat hunting concepts.
- Create investigation hypotheses.
- Search for suspicious activity.
- Analyze Indicators of Compromise.
- Perform behavioral analysis.
- Use threat intelligence during investigations.
- Improve security detection capabilities.

---

# Difficulty

⭐⭐⭐⭐☆ Advanced

---

# Prerequisites

Before starting this section, students should understand:

- Networking fundamentals
- TCP/IP protocols
- Wireshark analysis
- Incident response basics
- Security monitoring concepts

Recommended:

Complete:

Part 01 — Incident Response

---

# What Is Threat Hunting?

Threat Hunting is the process of actively searching for malicious activity inside an environment.

The goal is to discover:

- Hidden attackers
- Malware infections
- Compromised accounts
- Unauthorized access
- Data theft activity

before major damage occurs.

---

# Threat Hunting Mindset

A normal monitoring approach asks:

"Did a security alert happen?"

A threat hunter asks:

"Could an attacker already exist in the environment?"

---

# Threat Hunting Lifecycle

A professional hunting workflow:

Create Hypothesis

↓

Collect Data

↓

Search Environment

↓

Analyze Results

↓

Confirm Threat

↓

Improve Detection

---

# Section Topics

## Threat Hunting Fundamentals

Learn:

- Reactive vs proactive security
- Hunting methodology
- Investigation mindset
- Threat discovery process

---

## Data Collection

Learn how analysts collect:

- Network traffic
- Endpoint data
- Authentication logs
- Security events

---

## IOC Hunting

Learn how to search using:

- IP addresses
- Domains
- URLs
- File hashes

---

## Behavioral Hunting

Learn how to identify:

- Suspicious processes
- Abnormal communication
- Persistence methods
- Attacker behavior

---

## Threat Intelligence

Learn how intelligence supports:

- Investigation
- Detection
- Attribution
- Response

---

# Threat Hunting Approaches

## IOC-Based Hunting

Uses known indicators.

Examples:

IP Address:

192.168.1.50

Domain:

malicious-example.com

Hash:

SHA256 value

---

## Behavior-Based Hunting

Focuses on attacker actions.

Examples:

- Unusual login behavior
- Suspicious PowerShell usage
- Abnormal network connections
- Unexpected file execution

---

# Common Hunting Scenarios

## Scenario 01 — Command and Control Detection

Goal:

Find malware communication.

Workflow:

Suspicious Host

↓

Network Analysis

↓

Identify External Server

↓

Validate Indicator

↓

Create Detection Rule

---

## Scenario 02 — Credential Abuse

Goal:

Detect compromised accounts.

Look for:

- Multiple failed logins
- Unusual locations
- Privilege escalation
- Abnormal access times

---

## Scenario 03 — Data Exfiltration

Goal:

Detect stolen data movement.

Look for:

- Large outbound traffic
- Unknown destinations
- Archive transfers
- Unusual protocols

---

# Tools Used

## Network Tools

- Wireshark
- Zeek
- tcpdump
- Suricata

---

## Endpoint Tools

- Sysmon
- Velociraptor
- EDR platforms

---

## Intelligence Sources

- MITRE ATT&CK
- Threat intelligence platforms
- Malware databases

---

# MITRE ATT&CK Integration

Threat hunters use MITRE ATT&CK to understand attacker behavior.

Common techniques:

## Initial Access

How attackers enter systems.

Examples:

- Phishing
- Exploitation

---

## Execution

How attackers run code.

Examples:

- Scripts
- Malicious programs

---

## Persistence

How attackers maintain access.

Examples:

- Services
- Scheduled tasks

---

## Discovery

How attackers learn about environments.

Examples:

- Network scanning
- Account discovery

---

## Exfiltration

How attackers steal information.

Examples:

- Data transfer
- Cloud uploads

---

# Hunting Example

## Hypothesis

A compromised workstation may communicate with a Command and Control server.

---

## Investigation

Check:

- DNS requests
- External connections
- Network frequency
- Destination reputation

---

## Finding

Example:

Host:

192.168.56.20

Behavior:

Repeated HTTPS connections every 60 seconds.

Result:

Possible C2 communication.

---

# Threat Hunting Report

A professional hunt report should contain:

Title

↓

Hypothesis

↓

Data Sources

↓

Investigation Steps

↓

Findings

↓

Evidence

↓

Recommendations

---

# Skills Developed

After completing this section:

Students will understand:

- Proactive threat detection
- Security investigation methods
- IOC analysis
- Behavioral detection
- Threat intelligence usage

---

# Completion Goal

The goal of this section is to develop the ability to think like a threat hunter and discover malicious activity before traditional security controls detect it.