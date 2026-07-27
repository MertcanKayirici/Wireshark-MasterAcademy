# Lab 03 — DNS Query Analysis

> Capture and analyze DNS queries and responses to understand how domain names are resolved into IP addresses.

---

# Overview

Every time you visit a website, your computer must first determine the server's IP address. This process is handled by the **Domain Name System (DNS)**.

In this lab, you will capture DNS traffic while browsing the web, inspect DNS queries and responses, and analyze the information contained within DNS packets.

Understanding DNS traffic is essential for network troubleshooting, malware analysis, threat hunting, and digital forensics.

---

# Learning Objectives

After completing this lab, you will be able to:

- Generate DNS traffic.
- Capture DNS packets using Wireshark.
- Identify DNS queries and responses.
- Inspect DNS header fields.
- Understand common DNS record types.
- Apply DNS display filters.
- Troubleshoot DNS resolution issues.

---

# Difficulty

⭐☆☆☆☆ Beginner

---

# Estimated Time

15–20 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Lab 01
- Completion of Lab 02
- Internet connection

---

# Lab Environment

| Component | Value |
|----------|-------|
| Operating System | Windows / Linux / macOS |
| Tool | Wireshark |
| Protocol | DNS |
| Default Transport | UDP/53 |

---

# Background

DNS translates domain names into IP addresses.

Example:

```
www.openai.com

↓

DNS Query

↓

DNS Server

↓

104.xxx.xxx.xxx

↓

Browser connects
```

Without DNS, users would need to remember numerical IP addresses instead of domain names.

---

# Step 1 — Start Wireshark

Launch Wireshark.

Select your active network interface.

Start packet capture.

---

# Step 2 — Generate DNS Traffic

Open a web browser.

Visit several websites.

Examples:

- https://example.com
- https://openai.com
- https://github.com

Allow the pages to load completely.

---

# Step 3 — Stop Packet Capture

Return to Wireshark.

Click the **Stop** button.

---

# Step 4 — Filter DNS Packets

Apply the following display filter.

```text
dns
```

Only DNS packets should now be visible.

---

# Step 5 — Identify Queries and Responses

Look for DNS Query packets.

```
Standard Query
```

Then identify the matching response.

```
Standard Query Response
```

Each query should normally have one corresponding response.

---

# Step 6 — Inspect the DNS Header

Expand:

```
Domain Name System
```

Observe:

- Transaction ID
- Flags
- Questions
- Answer RRs
- Authority RRs
- Additional RRs

Questions:

- What is the Transaction ID?
- Is this a query or a response?
- How many answers were returned?

---

# Step 7 — Inspect the Query

Locate:

```
Queries
```

Example:

```
www.openai.com
```

Observe:

- Query Name
- Query Type
- Query Class

Typical values:

```
Type: A

Class: IN
```

---

# Step 8 — Inspect the Response

Locate:

```
Answers
```

Observe:

- Returned IP address
- TTL
- Record Type

Example:

```
A

104.xxx.xxx.xxx
```

---

# Step 9 — Examine DNS Record Types

Try visiting several websites.

Can you identify the following record types?

- A
- AAAA
- CNAME
- MX
- TXT

Not every website will return every record type.

---

# Step 10 — Apply Additional Filters

Display only DNS queries.

```text
dns.flags.response == 0
```

Display only DNS responses.

```text
dns.flags.response == 1
```

Show IPv4 records.

```text
dns.a
```

Show IPv6 records.

```text
dns.aaaa
```

---

# Step 11 — Save the Capture

Save the capture as:

```text
lab03_dns_query.pcapng
```

---

# Troubleshooting

## No DNS Packets Found

Possible causes:

- DNS responses are cached.
- Packet capture started too late.
- Incorrect display filter.

Try visiting a website you have not accessed recently.

---

## No Response Received

Possible causes:

- DNS server unavailable.
- Internet connection interrupted.
- Firewall blocking DNS.

---

## TCP Instead of UDP

Large DNS responses may use TCP instead of UDP.

This is normal behavior.

---

# Lab Checklist

Before continuing, ensure that:

- DNS packets were captured.
- Queries were identified.
- Responses were identified.
- DNS headers were inspected.
- Transaction IDs were examined.
- DNS record types were identified.
- Capture file was saved.

---

# Challenge

Visit five different websites.

Compare:

- Number of DNS queries.
- Number of responses.
- TTL values.
- IPv4 versus IPv6 records.

Which website generated the most DNS activity?

---

# Bonus Challenge

Clear your browser's DNS cache.

Capture the DNS traffic again.

Compare the number of packets before and after clearing the cache.

Can you explain the difference?

---

# Key Takeaways

- DNS translates domain names into IP addresses.
- Every query should have a matching response.
- Transaction IDs associate requests with responses.
- DNS commonly uses UDP port 53.
- Wireshark makes DNS analysis straightforward through protocol decoding and display filters.

---

# Next Lab

➡ **Lab 04 — HTTP Analysis**

In the next lab, you will capture HTTP traffic, inspect requests and responses, analyze HTTP methods, status codes, headers, and understand how web communication works before encryption is applied.