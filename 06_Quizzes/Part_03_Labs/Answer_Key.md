# Answer Key — Quiz 03 Web Analysis

> Answer key and explanations for the Wireshark Web Analysis quiz.

---

# Overview

This document contains:

- Correct answers
- HTTP explanations
- HTTPS and TLS concepts
- Web traffic analysis notes

Use this file after completing the quiz to review your understanding of web communication analysis.

---

# Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | HTTP is used to transfer data between web clients and servers. |
| 2 | A | HTTP commonly operates over TCP for reliable communication. |
| 3 | C | GET requests are commonly used to retrieve resources from servers. |
| 4 | B | POST is commonly used to send data to servers. |
| 5 | B | HTTP 200 indicates that the request was successfully completed. |
| 6 | A | HTTP 404 indicates that the requested resource was not found. |
| 7 | B | The `http` filter displays HTTP traffic in Wireshark. |
| 8 | D | HTTP headers can contain browser information, server information, and request details. |
| 9 | A | HTTP does not provide encryption by default. |
| 10 | B | HTTPS provides encrypted and secure web communication. |
| 11 | B | HTTPS uses TLS to protect communication. |
| 12 | B | TLS provides encryption, authentication, and integrity protection. |
| 13 | B | Client Hello starts the TLS handshake process. |
| 14 | A | Server Hello provides server-side TLS parameters during the handshake. |
| 15 | A | Certificates contain server identity information and public key data. |
| 16 | A | The `tls` filter displays TLS communication in Wireshark. |
| 17 | A | Metadata such as IP addresses, ports, and timing information can still be analyzed. |
| 18 | A | Client Hello contains supported TLS versions and cipher suites. |
| 19 | A | Cipher suites define the cryptographic algorithms used during TLS communication. |
| 20 | A | Follow Stream reconstructs communication between network endpoints. |
| 21 | A | Export Objects allows analysts to recover transferred files from captured traffic. |
| 22 | B | POST requests are commonly used when sending or uploading data. |
| 23 | A | Content-Length represents the size of transferred content. |
| 24 | A | Communication flow helps analysts understand complete client-server interaction. |
| 25 | A | Web traffic analysis helps identify suspicious communication and attacks. |

---

# Score Evaluation

| Score | Level |
|---|---|
| 90-100% | Excellent |
| 70-89% | Good |
| 50-69% | Needs Review |
| Below 50% | Repeat Web Analysis Topics |

---

# Recommended Review Topics

If you answered incorrectly, review:

---

## HTTP

Study:

- Request / Response model
- HTTP methods
- Status codes
- Headers
- Plaintext communication
- HTTP traffic analysis

---

## HTTPS

Study:

- HTTPS purpose
- Encryption
- Secure communication
- Encrypted traffic limitations
- Metadata analysis

---

## TLS

Study:

- Client Hello
- Server Hello
- Certificates
- Cipher suites
- Encrypted application data

---

## Wireshark Web Analysis

Practice:

### HTTP Filter

```text
http
```

---

### TLS Filter

```text
tls
```

---

### Follow Stream

Workflow:

```text
Right Click Packet

↓

Follow

↓

TCP Stream
```

---

### Export Objects

Workflow:

```text
File

↓

Export Objects

↓

HTTP
```

---

# Practical Exercise

Open a web traffic capture and identify:

---

## HTTP Analysis

Find:

- Request method
- Requested URL
- Response code
- Server information

---

## TLS Analysis

Find:

- Client Hello
- Server Hello
- Certificate
- TLS version

---

## File Transfer Analysis

Find:

- Download request
- File size
- Transfer duration

---

# Learning References

Related sections:

```text
03_Protocols / Part_04_Application_Layer

↓

05_Labs / Part_02_Web_Analysis

↓

04_Reference
```

---

# Next Step

Continue with:

➡ **Part 04 — Blue Team Quiz**