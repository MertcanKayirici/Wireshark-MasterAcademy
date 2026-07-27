# TLS Handshake

Reference Guide

---

# Overview

The **Transport Layer Security (TLS)** handshake is the process used to establish a secure, encrypted communication channel between a client and a server.

Before encrypted application data can be exchanged, both parties must:

- Agree on a TLS version
- Select a cipher suite
- Authenticate the server
- Exchange cryptographic keys
- Generate shared session secrets

Once the handshake is complete, all subsequent application data is encrypted.

TLS is widely used by:

- HTTPS
- SMTPS
- IMAPS
- POP3S
- LDAPS
- FTPS
- VPNs
- Many modern network applications

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand the TLS handshake process
- Identify each handshake message
- Analyze TLS traffic in Wireshark
- Recognize certificate exchange
- Troubleshoot TLS connection problems

---

# TLS Communication

```
Application

↓

TLS

↓

TCP

↓

IPv4

↓

Ethernet
```

TLS operates above TCP and below the application protocol.

---

# TLS Handshake Flow (TLS 1.2)

```
Client

↓

Client Hello

↓

Server Hello

↓

Certificate

↓

Server Key Exchange

↓

Server Hello Done

↓

Client Key Exchange

↓

Change Cipher Spec

↓

Finished

↓

Encrypted Communication
```

---

# TLS 1.3 Handshake

TLS 1.3 significantly simplifies the handshake.

```
Client

↓

Client Hello

↓

Server Hello

↓

Encrypted Extensions

↓

Certificate

↓

Finished

↓

Encrypted Communication
```

Benefits:

- Fewer round trips
- Faster connection establishment
- Improved security
- Removal of obsolete cryptographic algorithms

---

# Client Hello

The client begins the handshake.

Contains:

- Supported TLS versions
- Supported cipher suites
- Random value
- Compression methods
- TLS extensions
- Server Name Indication (SNI)
- ALPN (Application-Layer Protocol Negotiation)

---

# Server Hello

The server responds with:

- Selected TLS version
- Selected cipher suite
- Server random value
- Session information

The server chooses one option from the client's supported capabilities.

---

# Certificate

The server sends its X.509 certificate.

Contains:

- Public key
- Domain name
- Certificate Authority (CA)
- Expiration date
- Digital signature

The client verifies the certificate before continuing.

---

# Key Exchange

The client and server securely establish a shared secret.

Modern TLS versions commonly use:

- ECDHE (Elliptic Curve Diffie-Hellman Ephemeral)

Older versions may use:

- RSA
- DHE

---

# Finished

Both sides verify that the handshake completed successfully.

If successful:

```
Encrypted Application Data

↓

HTTP

↓

HTTPS
```

---

# Cipher Suite

A cipher suite defines:

- Key exchange algorithm
- Authentication algorithm
- Encryption algorithm
- Integrity algorithm

Example:

```
TLS_AES_128_GCM_SHA256
```

---

# TLS Versions

| Version | Status |
|----------|--------|
| SSL 2.0 | Obsolete |
| SSL 3.0 | Obsolete |
| TLS 1.0 | Deprecated |
| TLS 1.1 | Deprecated |
| TLS 1.2 | Widely Supported |
| TLS 1.3 | Recommended |

---

# Certificate Validation

The client checks:

- Certificate validity period
- Domain name
- Certificate chain
- Trusted CA
- Digital signature
- Revocation status (if applicable)

If validation fails:

```
TLS Handshake Failed
```

---

# TLS Record Types

| Type | Purpose |
|------|----------|
| Handshake | Session establishment |
| Alert | Error and warning messages |
| Application Data | Encrypted traffic |
| Change Cipher Spec | Legacy transition message |

---

# TLS in Wireshark

Typical packet flow:

```
Frame

↓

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

---

# Common Wireshark Fields

| Field | Description |
|--------|-------------|
| tls.handshake.type | Handshake Message Type |
| tls.handshake.version | TLS Version |
| tls.handshake.ciphersuite | Selected Cipher Suite |
| tls.handshake.extensions_server_name | SNI |
| tls.record.content_type | Record Type |

---

# Useful Display Filters

All TLS traffic

```text
tls
```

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

Alert messages

```text
tls.record.content_type == 21
```

Handshake messages

```text
tls.handshake
```

Encrypted application data

```text
tls.record.content_type == 23
```

---

# Common Handshake Failures

| Observation | Possible Cause |
|-------------|----------------|
| Unknown CA | Certificate not trusted |
| Expired Certificate | Certificate validity expired |
| Hostname Mismatch | Certificate does not match the requested domain |
| Handshake Failure | Cipher suite or protocol mismatch |
| TLS Alert | General TLS negotiation error |

---

# Security Best Practices

- Use TLS 1.3 whenever possible.
- Disable SSL 2.0 and SSL 3.0.
- Disable TLS 1.0 and TLS 1.1 unless absolutely required.
- Use strong cipher suites.
- Enable Perfect Forward Secrecy (PFS).
- Renew certificates before expiration.
- Monitor certificate expiration dates.

---

# Tips

✔ A successful TLS session always begins with a handshake.

✔ If the handshake fails, no encrypted application data will follow.

✔ Check the certificate before investigating encrypted traffic.

✔ TLS 1.3 handshakes are shorter than TLS 1.2 handshakes.

---

# Summary

The TLS handshake establishes a secure communication channel by negotiating protocol versions, cipher suites, cryptographic keys, and server authentication. Understanding this process is essential for analyzing HTTPS traffic, diagnosing secure communication failures, and investigating encrypted network sessions.

---

# Next Reference

Continue with **14_HTTP_Status_Codes.md** to learn the meaning of HTTP response status codes, how they appear in Wireshark, and how they help diagnose web application behavior.