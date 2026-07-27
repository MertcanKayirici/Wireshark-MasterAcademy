# DNS (Domain Name System)

OSI Layer 7 • Application Layer

---

# Overview

The Domain Name System (DNS) is often referred to as the "phonebook of the Internet."

Humans prefer memorable domain names such as:

```
google.com
github.com
openai.com
```

Computers, however, communicate using IP addresses.

DNS translates human-readable domain names into IP addresses, allowing applications to locate servers across the Internet.

Without DNS, users would need to remember numerical IP addresses for every website and service they access.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of DNS.
- Explain how DNS resolution works.
- Identify common DNS record types.
- Analyze DNS queries and responses.
- Troubleshoot DNS issues using Wireshark.

---

# Why DNS Matters

Imagine visiting a website.

Instead of remembering:

```
142.250.72.14
```

You simply type:

```
google.com
```

DNS performs the translation automatically.

---

# DNS Resolution Process

```
User

↓

Browser

↓

DNS Resolver

↓

Root Server

↓

TLD Server

↓

Authoritative DNS Server

↓

IP Address Returned

↓

Website Opens
```

This process usually completes in milliseconds.

---

# DNS Hierarchy

```
.

↓

Root

↓

.com

↓

google.com

↓

www.google.com
```

Each level delegates responsibility to the next.

---

# Common DNS Record Types

| Record | Purpose |
|----------|---------|
| A | IPv4 Address |
| AAAA | IPv6 Address |
| CNAME | Alias |
| MX | Mail Server |
| NS | Name Server |
| TXT | Text Information |
| PTR | Reverse Lookup |
| SOA | Zone Information |
| SRV | Service Location |

---

# Example DNS Query

```
Client

↓

Query:

google.com

↓

DNS Server
```

---

# Example DNS Response

```
google.com

↓

142.250.72.14
```

The browser now knows where to connect.

---

# Recursive vs Iterative Queries

## Recursive

The DNS resolver performs all lookups on behalf of the client.

```
Client

↓

Resolver

↓

Internet

↓

Answer
```

---

## Iterative

The resolver receives referrals and performs multiple queries until the answer is found.

---

# DNS Packet Structure

```
+-----------------------------+
| Transaction ID              |
+-----------------------------+
| Flags                       |
+-----------------------------+
| Questions                   |
+-----------------------------+
| Answer RRs                  |
+-----------------------------+
| Authority RRs               |
+-----------------------------+
| Additional RRs              |
+-----------------------------+
```

---

# Important Header Fields

| Field | Description |
|--------|-------------|
| Transaction ID | Matches requests and responses |
| Flags | Query or Response information |
| Questions | Number of questions |
| Answers | Returned records |
| Authority | Authoritative information |
| Additional | Extra records |

---

# Common DNS Ports

| Port | Protocol |
|------|----------|
| UDP 53 | Standard Queries |
| TCP 53 | Zone Transfers & Large Responses |

Most DNS queries use UDP.

TCP is used when responses exceed UDP limits or for zone transfers.

---

# DNS Caching

DNS results are cached to improve performance.

```
First Request

↓

DNS Lookup

↓

Cache

↓

Future Requests

↓

Immediate Response
```

Caching reduces latency and network traffic.

---

# Reverse DNS

Instead of resolving a domain name to an IP address:

```
google.com

↓

142.250.x.x
```

Reverse DNS resolves:

```
142.250.x.x

↓

google.com
```

PTR records are used for reverse lookups.

---

# DNS in Wireshark

Typical packet stack:

```
Ethernet II

↓

IPv4

↓

UDP

↓

DNS
```

Common fields include:

- Transaction ID
- Query Name
- Query Type
- Response Code
- Time To Live (TTL)
- Returned Records

---

# Common Wireshark Display Filters

Show all DNS traffic:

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

Only A Records:

```text
dns.a
```

Only AAAA Records:

```text
dns.aaaa
```

Only MX Records:

```text
dns.mx
```

Traffic on Port 53:

```text
udp.port == 53
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Visit:

```
https://www.google.com
```

4. Stop the capture.
5. Filter using:

```
dns
```

6. Identify:

- Query Name
- Record Type
- Transaction ID
- Returned IP Address
- Response Time
- TTL

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| Name cannot be resolved | DNS server unavailable |
| Slow browsing | Slow DNS responses |
| NXDOMAIN | Domain does not exist |
| SERVFAIL | DNS server failure |
| Timeout | Firewall or network issue |
| Wrong IP Address | Incorrect DNS record |

---

# Security Considerations

Common DNS-related attacks include:

- DNS Spoofing
- DNS Cache Poisoning
- DNS Amplification
- DNS Tunneling
- DNS Hijacking

Wireshark is an excellent tool for detecting suspicious DNS traffic.

---

# Summary

In this chapter, you learned:

- What DNS is
- How DNS resolution works
- DNS hierarchy
- Common DNS record types
- Recursive and Iterative queries
- DNS packet structure
- DNS caching
- Reverse DNS
- Wireshark analysis
- Common display filters
- Basic DNS security concepts

DNS is one of the most frequently analyzed protocols in packet captures. A strong understanding of DNS is essential for troubleshooting, penetration testing, digital forensics, and incident response.

---

# Next Chapter

Continue with **14_DHCP.md** to learn how devices automatically obtain IP addresses, subnet masks, default gateways, and DNS server information when joining a network.