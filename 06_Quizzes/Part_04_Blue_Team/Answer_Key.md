# Answer Key — Quiz 04 Blue Team

> Answer key and explanations for the Wireshark Blue Team quiz.

---

# Overview

This document contains:

- Correct answers
- Security explanations
- Blue Team investigation concepts

Use this file after completing the quiz to review defensive security concepts and improve network investigation skills.

---

# Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Blue Team focuses on detecting, investigating, and responding to security threats. |
| 2 | B | Reconnaissance is the information gathering phase before an attack. |
| 3 | A | Port scanning is commonly used to discover available services. |
| 4 | B | SYN packets without ACK responses can indicate SYN scanning activity. |
| 5 | A | Many incomplete TCP connections may indicate reconnaissance activity. |
| 6 | A | Port scanning identifies open ports and running services. |
| 7 | A | Brute-force attacks attempt many credentials to gain access. |
| 8 | A | Repeated failed login attempts are a common brute-force indicator. |
| 9 | A | SSH commonly operates on TCP port 22. |
| 10 | A | Malware traffic analysis examines malicious communication behavior. |
| 11 | A | C2 means Command and Control communication. |
| 12 | A | Beaconing is periodic communication from malware to a controller. |
| 13 | A | Regular communication with unknown hosts can indicate malware behavior. |
| 14 | A | IOCs help analysts identify and track malicious activity. |
| 15 | D | IP addresses, domains, and hashes can all be Indicators of Compromise. |
| 16 | A | Ransomware encrypts data and usually demands payment. |
| 17 | A | SMB is commonly abused for lateral movement and ransomware spread. |
| 18 | A | Unusual SMB activity and file transfers may indicate ransomware behavior. |
| 19 | A | DNS tunneling uses DNS queries as a covert communication channel. |
| 20 | A | Long random subdomains are common indicators of DNS tunneling. |
| 21 | A | TXT records can store additional information and may be abused. |
| 22 | A | Data exfiltration is unauthorized data transfer outside an organization. |
| 23 | A | Large outbound transfers can indicate possible data theft. |
| 24 | A | Conversations statistics help identify traffic volume and communication endpoints. |
| 25 | A | Timelines help understand the sequence of attacker actions. |
| 26 | A | Threat hunting is proactive searching for hidden threats. |
| 27 | A | Metadata reveals useful information even when traffic is encrypted. |
| 28 | A | Suspicious traffic should be investigated and preserved as evidence. |
| 29 | A | Evidence supports security findings with technical proof. |
| 30 | A | The goal is understanding incidents and improving security defenses. |

---

# Score Evaluation

| Score | Level |
|---|---|
| 90-100% | Excellent |
| 70-89% | Good |
| 50-69% | Needs Review |
| Below 50% | Repeat Blue Team Topics |

---

# Recommended Review Topics

If you answered incorrectly, review:

---

## Reconnaissance Detection

Study:

- Port scanning
- SYN scans
- Service discovery
- Network enumeration

Example filter:

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

---

## Brute Force Detection

Study:

- Authentication logs
- Repeated failed attempts
- Login patterns
- Source identification

---

## Malware Traffic Analysis

Study:

- Command and Control communication
- Beaconing behavior
- Suspicious domains
- External connections

---

## Ransomware Analysis

Study:

- SMB communication
- Lateral movement
- File transfer behavior
- Network indicators

---

## DNS Tunneling

Study:

- Long DNS queries
- Random subdomains
- TXT record abuse
- Unusual DNS volume

---

## Data Exfiltration

Study:

- Large outbound transfers
- Unknown destinations
- Traffic volume analysis
- Data movement patterns

---

# Practical Exercise

Open a suspicious PCAP file and perform an investigation.

---

## Step 1 — Identify Hosts

Check:

```text
Statistics

↓

Endpoints
```

Identify:

- Source hosts
- Destination hosts
- Suspicious external systems

---

## Step 2 — Analyze Connections

Check:

```text
Statistics

↓

Conversations
```

Review:

- Communication volume
- Frequent connections
- Unusual endpoints

---

## Step 3 — Find Suspicious Traffic

Review:

- Unknown IP addresses
- Large transfers
- Repeated connections
- Suspicious protocols

---

## Step 4 — Create IOC List

Document:

- IP addresses
- Domains
- Ports
- URLs
- Hashes

---

# Learning References

Related sections:

```text
07_Advanced_Blue_Team

↓

05_Labs / Part_04_Blue_Team

↓

04_Reference
```

---

# Next Step

Continue with:

➡ **Part 05 — PCAP Investigation Quiz**