# Threat Hunting

> A structured guide explaining proactive threat discovery techniques used by security analysts to identify hidden attacker activity.

---

# Overview

Threat Hunting is a proactive cybersecurity activity where analysts search for threats that may have bypassed existing security controls.

Traditional security monitoring usually works like this:

Alert

↓

Investigation

Threat Hunting works differently:

Hypothesis

↓

Search

↓

Analysis

↓

Detection Improvement

---

# Learning Objectives

After completing this resource, students will understand:

- What threat hunting is.
- Why proactive detection is important.
- How analysts create hunting hypotheses.
- How to search for malicious behavior.
- How to use Indicators of Compromise.
- How to perform behavioral analysis.

---

# What Is Threat Hunting?

Threat Hunting is the process of actively searching an environment for hidden threats.

The goal is to find:

- Unknown malware
- Compromised accounts
- Hidden persistence
- Suspicious communication
- Attacker activity

before damage occurs.

---

# Threat Hunting Mindset

A normal monitoring approach asks:

"Did an alert happen?"

A threat hunter asks:

"Could an attacker already be inside the environment?"

---

# Reactive Security vs Threat Hunting

| Reactive Security | Threat Hunting |
|---|---|
| Waits for alerts | Searches proactively |
| Rule-based detection | Behavior-based detection |
| Known threats | Unknown threats |
| Automated response | Human investigation |

---

# Threat Hunting Lifecycle

A professional hunting process:

Create Hypothesis

↓

Collect Data

↓

Search Environment

↓

Analyze Findings

↓

Confirm Threat

↓

Improve Detection

---

# Phase 01 — Create Hypothesis

Every hunt starts with a question.

Examples:

---

## Malware Hypothesis

Question:

Could a compromised machine be communicating with a Command and Control server?

Investigation:

- Network connections
- DNS queries
- External communication

---

## Credential Abuse Hypothesis

Question:

Could an attacker be using stolen credentials?

Investigation:

- Login history
- Failed authentication
- Privileged access

---

## Persistence Hypothesis

Question:

Could malware maintain access after reboot?

Investigation:

- Startup entries
- Scheduled tasks
- Services

---

# Phase 02 — Collect Data

Threat hunters need visibility.

Important data sources:

---

# Network Data

Examples:

- PCAP files
- DNS logs
- Firewall logs
- Proxy logs
- NetFlow data

Used for:

- Communication analysis
- C2 detection
- Data movement analysis

---

# Endpoint Data

Examples:

- Process execution
- File changes
- Registry modifications
- User activity

Used for:

- Malware detection
- Persistence analysis

---

# Authentication Data

Examples:

- Login attempts
- Failed logins
- Privileged account usage

Used for:

- Account compromise detection

---

# Phase 03 — Search Environment

Threat hunters search for:

- Indicators
- Abnormal behavior
- Suspicious patterns

---

# IOC-Based Hunting

IOC means:

Indicator of Compromise

Examples:

---

## IP Address

Example:

    192.168.1.50

Used to identify:

- Malicious servers
- Suspicious connections

---

## Domain

Example:

    malicious-example.com

Used to identify:

- C2 infrastructure
- Phishing domains

---

## File Hash

Example:

    SHA256:
    a4f8c9xxxxxxxx

Used to identify:

- Known malware samples

---

# Behavioral Hunting

Attackers can change indicators.

Therefore analysts also search for behavior.

---

# Suspicious Process Example

Normal:

    chrome.exe

Suspicious:

    unknown.exe

Running from:

    C:\Users\Public\

Possible:

- Malware execution
- Unauthorized software

---

# Suspicious Network Behavior

Example:

Internal Host

↓

Unknown External Server

↓

Regular communication

Possible:

- Command and Control activity
- Malware beaconing

---

# Beaconing Detection

Beaconing is periodic communication between malware and an attacker-controlled server.

Example:

Every 60 seconds:

Host

↓

External IP

---

Indicators:

- Regular timing
- Same destination
- Repeated connections

---

# MITRE ATT&CK Framework

Threat hunters commonly use:

MITRE ATT&CK

It describes attacker techniques.

---

# Common Attack Categories

## Initial Access

How attackers enter.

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

How attackers learn about systems.

Examples:

- Network scanning
- Account discovery

---

## Exfiltration

How attackers steal data.

Examples:

- Large outbound transfers

---

# Network Threat Hunting

## DNS Hunting

Filter:

    dns

Look for:

- Suspicious domains
- Long random queries
- High query volume
- TXT record abuse

---

## HTTP Hunting

Filter:

    http

Look for:

- Suspicious URLs
- Downloads
- Unknown user agents

---

## TCP Hunting

Filter:

    tcp

Look for:

- Strange ports
- Repeated connections
- Abnormal sessions

---

# Threat Hunting Scenarios

---

# Scenario 01 — C2 Detection

Goal:

Find malware communication.

Workflow:

Suspicious Host

↓

Analyze Connections

↓

Identify Destination

↓

Check Reputation

↓

Create IOC

---

# Scenario 02 — Credential Abuse

Goal:

Find stolen account usage.

Look for:

- Impossible travel
- Unusual login times
- New devices
- Privilege changes

---

# Scenario 03 — Data Exfiltration

Goal:

Detect stolen data movement.

Look for:

- Large uploads
- Unknown destinations
- Archive transfers

---

# Threat Hunting Tools

## Network Tools

- Wireshark
- Zeek
- Suricata
- tcpdump

---

## Endpoint Tools

- Sysmon
- Velociraptor
- EDR platforms

---

## Intelligence Tools

- MITRE ATT&CK
- Threat intelligence feeds
- Malware databases

---

# Hunting Report Structure

A professional hunt report should contain:

Title

↓

Hypothesis

↓

Data Sources

↓

Investigation Process

↓

Findings

↓

Evidence

↓

Recommendations

---

# Example Threat Hunt

## Title

Suspicious DNS Communication Investigation

---

## Hypothesis

A compromised endpoint may be using DNS tunneling.

---

## Evidence

Host:

    192.168.56.20

Behavior:

    High volume DNS requests

Finding:

    Possible DNS tunneling activity

---

## Recommendation

- Block suspicious domains.
- Monitor DNS traffic.
- Investigate affected endpoint.

---

# Threat Hunting Checklist

- [ ] Hypothesis created
- [ ] Data sources identified
- [ ] Environment searched
- [ ] Findings documented
- [ ] Evidence collected
- [ ] Detection improvements created

---

# Key Takeaways

- Threat hunting is proactive security investigation.
- Analysts search for hidden threats.
- Behavior analysis is essential.
- IOC matching alone is not enough.
- Every hunt should improve security detection.

---

# Next Resource

Continue with:

PCAP_Analysis_Workflow.md