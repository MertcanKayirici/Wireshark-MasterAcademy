# Part 04 — DFIR

> Learn Digital Forensics and Incident Response methodologies used to collect evidence, investigate security incidents, and reconstruct attacker activity.

---

# Overview

DFIR stands for:

Digital Forensics and Incident Response

It combines two important cybersecurity disciplines:

Digital Forensics:

The process of collecting and analyzing digital evidence.

Incident Response:

The process of detecting, containing, and recovering from security incidents.

Together, DFIR helps security teams understand:

- What happened.
- How it happened.
- Who was involved.
- What evidence exists.
- How to prevent future incidents.

---

# Learning Objectives

After completing this section, students will be able to:

- Understand DFIR concepts.
- Perform digital evidence collection.
- Understand forensic investigation processes.
- Analyze system artifacts.
- Create timelines.
- Investigate attacker activity.
- Apply forensic reporting techniques.

---

# Difficulty

⭐⭐⭐⭐⭐ Expert

---

# Prerequisites

Before starting this section, students should understand:

- Incident Response fundamentals.
- Threat Hunting concepts.
- Malware analysis basics.
- Operating system fundamentals.
- Network investigation.

Recommended:

Complete:

- Part 01 — Incident Response
- Part 02 — Threat Hunting
- Part 03 — Malware Analysis

---

# What Is Digital Forensics?

Digital Forensics is the process of collecting, preserving, and analyzing digital evidence.

Evidence can come from:

- Computers
- Servers
- Mobile devices
- Network traffic
- Cloud systems

---

# DFIR Objectives

A forensic investigation aims to answer:

## What happened?

Understand the incident.

---

## When did it happen?

Create an accurate timeline.

---

## How did it happen?

Identify attacker techniques.

---

## Who was involved?

Identify:

- Users
- Systems
- Attack sources

---

## What evidence exists?

Collect technical proof.

---

# DFIR Investigation Lifecycle

A professional DFIR workflow:

Identification

↓

Collection

↓

Preservation

↓

Analysis

↓

Timeline Creation

↓

Reporting

---

# Phase 01 — Identification

The first step is understanding the incident.

Sources:

- Security alerts
- User reports
- SIEM events
- Network monitoring

---

# Investigation Questions

Examples:

What system is affected?

    Workstation-01

When did activity start?

    2026-07-27 10:00

What evidence is available?

    Logs
    Memory
    Disk image

---

# Phase 02 — Evidence Collection

Evidence collection must be performed carefully.

The goal:

Preserve information without modification.

---

# Common Evidence Sources

## Disk Evidence

Examples:

- Hard drives
- SSD images
- File systems

Used for:

- Deleted files
- Malware analysis
- User activity

---

## Memory Evidence

Examples:

- RAM dumps

Used for:

- Running processes
- Network connections
- Malware artifacts

---

## Network Evidence

Examples:

- PCAP files
- Firewall logs
- DNS logs

Used for:

- Communication analysis
- Attack reconstruction

---

## Log Evidence

Examples:

- Windows Event Logs
- Authentication logs
- Application logs

Used for:

- User activity
- System events

---

# Chain of Custody

Chain of Custody documents evidence handling.

It records:

- Who collected evidence.
- When it was collected.
- Where it was stored.
- Who accessed it.

---

# Example

Evidence:

    workstation_disk.img

Collected by:

    Analyst A

Date:

    2026-07-27

Purpose:

    Malware investigation

---

# Phase 03 — Evidence Preservation

Evidence must remain unchanged.

Important principles:

- Create copies.
- Calculate hashes.
- Document actions.

---

# Hash Verification

Hashes verify evidence integrity.

Example:

Original:

    SHA256:
    abc123

Analysis Copy:

    SHA256:
    abc123

Result:

Evidence unchanged.

---

# Phase 04 — Analysis

During analysis, investigators examine artifacts.

---

# File System Analysis

Investigate:

- Created files
- Modified files
- Deleted files
- Suspicious locations

---

# User Activity Analysis

Investigate:

- Login history
- Browser activity
- Downloads
- User actions

---

# Registry Analysis

Windows registry can reveal:

- Persistence
- Installed software
- User activity

---

# Process Analysis

Investigate:

- Running processes
- Parent-child relationships
- Suspicious execution

Example:

Normal:

    explorer.exe

    ↓

    chrome.exe

Suspicious:

    explorer.exe

    ↓

    unknown.exe

---

# Memory Forensics

Memory analysis examines volatile data.

Important information:

- Running processes
- Network connections
- Loaded modules
- Credentials

---

# Memory Investigation Questions

What processes are running?

Is there suspicious code?

Are there unknown network connections?

---

# Timeline Analysis

Timeline analysis reconstructs events chronologically.

Example:

10:00

User opens email

↓

10:05

Malicious file executed

↓

10:10

External connection created

↓

10:20

Data transfer detected

---

# Digital Artifacts

Artifacts are traces left by activity.

Examples:

## Windows Artifacts

- Event Logs
- Registry keys
- Prefetch files
- Scheduled Tasks

---

## Linux Artifacts

- System logs
- Bash history
- Cron jobs
- Authentication records

---

# DFIR Tools

## Memory Analysis

- Volatility
- Rekall

---

## Disk Analysis

- Autopsy
- FTK
- EnCase

---

## Timeline Analysis

- Plaso
- Timesketch

---

## File Analysis

- CyberChef
- YARA

---

# DFIR Investigation Example

## Scenario

A company detects suspicious administrator activity.

---

## Collection

Gather:

- Authentication logs
- Memory dump
- Disk image

---

## Analysis

Find:

- Unknown process
- Suspicious account activity
- External communication

---

## Timeline

Create:

Attack sequence

---

## Result

Identify:

Compromised administrator account.

---

# DFIR Report Structure

Professional report:

Incident Summary

↓

Evidence Collected

↓

Analysis Process

↓

Timeline

↓

Findings

↓

Indicators

↓

Recommendations

---

# Common DFIR Challenges

## Evidence Loss

Cause:

Incorrect handling.

Solution:

Proper preservation.

---

## Large Data Volume

Cause:

Too much evidence.

Solution:

Prioritize important artifacts.

---

## Anti-Forensics

Attackers may attempt:

- File deletion
- Log clearing
- Timestamp manipulation

---

# DFIR Best Practices

Always:

- Preserve evidence.
- Document every action.
- Verify integrity.
- Avoid modifying originals.
- Follow investigation procedures.

---

# Skills Developed

After completing this section, students will understand:

- Digital evidence handling.
- Forensic investigation workflow.
- Artifact analysis.
- Timeline reconstruction.
- Incident investigation reporting.

---

# Completion Goal

The goal of this section is to provide the foundation required for professional DFIR investigations and forensic analysis of real-world security incidents.