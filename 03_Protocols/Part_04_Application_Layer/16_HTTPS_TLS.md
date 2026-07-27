# HTTPS & TLS (Hypertext Transfer Protocol Secure)

OSI Layer 7 • Application Layer

---

# Overview

HTTPS (Hypertext Transfer Protocol Secure) is the secure version of HTTP.

Instead of sending data in plain text, HTTPS encrypts all communication between the client and the server using **Transport Layer Security (TLS)**.

Encryption protects sensitive information such as:

- Usernames
- Passwords
- Credit Card Information
- Authentication Tokens
- Cookies
- API Requests

Today, nearly every modern website uses HTTPS.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the difference between HTTP and HTTPS.
- Explain the role of TLS.
- Understand the TLS Handshake.
- Identify certificates.
- Analyze encrypted traffic in Wireshark.
- Troubleshoot HTTPS communication.

---

# Why HTTPS Matters

Without HTTPS:

```
Browser

↓

HTTP

↓

Internet

↓

Server
```

Anyone intercepting the traffic can read the data.

With HTTPS:

```
Browser

↓

TLS Encryption

↓

Internet

↓

Server
```

The intercepted traffic is unreadable without the encryption keys.

---

# HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|----------|------|--------|
| Encryption | ❌ No | ✅ Yes |
| Authentication | ❌ No | ✅ Yes |
| Integrity Protection | ❌ No | ✅ Yes |
| Default Port | 80 | 443 |

---

# What is TLS?

Transport Layer Security (TLS) is the protocol responsible for securing communication over the Internet.

TLS provides:

- Encryption
- Authentication
- Data Integrity

HTTPS is simply:

```
HTTP

+

TLS

=

HTTPS
```

---

# TLS Handshake

Before encrypted communication begins, the client and server perform a TLS Handshake.

```
Client

↓

Client Hello

↓

Server

↓

Server Hello

↓

Certificate

↓

Key Exchange

↓

Encrypted Communication
```

---

# TLS Handshake Steps

## Step 1 — Client Hello

The client sends:

- Supported TLS versions
- Cipher Suites
- Random Number
- Extensions

---

## Step 2 — Server Hello

The server replies with:

- Selected TLS Version
- Cipher Suite
- Random Number

---

## Step 3 — Certificate

The server sends its digital certificate.

The client verifies:

- Trusted Certificate Authority (CA)
- Validity Period
- Domain Name
- Digital Signature

---

## Step 4 — Key Exchange

The client and server establish a shared secret.

Modern TLS versions commonly use:

- ECDHE
- Diffie-Hellman

---

## Step 5 — Secure Communication

All HTTP traffic is now encrypted.

```
HTTP

↓

TLS Encryption

↓

Encrypted Packets
```

---

# Digital Certificates

Certificates prove a server's identity.

Example information:

- Domain Name
- Public Key
- Certificate Authority
- Expiration Date
- Digital Signature

---

# Certificate Authorities (CA)

Certificate Authorities verify domain ownership before issuing certificates.

Examples include:

- DigiCert
- GlobalSign
- Let's Encrypt
- Sectigo

Browsers trust certificates signed by recognized CAs.

---

# Encryption

TLS uses two types of cryptography.

### Asymmetric Encryption

Used during the handshake.

Example:

- RSA
- ECC

---

### Symmetric Encryption

Used after the handshake.

Example:

- AES-128
- AES-256
- ChaCha20

Symmetric encryption is much faster for ongoing communication.

---

# Cipher Suites

A Cipher Suite defines:

- Key Exchange Algorithm
- Authentication Method
- Encryption Algorithm
- Integrity Algorithm

Example:

```
TLS_AES_128_GCM_SHA256
```

---

# TLS Versions

| Version | Status |
|----------|--------|
| SSL 2.0 | Deprecated |
| SSL 3.0 | Deprecated |
| TLS 1.0 | Deprecated |
| TLS 1.1 | Deprecated |
| TLS 1.2 | Widely Supported |
| TLS 1.3 | Current Standard |

TLS 1.3 improves both security and performance.

---

# HTTPS in Wireshark

Typical protocol stack:

```
Ethernet II

↓

IPv4

↓

TCP

↓

TLS

↓

Encrypted Application Data
```

Unlike HTTP, the application data cannot be read without the session keys.

---

# Common Wireshark Display Filters

Show all TLS traffic:

```text
tls
```

Older captures:

```text
ssl
```

Client Hello:

```text
tls.handshake.type == 1
```

Server Hello:

```text
tls.handshake.type == 2
```

Certificates:

```text
tls.handshake.certificate
```

Traffic on HTTPS port:

```text
tcp.port == 443
```

---

# Decrypting HTTPS Traffic

Wireshark can decrypt TLS traffic **only if** the required session keys are available.

Common methods include:

- Browser SSLKEYLOGFILE
- Server private keys (legacy scenarios)
- TLS session key logs

Without these keys, only handshake metadata is visible.

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Visit:

```
https://example.com
```

4. Stop the capture.
5. Apply:

```text
tls
```

6. Locate:

- Client Hello
- Server Hello
- Certificate
- Application Data

Observe how the HTTP content is encrypted.

---

# Security Benefits

HTTPS provides:

- Confidentiality
- Authentication
- Integrity
- Protection against eavesdropping
- Protection against Man-in-the-Middle (MITM) attacks
- Secure authentication
- Safe online transactions

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| Certificate Warning | Expired or untrusted certificate |
| TLS Handshake Failure | Cipher suite mismatch |
| Connection Reset | Server rejected the connection |
| Invalid Certificate | Wrong hostname |
| Unsupported TLS Version | Outdated client or server |
| Handshake Timeout | Network connectivity issues |

---

# Summary

In this chapter, you learned:

- What HTTPS is
- The role of TLS
- Differences between HTTP and HTTPS
- TLS Handshake
- Digital Certificates
- Certificate Authorities
- Encryption
- Cipher Suites
- TLS Versions
- Wireshark analysis
- Common display filters

HTTPS is the foundation of secure web communication. Understanding TLS is essential for web security, penetration testing, incident response, and packet analysis in modern networks.

---

# Next Chapter

Continue with **17_HTTP2.md** to explore multiplexed HTTP communication, binary framing, header compression, and how HTTP/2 improves performance over HTTP/1.1.