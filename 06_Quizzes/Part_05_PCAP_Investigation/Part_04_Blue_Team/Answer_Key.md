# Answer Key — Quiz 05 PCAP Investigation

> Answer key and explanations for the Wireshark PCAP Investigation quiz.

---

# Overview

This document contains:

- Correct answers
- Investigation explanations
- PCAP analysis concepts

Use this file after completing the quiz to review professional network investigation methodology and improve PCAP analysis skills.

---

# Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | PCAP analysis is used to investigate captured network communication. |
| 2 | B | Analysts should first understand the environment and capture information. |
| 3 | A | Endpoints show important hosts communicating in the capture. |
| 4 | A | Conversations display communication relationships between hosts. |
| 5 | A | Protocol Hierarchy shows protocol distribution within network traffic. |
| 6 | A | Follow Stream reconstructs communication between endpoints. |
| 7 | D | Unknown destinations, unusual ports, and abnormal traffic volume can indicate suspicious activity. |
| 8 | A | Timelines help reconstruct the sequence of events during an incident. |
| 9 | B | IOC means Indicator of Compromise. |
| 10 | D | IP addresses, domains, and hashes can all be Indicators of Compromise. |
| 11 | A | Endpoint analysis helps identify important communication sources and destinations. |
| 12 | A | Large outbound transfers may indicate possible data exfiltration. |
| 13 | A | Conversations provide detailed host-to-host communication analysis. |
| 14 | A | Timing analysis helps identify patterns such as malware beaconing. |
| 15 | A | Beaconing is periodic communication commonly used by malware. |
| 16 | A | Encrypted traffic still contains useful metadata for investigation. |
| 17 | A | TLS traffic exposes information such as IP addresses and timing patterns. |
| 18 | A | IOCs help security teams detect and track threats. |
| 19 | A | Investigations require documenting evidence and technical findings. |
| 20 | A | Structured investigation is more effective than random packet inspection. |
| 21 | A | A common workflow is evidence collection, analysis, findings, and reporting. |
| 22 | A | Export Objects allows analysts to recover transferred files from captures. |
| 23 | A | Packet evidence provides technical proof for security conclusions. |
| 24 | A | Repeated communication with suspicious hosts may indicate C2 activity. |
| 25 | A | Attack reconstruction explains how an incident occurred step-by-step. |
| 26 | A | Attackers may use multiple protocols during different attack stages. |
| 27 | A | Incident reports communicate findings and recommended actions. |
| 28 | A | IOC lists commonly contain IPs, domains, ports, and hashes. |
| 29 | A | The goal of PCAP investigation is understanding activity and identifying threats. |
| 30 | A | A professional investigation should produce a documented report. |

---

# Score Evaluation

| Score | Level |
|---|---|
| 90-100% | Excellent |
| 70-89% | Good |
| 50-69% | Needs Review |
| Below 50% | Repeat PCAP Investigation Topics |

---

# Recommended Review Topics

If you answered incorrectly, review:

---

## PCAP Investigation Workflow

Study:

- Evidence collection
- Traffic overview
- Endpoint analysis
- Communication analysis
- Timeline creation
- Incident reporting

---

## Wireshark Statistics

Review:

---

### Endpoints

Used for:

- Finding active hosts
- Identifying important systems
- Discovering suspicious communication sources

---

### Conversations

Used for:

- Host communication analysis
- Traffic volume comparison
- Suspicious connection detection

---

### Protocol Hierarchy

Used for:

- Understanding protocol usage
- Finding unusual protocols
- Investigating abnormal traffic patterns

---

## IOC Extraction

Review:

Common indicators:

- IP addresses
- Domains
- URLs
- Ports
- File hashes

---

## Attack Timeline

A timeline should include:

```text
Initial Activity

↓

Suspicious Communication

↓

Attack Actions

↓

Data Movement

↓

Final Impact
```

---

# Practical Exercise

Open an unknown PCAP file.

Perform:

---

## Step 1 — Initial Analysis

Check:

```text
Statistics

↓

Capture File Properties
```

Record:

- Capture duration
- Packet count
- File size

---

## Step 2 — Identify Hosts

Check:

```text
Statistics

↓

Endpoints
```

Find:

- Most active hosts
- Suspicious external addresses
- Important communication endpoints

---

## Step 3 — Analyze Communication

Check:

```text
Statistics

↓

Conversations
```

Look for:

- Large transfers
- Repeated connections
- Unknown destinations
- Unusual communication patterns

---

## Step 4 — Extract Evidence

Create:

```text
IOC List
```

Include:

- IP addresses
- Domains
- Ports
- URLs
- Hashes

---

# Final Recommendation

A strong PCAP analyst does not only find packets.

A strong analyst explains:

- What happened
- How it happened
- Who was involved
- What evidence proves it
- How to prevent future incidents

---

# Learning References

Related sections:

```text
05_Labs / Part_05_CTF_Investigation

↓

07_Advanced_Blue_Team

↓

04_Reference
```

---

# Next Step

Continue with:

➡ **Part 06 — Final Exam**