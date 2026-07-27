# Lab 05 — HTTPS & TLS Analysis

> Capture and analyze a TLS handshake to understand how HTTPS establishes secure communication.

---

# Overview

Unlike HTTP, HTTPS encrypts communication between the client and the server using the **Transport Layer Security (TLS)** protocol.

Although the application data is encrypted, the TLS handshake remains partially visible and provides valuable information about the connection, including the negotiated TLS version, cipher suite, certificate, and Server Name Indication (SNI).

In this lab, you will capture HTTPS traffic, inspect the TLS handshake, analyze certificates, and understand how secure web communication is established.

---

# Learning Objectives

After completing this lab, you will be able to:

- Capture HTTPS traffic.
- Identify TLS handshake messages.
- Analyze Client Hello and Server Hello packets.
- Inspect server certificates.
- Identify the negotiated TLS version.
- Examine the selected cipher suite.
- Understand encrypted application data.

---

# Difficulty

⭐⭐☆☆☆ Intermediate

---

# Estimated Time

20–30 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Labs 01–04
- Internet connection

---

# Lab Environment

| Component | Value |
|----------|-------|
| Operating System | Windows / Linux / macOS |
| Tool | Wireshark |
| Protocol | HTTPS / TLS |
| Default Port | TCP 443 |

---

# Background

HTTPS is simply HTTP protected by TLS.

Communication begins with a TLS handshake before any encrypted application data is exchanged.

```
Browser

↓

TCP Handshake

↓

TLS Handshake

↓

Encrypted HTTP Traffic
```

---

# Step 1 — Start Wireshark

Launch Wireshark.

Select your active network interface.

Start packet capture.

---

# Step 2 — Generate HTTPS Traffic

Open your browser.

Visit several HTTPS websites.

Examples:

- https://github.com
- https://openai.com
- https://wikipedia.org

Allow each page to load completely.

---

# Step 3 — Stop Packet Capture

Return to Wireshark.

Stop packet capture.

---

# Step 4 — Filter TLS Traffic

Apply the following display filter.

```text
tls
```

Only TLS packets should remain.

---

# Step 5 — Identify the TLS Handshake

Locate the following packets:

- Client Hello
- Server Hello

Typical flow:

```text
Client

↓

Client Hello

↓

Server Hello

↓

Certificate

↓

Finished

↓

Encrypted Application Data
```

---

# Step 6 — Inspect Client Hello

Expand:

```
Transport Layer Security

↓

Handshake Protocol

↓

Client Hello
```

Observe:

- TLS Version
- Random Value
- Cipher Suites
- Extensions
- Server Name Indication (SNI)

Questions:

- Which TLS versions does the client support?
- How many cipher suites are offered?

---

# Step 7 — Inspect Server Hello

Locate:

```
Server Hello
```

Observe:

- Selected TLS Version
- Selected Cipher Suite
- Session ID (if present)

Questions:

- Which TLS version was selected?
- Which cipher suite was negotiated?

---

# Step 8 — Inspect the Certificate

Expand:

```
Certificate
```

Observe:

- Subject
- Issuer
- Valid From
- Valid To
- Public Key Algorithm
- Signature Algorithm

Questions:

- Which Certificate Authority issued the certificate?
- Is the certificate currently valid?

---

# Step 9 — Identify Encrypted Application Data

Locate packets labeled:

```text
Application Data
```

Notice that the payload is encrypted and cannot be read directly.

Unlike HTTP, the application content is protected.

---

# Step 10 — Apply Additional Filters

Client Hello

```text
tls.handshake.type == 1
```

Server Hello

```text
tls.handshake.type == 2
```

Certificates

```text
tls.handshake.certificate
```

TLS Alerts

```text
tls.record.content_type == 21
```

Encrypted Application Data

```text
tls.record.content_type == 23
```

---

# Step 11 — Follow the TCP Stream

Right-click a TLS packet.

Select:

```text
Follow

↓

TCP Stream
```

Observe that the data is encrypted and unreadable.

Compare this with the previous HTTP lab.

---

# Step 12 — Save the Capture

Save the capture as:

```text
lab05_https_tls_analysis.pcapng
```

---

# Troubleshooting

## No TLS Packets

Possible causes:

- Incorrect display filter.
- Capture started after the TLS handshake.
- Browser reused an existing TLS session.

Restart the browser and capture again.

---

## No Certificate Packet

Possible causes:

- TLS session resumption.
- HTTP/3 (QUIC) being used instead of TLS over TCP.

Try another website or disable HTTP/3 in your browser.

---

## TLS Version Not Visible

Expand the handshake fields to view the negotiated version.

---

# Lab Checklist

Before continuing, ensure that:

- TLS packets were captured.
- Client Hello was identified.
- Server Hello was identified.
- Certificate was inspected.
- Cipher suite was identified.
- TLS version was identified.
- Encrypted Application Data was observed.
- Capture file was saved.

---

# Challenge

Visit three HTTPS websites.

Compare:

- TLS version
- Cipher suite
- Certificate issuer
- Certificate validity period

Which website uses the newest TLS version?

---

# Bonus Challenge

Capture traffic from two different browsers.

Compare:

- Supported TLS versions
- Supported cipher suites
- TLS extensions
- SNI values

What differences do you observe?

---

# Key Takeaways

- HTTPS uses TLS to encrypt web traffic.
- Every HTTPS connection begins with a TLS handshake.
- The server presents a digital certificate for authentication.
- The handshake is visible, but application data is encrypted.
- Wireshark allows detailed analysis of TLS negotiation without revealing encrypted content.

---

# Next Lab

➡ **Lab 06 — File Download Analysis**

In the next lab, you will analyze how files are downloaded over HTTP and HTTPS, inspect request and response headers, measure transferred data, and examine download behavior using Wireshark.