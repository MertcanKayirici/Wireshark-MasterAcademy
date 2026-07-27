# PCAP Analysis Workflow

> A structured workflow for analyzing packet captures during security investigations, threat hunting activities, and incident response operations.

---

# Overview

PCAP (Packet Capture) analysis is one of the most important skills for network security professionals.

A PCAP file contains captured network communication and can provide evidence about:

- Malware activity
- Unauthorized access
- Data exfiltration
- Command and Control communication
- Suspicious network behavior

Professional analysts do not analyze packets randomly.

They follow a structured investigation methodology.

---

# Learning Objectives

After completing this resource, students will understand:

- How to prepare PCAP evidence.
- How to perform initial traffic analysis.
- How to identify important hosts.
- How to analyze network conversations.
- How to extract Indicators of Compromise.
- How to create investigation findings.

---

# What Is a PCAP File?

PCAP means:

Packet Capture

A PCAP file contains:

- Source information
- Destination information
- Protocol data
- Packet timestamps
- Communication details

Example:

Internal Host

↓

External Server

↓

Network Communication

---

# PCAP Investigation Workflow

A professional workflow:

Evidence Collection

↓

Initial Analysis

↓

Identify Important Hosts

↓

Analyze Communication

↓

Investigate Suspicious Activity

↓

Extract IOCs

↓

Create Report

---

# Phase 01 — Evidence Collection

## Overview

Before analyzing a capture, evidence must be preserved.

The original file should remain unchanged.

---

# Evidence Handling Principles

Always:

- Preserve original files.
- Create analysis copies.
- Record timestamps.
- Document actions.

Example:

Original:

    incident_capture.pcapng

Working Copy:

    incident_capture_analysis.pcapng

---

# Evidence Sources

PCAP files may come from:

- Network sensors
- IDS systems
- Security monitoring tools
- Incident investigations
- Lab environments

---

# Phase 02 — Initial PCAP Analysis

The first step is understanding the capture.

Important information:

- Capture duration
- Packet count
- File size
- Protocol distribution

---

# Wireshark Capture Information

Navigate:

Statistics

↓

Capture File Properties

Review:

- Start time
- End time
- Packet count
- Data size

---

# Initial Questions

## How long is the capture?

Example:

    Duration:
    30 minutes

---

## How much traffic exists?

Example:

    Packets:
    75000

---

## Which protocols appear?

Example:

    TCP
    DNS
    HTTP
    TLS

---

# Phase 03 — Identify Important Hosts

The next step is finding important systems.

Use:

Statistics

↓

Endpoints

---

# Endpoint Analysis

Look for:

- Internal systems
- External destinations
- High traffic hosts
- Unknown addresses

Example:

    Internal Host

    192.168.56.20

    ↓

    External Server

    185.xx.xx.xx

---

# Important Host Indicators

Suspicious examples:

- Unknown external communication
- Large traffic volume
- Repeated connections
- Unusual ports

---

# Phase 04 — Conversation Analysis

Use:

Statistics

↓

Conversations

---

# What Are Conversations?

A conversation represents communication between two endpoints.

Example:

    192.168.1.20

    ↓

    8.8.8.8

    Protocol:

    DNS

---

# Conversation Investigation

Look for:

## Large Data Transfer

Example:

    Internal Host

    ↓

    External Server

    2 GB Upload

Possible:

- Data exfiltration
- Unauthorized transfer

---

## Repeated Communication

Example:

    Every 60 seconds

    Internal Host

    ↓

    Unknown Server

Possible:

- Malware beaconing
- C2 communication

---

# Phase 05 — Protocol Analysis

Different protocols provide different evidence.

---

# DNS Analysis

Filter:

    dns

Look for:

- Suspicious domains
- Random subdomains
- Large queries
- TXT records

Example:

    a83jd92k.example.com

Possible:

    DNS tunneling

---

# HTTP Analysis

Filter:

    http

Analyze:

- URLs
- HTTP methods
- User-Agent
- Downloads
- POST requests

---

# TLS Analysis

Filter:

    tls

Analyze:

- Certificates
- Domains
- TLS versions
- Communication patterns

Important:

Encrypted traffic hides content but metadata remains visible.

---

# TCP Analysis

Filter:

    tcp

Analyze:

- Connections
- Flags
- Ports
- Retransmissions

---

# Phase 06 — Follow Network Streams

When suspicious traffic is found:

Use:

Right Click Packet

↓

Follow

↓

TCP Stream

---

# Why Follow Streams?

It helps analysts:

- Reconstruct conversations.
- Understand exchanged data.
- Identify attacker behavior.

---

# Example

Captured communication:

Client

↓

HTTP Request

↓

Server

↓

HTTP Response

---

Finding:

Possible malicious download.

---

# Phase 07 — IOC Extraction

IOC means:

Indicator of Compromise

---

# IOC Types

## IP Address

Example:

    185.xx.xx.xx

Purpose:

Identify malicious infrastructure.

---

## Domain

Example:

    malicious-domain.com

Purpose:

Identify suspicious services.

---

## URL

Example:

    /download/file.exe

Purpose:

Identify malicious resources.

---

## File Hash

Example:

    SHA256:
    abc123xxxx

Purpose:

Identify known malware.

---

# IOC Extraction Process

Suspicious Activity

↓

Collect Indicator

↓

Verify Information

↓

Document Finding

---

# Example IOC Record

Type:

    Domain

Value:

    malicious-example.com

Reason:

    Possible C2 Communication

Evidence:

    DNS queries found in PCAP

---

# Phase 08 — Timeline Creation

Timeline analysis helps understand attacker actions.

Example:

    10:15

    DNS request detected

    ↓

    10:20

    External connection created

    ↓

    10:25

    File downloaded

    ↓

    10:30

    Malware communication started

---

# PCAP Investigation Scenarios

## Malware Investigation

Workflow:

Suspicious Host

↓

Analyze Connections

↓

Find C2 Communication

↓

Extract IOC

---

## Data Exfiltration Investigation

Workflow:

Large Upload

↓

Identify Destination

↓

Analyze Protocol

↓

Determine Data Transfer

---

## Credential Theft Investigation

Workflow:

Authentication Traffic

↓

Analyze Login Attempts

↓

Identify Compromised Account

---

# Common Tools

## Network Analysis

- Wireshark
- tcpdump
- Zeek

---

## Threat Intelligence

- VirusTotal
- Malware databases
- IOC platforms

---

## Investigation Platforms

- SIEM
- TheHive
- MISP

---

# Professional PCAP Checklist

Before completing analysis:

- [ ] Original evidence preserved
- [ ] Capture information reviewed
- [ ] Important hosts identified
- [ ] Conversations analyzed
- [ ] Protocols investigated
- [ ] Suspicious activity documented
- [ ] IOCs extracted
- [ ] Report created

---

# Key Takeaways

- PCAP analysis requires a structured workflow.
- Evidence preservation is critical.
- Network traffic reveals attacker behavior.
- Encrypted traffic still provides valuable metadata.
- IOC extraction connects technical findings with threat intelligence.

---

# Next Resource

Continue with:

Reporting.md