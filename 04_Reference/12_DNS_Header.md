# DNS Header

Reference Guide

---

# Overview

The **Domain Name System (DNS)** translates human-readable domain names into IP addresses.

Every DNS message begins with a **12-byte header** containing metadata about the query or response. This header identifies the transaction, specifies the message type, and indicates how many records are included.

Understanding the DNS header is essential for:

- Packet Analysis
- Network Troubleshooting
- Malware Analysis
- Threat Hunting
- Digital Forensics
- Penetration Testing

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand every DNS header field
- Differentiate DNS queries and responses
- Interpret DNS flags
- Analyze DNS traffic in Wireshark
- Troubleshoot DNS resolution issues

---

# DNS Message Structure

```
+----------------------+
| DNS Header           |
+----------------------+
| Question Section     |
+----------------------+
| Answer Section       |
+----------------------+
| Authority Section    |
+----------------------+
| Additional Section   |
+----------------------+
```

---

# DNS Header Layout

```
0                   1                   2                   3
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Transaction ID                                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Flags                 | Questions                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Answer RRs            | Authority RRs                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Additional RRs                                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

---

# DNS Header Fields

| Field | Size | Description |
|--------|------|-------------|
| Transaction ID | 16 bits | Matches requests and responses |
| Flags | 16 bits | Query/Response information |
| Questions | 16 bits | Number of questions |
| Answer RRs | 16 bits | Number of answer records |
| Authority RRs | 16 bits | Number of authority records |
| Additional RRs | 16 bits | Number of additional records |

Total header size:

```
12 Bytes
```

---

# Transaction ID

Each DNS request receives a unique identifier.

Example:

```
0x5A3C
```

The response uses the same Transaction ID to match the original request.

---

# DNS Flags

The Flags field contains several control bits.

```
QR

Opcode

AA

TC

RD

RA

Z

RCODE
```

---

# QR (Query/Response)

Determines the message type.

| Value | Meaning |
|--------|---------|
| 0 | Query |
| 1 | Response |

---

# Opcode

Specifies the operation.

| Value | Meaning |
|--------|---------|
| 0 | Standard Query |
| 1 | Inverse Query (obsolete) |
| 2 | Server Status |

Standard queries are the most common.

---

# AA (Authoritative Answer)

Indicates whether the responding server is authoritative for the requested domain.

```
1 = Authoritative

0 = Non-authoritative
```

---

# TC (Truncated)

Indicates that the response exceeded the maximum UDP size.

When set:

```
Client

↓

Retry Using TCP
```

---

# RD (Recursion Desired)

Sent by the client to request recursive resolution.

Most client queries use:

```
RD = 1
```

---

# RA (Recursion Available)

Returned by the DNS server.

```
1 = Recursive Service Available
```

---

# RCODE

Indicates the result of the query.

| Value | Meaning |
|--------|---------|
| 0 | No Error |
| 1 | Format Error |
| 2 | Server Failure |
| 3 | NXDOMAIN |
| 4 | Not Implemented |
| 5 | Refused |

---

# Questions

Indicates how many domain names are being requested.

Usually:

```
1
```

---

# Answer Records

Number of returned answers.

Example:

```
google.com

↓

142.250.xxx.xxx
```

Answers:

```
1
```

---

# Authority Records

Provide information about the authoritative name servers responsible for the requested domain.

---

# Additional Records

Contain supplementary information such as:

- Glue Records
- EDNS Information
- Additional IP addresses

These records reduce the need for extra DNS lookups.

---

# DNS Resource Records

Common record types:

| Type | Description |
|------|-------------|
| A | IPv4 Address |
| AAAA | IPv6 Address |
| MX | Mail Server |
| NS | Name Server |
| CNAME | Canonical Name |
| TXT | Text Record |
| PTR | Reverse Lookup |
| SOA | Start of Authority |
| SRV | Service Location |

---

# DNS Query Example

```
Browser

↓

DNS Query

↓

Resolver

↓

Authoritative DNS

↓

DNS Response

↓

Browser
```

---

# DNS in Wireshark

Typical packet:

```
Frame

↓

Ethernet II

↓

IPv4

↓

UDP

↓

DNS
```

TCP is used instead of UDP for:

- Zone transfers
- Large responses
- Truncated UDP replies

---

# Common Wireshark Fields

| Field | Description |
|--------|-------------|
| dns.id | Transaction ID |
| dns.flags | DNS Flags |
| dns.qry.name | Query Name |
| dns.qry.type | Query Type |
| dns.resp.name | Response Name |
| dns.a | IPv4 Address |
| dns.aaaa | IPv6 Address |
| dns.mx | Mail Exchange |

---

# Useful Display Filters

All DNS traffic

```text
dns
```

Queries

```text
dns.flags.response == 0
```

Responses

```text
dns.flags.response == 1
```

A records

```text
dns.a
```

AAAA records

```text
dns.aaaa
```

MX records

```text
dns.mx
```

NXDOMAIN responses

```text
dns.flags.rcode == 3
```

Specific domain

```text
dns.qry.name == "example.com"
```

---

# Common Troubleshooting Scenarios

| Observation | Possible Cause |
|-------------|----------------|
| No Response | DNS server unavailable |
| NXDOMAIN | Domain does not exist |
| SERVFAIL | Server-side error |
| Truncated Response | TCP retry required |
| Long Response Time | Slow DNS resolver |

---

# Security Considerations

DNS is frequently targeted by attackers.

Examples include:

- DNS Spoofing
- DNS Cache Poisoning
- DNS Tunneling
- DNS Amplification Attacks
- Malicious Domain Resolution

DNS traffic should be monitored for unusual queries, excessive request rates, and suspicious domains.

---

# Tips

✔ Compare the Transaction ID between requests and responses.

✔ Inspect the RCODE field when troubleshooting.

✔ Monitor unusually large DNS responses.

✔ Look for excessive TXT records or long subdomains during threat hunting, as they may indicate DNS tunneling.

---

# Summary

The DNS header coordinates every DNS transaction by identifying requests, responses, flags, and resource record counts. Understanding its structure allows analysts to troubleshoot name resolution problems, detect malicious DNS activity, and interpret DNS traffic efficiently in Wireshark.

---

# Next Reference

Continue with **13_TLS_Handshake.md** to examine how TLS establishes secure encrypted communication through the Client Hello, Server Hello, certificate exchange, and key negotiation process.