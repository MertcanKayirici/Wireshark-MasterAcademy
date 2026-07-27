# Part 02 — Web Analysis

> Analyze web communication by inspecting HTTP, HTTPS, TLS, and file transfer traffic with Wireshark.

---

# Overview

Modern applications rely heavily on web communication.

Every time a user opens a website, downloads a file, or interacts with an API, network packets are exchanged between the client and server.

This section focuses on understanding how web communication works by analyzing:

- HTTP requests and responses
- HTTPS encryption
- TLS handshake process
- File transfer behavior

Students will move from basic packet capture to real-world web traffic investigation.

---

# Learning Objectives

After completing this section, you will be able to:

- Understand the HTTP request-response model.
- Analyze HTTP methods and headers.
- Identify HTTP status codes.
- Understand HTTPS communication.
- Analyze TLS handshake messages.
- Inspect certificates.
- Investigate file transfers.
- Understand encrypted traffic limitations.

---

# Difficulty

⭐⭐☆☆☆ Intermediate

---

# Prerequisites

Before starting this section, you should know:

- Basic Wireshark usage
- Packet filtering
- TCP fundamentals
- DNS resolution

Recommended completion:

```
Part 01 — Basic Capture
```

---

# Labs

This section contains three web analysis laboratories.

| Lab | Topic | Difficulty |
|---|---|---|
| 04 | HTTP Analysis | ⭐⭐ |
| 05 | HTTPS & TLS Analysis | ⭐⭐ |
| 06 | File Download Analysis | ⭐⭐ |

---

# Learning Path

Follow the recommended order:

```text
04 — HTTP Analysis
        |
        ↓
05 — HTTPS & TLS Analysis
        |
        ↓
06 — File Download Analysis
```

The learning path starts with readable web traffic and progresses into encrypted communication.

---

# Lab 04 — HTTP Analysis

## Objective

Understand how browsers communicate with web servers using HTTP.

You will analyze:

- HTTP requests
- HTTP responses
- GET requests
- POST requests
- Headers
- Status codes

Main concepts:

- Request / Response model
- Plaintext communication
- Web troubleshooting

---

# Lab 05 — HTTPS & TLS Analysis

## Objective

Understand how secure web communication is established.

You will analyze:

- TLS handshake
- Client Hello
- Server Hello
- Certificates
- Cipher suites
- Encrypted application data

Main concepts:

- Encryption
- Digital certificates
- Secure communication

---

# Lab 06 — File Download Analysis

## Objective

Analyze how files are transferred over networks.

You will investigate:

- Download requests
- Response headers
- Content-Length
- File transfer statistics
- HTTP object export

Main concepts:

- Data transfer analysis
- Network forensics
- Traffic measurement

---

# Tools Used

## Primary Tool

```
Wireshark
```

---

## Supporting Tools

```
Browser
curl
wget
openssl
```

---

# Important Wireshark Filters

## HTTP Traffic

```
http
```

---

## HTTP Requests

```
http.request
```

---

## HTTP GET Requests

```
http.request.method == "GET"
```

---

## HTTP POST Requests

```
http.request.method == "POST"
```

---

## HTTP Responses

```
http.response
```

---

## TLS Traffic

```
tls
```

---

## TLS Client Hello

```
tls.handshake.type == 1
```

---

## TLS Server Hello

```
tls.handshake.type == 2
```

---

# PCAP Files

Practice captures are located in:

```
../../PCAP_Files/Web_Analysis/
```

Example structure:

```
PCAP_Files

└── Web_Analysis
    ├── http_analysis.pcapng
    ├── tls_handshake.pcapng
    └── file_download.pcapng
```

---

# Expected Skills After Completion

After finishing this section, you should understand:

- How browsers communicate with servers.
- How HTTP works internally.
- Why HTTPS protects data.
- How TLS establishes encryption.
- How file transfers appear in packet captures.

---

# Security Perspective

Web traffic analysis is essential for:

- SOC analysts
- Web security specialists
- Incident responders
- Penetration testers

Understanding normal web traffic helps identify:

- Suspicious requests
- Data leakage
- Malicious communication
- Web attacks

---

# Common Mistakes

## Assuming HTTPS Hides Everything

Encryption hides content, but analysts can still inspect:

- IP addresses
- Domains
- TLS metadata
- Certificates
- Timing patterns

---

## Ignoring Headers

HTTP headers provide valuable information:

- Browser type
- Server technology
- Requested resources

---

## Following Only One Packet

Always analyze the complete communication flow:

```text
Request

↓

Response

↓

Additional Requests
```

---

# Mini Challenge

Capture your own browser traffic.

Perform:

1. Open a website.
2. Identify the DNS request.
3. Find the TLS handshake.
4. Identify the server certificate.
5. Compare HTTP and HTTPS behavior.

---

# Completion Checklist

Before continuing:

- [ ] HTTP traffic analyzed
- [ ] HTTP headers inspected
- [ ] Status codes understood
- [ ] TLS handshake analyzed
- [ ] Certificates inspected
- [ ] File transfer analyzed
- [ ] PCAP files reviewed

---

# Next Section

Continue with:

➡ **Part 03 — Network Protocols**

You will analyze the core protocols that make network communication possible:

- ARP
- DHCP
- TCP
- UDP

---