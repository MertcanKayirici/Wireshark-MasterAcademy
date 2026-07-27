# Security Reporting

> A structured guide for creating professional security reports used in SOC operations, incident response, threat hunting, and digital forensics investigations.

---

# Overview

A security investigation is not complete when a threat is discovered.

Security professionals must communicate their findings clearly.

A security report explains:

- What happened.
- When it happened.
- How it happened.
- What evidence was discovered.
- What actions were taken.
- How future incidents can be prevented.

Professional reporting is a critical skill for:

- SOC Analysts
- Incident Responders
- Threat Hunters
- DFIR Analysts
- Security Engineers

---

# Learning Objectives

After completing this resource, students will understand:

- Why security reporting is important.
- How to structure an incident report.
- How to document evidence.
- How to write technical findings.
- How to create recommendations.
- How to communicate security incidents professionally.

---

# Why Security Reporting Matters

A good security report provides:

## Evidence

Reports document technical proof.

Examples:

- Logs
- PCAP files
- Screenshots
- File hashes
- Network indicators

---

## Communication

Different audiences require different information.

Technical teams need:

- Detailed analysis
- Evidence
- Indicators
- Technical actions

Management needs:

- Impact
- Risk
- Business consequences
- Recommendations

---

## Future Improvement

Reports help organizations improve:

- Detection rules
- Security controls
- Response procedures
- Employee awareness

---

# Report Structure

A professional incident report usually contains:

Incident Report

↓

Executive Summary

↓

Incident Overview

↓

Timeline

↓

Technical Analysis

↓

Evidence

↓

Impact Assessment

↓

Indicators of Compromise

↓

Mitigation Actions

↓

Recommendations

---

# Section 01 — Executive Summary

## Overview

The executive summary provides a short explanation of the incident.

It should answer:

- What happened?
- When did it happen?
- What systems were affected?
- What was the impact?

---

# Example

Incident:

Malware infection detected on an employee workstation.

Summary:

A suspicious executable file was identified on an internal workstation. Investigation revealed communication with an external server. The affected system was isolated and indicators were collected.

---

# Section 02 — Incident Overview

This section contains basic incident information.

Example:

Incident ID:

    INC-2026-001

Date:

    2026-07-27

Severity:

    High

Category:

    Malware Infection

Affected System:

    Workstation-01

---

# Incident Categories

Common categories:

| Category | Example |
|---|---|
| Malware | Trojan infection |
| Phishing | Credential theft |
| Unauthorized Access | Account compromise |
| Data Breach | Information exposure |
| Network Attack | Exploitation attempt |
| Ransomware | File encryption |

---

# Section 03 — Timeline

A timeline explains the order of events.

Example:

    10:15

    Suspicious email received

    ↓

    10:20

    Malicious file executed

    ↓

    10:25

    External communication detected

    ↓

    10:40

    System isolated

---

# Why Timeline Is Important

Timeline analysis helps answer:

- When did the attack begin?
- What happened first?
- What actions did the attacker perform?
- How long was the system compromised?

---

# Section 04 — Technical Analysis

This section contains investigation details.

Include:

- Network analysis
- Log analysis
- Malware findings
- System artifacts

---

# Technical Finding Example

Finding:

Suspicious external communication detected.

Evidence:

Source:

    192.168.1.25

Destination:

    185.xx.xx.xx

Protocol:

    HTTPS

Observation:

Repeated connections every 60 seconds.

Conclusion:

Possible Command and Control communication.

---

# Section 05 — Evidence Documentation

Evidence must be recorded clearly.

---

# Network Evidence

Example:

Source IP:

    192.168.1.25

Destination IP:

    185.xx.xx.xx

Port:

    443

Protocol:

    TLS

---

# File Evidence

Example:

Filename:

    suspicious.exe

Hash:

    SHA256: abc123xxxx

Location:

    C:\Users\Public\

---

# PCAP Evidence

Example:

File:

    incident_capture.pcapng

Tool:

    Wireshark

Finding:

    Suspicious DNS communication

---

# Section 06 — Indicators of Compromise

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

Identify suspicious communication.

---

## URL

Example:

    malicious-domain.com/file.exe

Purpose:

Identify malicious resources.

---

## File Hash

Example:

    SHA256:
    abc123xxxx

Purpose:

Identify malware samples.

---

# IOC Table Example

| Type | Value | Description |
|---|---|---|
| IP | 185.xx.xx.xx | Possible C2 Server |
| Domain | evil-domain.com | Suspicious Domain |
| Hash | abc123 | Malware File |

---

# Section 07 — Impact Assessment

This section explains the effect of the incident.

Questions:

- Which systems were affected?
- Was data accessed?
- Was business operation affected?
- Is additional investigation required?

---

# Example

Impact:

One workstation was compromised.

No evidence of data exfiltration was found.

Additional monitoring is recommended.

---

# Section 08 — Mitigation Actions

Document completed actions.

Example:

Completed:

- Host isolated.
- Malicious file removed.
- Password reset performed.
- IOC blocked.

---

# Section 09 — Recommendations

Recommendations improve future security.

---

# Detection Improvements

Examples:

- Create SIEM rules.
- Monitor suspicious DNS activity.
- Improve endpoint visibility.

---

# Security Improvements

Examples:

- Enable MFA.
- Patch vulnerable systems.
- Improve backup strategy.
- Train users.

---

# Technical Report vs Executive Report

## Technical Report

Audience:

- SOC Analysts
- Security Engineers
- Incident Responders

Contains:

- Detailed evidence
- Logs
- Technical analysis
- Investigation steps

---

## Executive Report

Audience:

- Management
- Decision makers

Contains:

- Incident summary
- Business impact
- Risk
- Recommendations

---

# Example Complete Report

## Title

Suspicious DNS Communication Investigation

---

## Summary

A workstation generated abnormal DNS requests. Analysis identified possible DNS tunneling behavior.

---

## Evidence

Host:

    192.168.56.20

Activity:

    High volume DNS queries

Finding:

    Possible hidden communication channel

---

## Recommendation

- Monitor DNS traffic.
- Block malicious domains.
- Investigate affected endpoint.

---

# Reporting Best Practices

A professional report should be:

## Clear

Information should be understandable.

---

## Accurate

Only confirmed findings should be included.

---

## Evidence-Based

Every conclusion should have supporting evidence.

---

## Actionable

Recommendations should improve security.

---

# Common Reporting Mistakes

Avoid:

- Unsupported assumptions.
- Missing evidence.
- Unclear timelines.
- Excessive technical complexity.
- Missing recommendations.

---

# Reporting Checklist

Before completing a report:

- [ ] Incident summary created.
- [ ] Timeline documented.
- [ ] Evidence collected.
- [ ] IOCs listed.
- [ ] Impact analyzed.
- [ ] Actions documented.
- [ ] Recommendations provided.

---

# Key Takeaways

- Reporting is a core security skill.
- Evidence makes investigations reliable.
- Good reports connect technical details with business impact.
- Documentation improves future response.
- Professional analysts must communicate clearly.

---

# Resource Completion

The Blue Team Resources section is now complete.

Continue with:

Part_01_Incident_Response