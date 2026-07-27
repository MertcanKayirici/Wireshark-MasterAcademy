# Lab 15 — DNS Tunneling Detection

> Detect and analyze DNS tunneling activity by examining abnormal DNS query patterns.

---

# Overview

DNS is normally used to translate domain names into IP addresses.

However, attackers can abuse DNS to create a covert communication channel.

DNS tunneling allows attackers to:

- Send commands to malware.
- Transfer stolen information.
- Bypass some network restrictions.
- Hide communication inside normal DNS traffic.

In this lab, you will analyze simulated DNS tunneling traffic, identify suspicious DNS behavior, and detect indicators commonly used by security analysts.

---

# Learning Objectives

After completing this lab, you will be able to:

- Understand how DNS tunneling works.
- Identify abnormal DNS query patterns.
- Detect suspicious domain names.
- Analyze DNS query frequency.
- Identify possible data exfiltration.
- Use Wireshark filters for DNS investigations.

---

# Difficulty

⭐⭐⭐⭐☆ Advanced

---

# Estimated Time

45–60 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Labs 01–14
- DNS fundamentals
- DNS tunneling PCAP sample

---

# Lab Environment

| Component | Value |
|----------|-------|
| Tool | Wireshark |
| Traffic Source | Simulated DNS Tunnel PCAP |
| Protocol | DNS |
| Default Port | UDP 53 |

---

# Background

Normal DNS:

```text
User

↓

example.com

↓

DNS Server

↓

93.xxx.xxx.xxx
```

DNS tunneling:

```text
Victim

↓

Encoded Data

↓

subdomain.attacker-domain.com

↓

DNS Server

↓

Attacker Infrastructure
```

The attacker hides information inside DNS queries.

---

# Step 1 — Open the PCAP File

Open the provided capture.

Example:

```text
dns_tunnel_sample.pcapng
```

Navigate:

```text
File

↓

Open
```

---

# Step 2 — Review DNS Traffic

Apply:

```text
dns
```

Observe:

- Number of queries
- Requested domains
- Query frequency

Questions:

- Are there unusual domains?
- Are queries repeated frequently?

---

# Step 3 — Analyze Query Names

Inspect:

```text
Queries
```

Look for suspicious characteristics.

Examples:

Normal:

```
www.example.com
```

Suspicious:

```
a8fj29dk39fj20.example.com
```

Possible indicators:

- Very long subdomains
- Random characters
- Base64-like strings
- High entropy names

---

# Step 4 — Analyze Query Length

Large DNS queries may indicate encoded data.

Observe:

- Domain length
- Subdomain length
- Character patterns

Suspicious example:

```
jd83kd92kd83kd92kd83.attacker.com
```

---

# Step 5 — Analyze Query Frequency

Navigate:

```
Statistics

↓

Conversations
```

or

```
Statistics

↓

DNS
```

Look for:

- Hundreds of queries
- Repeated requests
- Short time intervals

Normal users rarely generate continuous DNS requests to one domain.

---

# Step 6 — Identify TXT Records

DNS tunneling may use TXT records.

Apply:

```text
dns.qry.type == 16
```

Look for:

- Large TXT responses
- Encoded strings
- Suspicious content

---

# Step 7 — Follow DNS Conversations

Select a suspicious DNS packet.

Analyze:

- Source IP
- Destination DNS server
- Query name
- Response

Determine:

- Which host generated the requests?
- Which domain is involved?

---

# Step 8 — Apply Detection Filters

All DNS traffic:

```text
dns
```

DNS Queries:

```text
dns.flags.response == 0
```

DNS Responses:

```text
dns.flags.response == 1
```

TXT Queries:

```text
dns.qry.type == 16
```

Long DNS Queries:

```text
dns.qry.name.len > 50
```

---

# Step 9 — Analyze Possible Data Encoding

Common encoding methods:

- Base32
- Base64
- Hexadecimal

Example:

Normal:

```
server01.company.com
```

Suspicious:

```
SGVsbG9Xb3JsZA.attacker.com
```

Encoded information may be hidden inside the subdomain.

---

# Step 10 — Identify the Victim Host

Navigate:

```
Statistics

↓

Endpoints
```

Identify:

- Internal IP generating DNS requests
- Number of requests
- Destination servers

Document:

```
Victim IP:

Suspicious Domain:

DNS Server:
```

---

# Step 11 — Save the Capture

Save the analysis:

```text
lab15_dns_tunneling_analysis.pcapng
```

---

# Troubleshooting

## No Suspicious DNS Traffic

Possible causes:

- Wrong PCAP file.
- Dataset contains normal DNS only.

---

## Domains Are Encrypted

Some modern DNS protocols use encryption:

- DoH (DNS over HTTPS)
- DoT (DNS over TLS)

In these cases, traditional DNS inspection becomes limited.

---

## Large Queries Are Not Always Malicious

Some legitimate services use long domains.

Always investigate together with:

- Frequency
- Destination
- Host behavior
- Threat intelligence

---

# Lab Checklist

Before continuing, ensure that:

- DNS queries were filtered.
- Suspicious domains were identified.
- Query length was analyzed.
- Query frequency was examined.
- TXT records were investigated.
- Victim host was identified.
- IOCs were documented.

---

# Challenge

Find the suspicious DNS domain.

Document:

- Domain name
- Source IP
- Number of queries
- Query type
- Reason for suspicion

---

# Bonus Challenge

Compare normal DNS traffic with DNS tunneling traffic.

Analyze:

| Feature | Normal DNS | DNS Tunnel |
|---------|------------|------------|
| Query Length | | |
| Frequency | | |
| Domain Pattern | | |
| Record Type | | |

What differences can be detected automatically?

---

# Blue Team Notes

Common DNS tunneling indicators:

- Extremely long subdomains.
- Random-looking domain names.
- High DNS request frequency.
- Large TXT responses.
- Continuous communication with one domain.
- High entropy DNS names.

Detection tools commonly analyze:

- Query length
- Entropy
- Domain reputation
- Request frequency
- Historical DNS behavior

---

# Key Takeaways

- DNS can be abused as a hidden communication channel.
- Abnormal DNS patterns can reveal malicious activity.
- Domain names themselves can contain valuable forensic evidence.
- Wireshark is useful for identifying DNS tunneling indicators.

---

# Next Lab

➡ **Lab 16 — Data Exfiltration Detection**

In the next lab, you will investigate suspicious outbound traffic, identify possible data theft patterns, analyze large transfers, and detect abnormal data movement from a compromised system.