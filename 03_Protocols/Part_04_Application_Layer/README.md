# Part 04 — Application Layer

Explore the protocols that users interact with every day, including DNS, HTTP, HTTPS, SSH, SMB, Kerberos, LDAP, and many more.

---

# About This Part

The Application Layer is where network communication becomes meaningful to users and applications.

When you browse a website, send an email, connect to a remote server, authenticate to Active Directory, or access a shared folder, Application Layer protocols make these services possible.

Although applications appear simple from the user's perspective, they rely on complex protocol exchanges beneath the surface.

Wireshark allows us to inspect these communications in detail, making the Application Layer one of the most valuable areas for troubleshooting, penetration testing, digital forensics, malware analysis, and incident response.

This part focuses on understanding how common application protocols operate, how they appear inside packet captures, and how to analyze them effectively.

---

# Learning Objectives

After completing this part, you will be able to:

- Understand how application protocols communicate.
- Analyze DNS lookups.
- Interpret DHCP negotiations.
- Read HTTP requests and responses.
- Understand HTTPS and TLS handshakes.
- Analyze secure remote connections.
- Investigate email protocols.
- Understand Windows authentication traffic.
- Analyze Active Directory communications.
- Troubleshoot application-level issues using Wireshark.

---

# Learning Path

```text
DNS
 │
 ▼
DHCP
 │
 ▼
HTTP
 │
 ▼
HTTPS / TLS
 │
 ▼
HTTP/2
 │
 ▼
HTTP/3
 │
 ▼
FTP
 │
 ▼
SSH
 │
 ▼
SMTP
 │
 ▼
POP3
 │
 ▼
IMAP
 │
 ▼
SMB
 │
 ▼
Kerberos
 │
 ▼
LDAP
 │
 ▼
RDP
```

---

# Chapter Overview

## 13 — DNS

Learn:

- Name Resolution
- Resource Records
- Queries
- Responses
- Recursive Resolution
- Common DNS Traffic

---

## 14 — DHCP

Learn:

- Dynamic IP Assignment
- DORA Process
- DHCP Options
- Lease Management

---

## 15 — HTTP

Learn:

- Requests
- Responses
- Status Codes
- Methods
- Headers
- Cookies

---

## 16 — HTTPS / TLS

Learn:

- TLS Handshake
- Certificates
- Encryption
- Session Keys
- Secure Communication

---

## 17 — HTTP/2

Learn:

- Binary Frames
- Streams
- Multiplexing
- Header Compression

---

## 18 — HTTP/3

Learn:

- QUIC
- UDP Transport
- Fast Connection Establishment
- Improved Performance

---

## 19 — FTP

Learn:

- Active Mode
- Passive Mode
- Authentication
- File Transfer

---

## 20 — SSH

Learn:

- Secure Shell
- Key Exchange
- Authentication
- Encrypted Sessions

---

## 21 — SMTP

Learn:

- Email Sending
- SMTP Commands
- Mail Delivery Process

---

## 22 — POP3

Learn:

- Mail Retrieval
- Session Flow
- Message Download

---

## 23 — IMAP

Learn:

- Remote Mail Access
- Folder Synchronization
- Server-side Storage

---

## 24 — SMB

Learn:

- Windows File Sharing
- SMB Sessions
- Authentication
- File Operations

---

## 25 — Kerberos

Learn:

- Authentication Process
- Tickets
- TGT
- Service Tickets
- Active Directory Authentication

---

## 26 — LDAP

Learn:

- Directory Services
- LDAP Queries
- Authentication
- Active Directory Integration

---

## 27 — RDP

Learn:

- Remote Desktop Communication
- Session Establishment
- Security
- Performance

---

# Layer Overview

```text
OSI Layer 7

+--------------------------------------+
| DNS                                  |
| DHCP                                 |
| HTTP                                 |
| HTTPS / TLS                          |
| HTTP/2                               |
| HTTP/3                               |
| FTP                                  |
| SSH                                  |
| SMTP                                 |
| POP3                                 |
| IMAP                                 |
| SMB                                  |
| Kerberos                             |
| LDAP                                 |
| RDP                                  |
+--------------------------------------+
```

---

# Difficulty

```text
Intermediate → Advanced

██████████████████████████████
```

This is the largest and most comprehensive part of the Protocols section. It combines networking concepts with real-world application behavior and enterprise communication.

---

# Estimated Completion Time

| Activity | Time |
|----------|------|
| Reading | 10 Hours |
| Packet Analysis | 10 Hours |
| Practical Labs | 8 Hours |

**Total:** **28 Hours**

---

# Skills You'll Gain

After completing this part, you will understand:

- DNS Analysis
- DHCP Analysis
- HTTP Traffic
- HTTPS & TLS Handshakes
- HTTP/2 & HTTP/3 Communication
- Secure Remote Access (SSH)
- File Transfer Protocols
- Email Communication
- Windows File Sharing
- Active Directory Authentication
- Directory Services
- Remote Desktop Protocol Analysis

---

# Recommended Practice

For each protocol:

1. Read the chapter thoroughly.
2. Generate real traffic whenever possible.
3. Capture the communication using Wireshark.
4. Inspect packet headers and payloads.
5. Identify protocol-specific fields.
6. Follow complete conversations.
7. Compare encrypted and unencrypted protocols.
8. Complete the associated lab exercises.

Hands-on packet analysis is essential for understanding how application protocols behave in real environments.

---

# After Completing This Part

You will have a strong understanding of the protocols most frequently encountered in:

- Enterprise Networks
- SOC Operations
- Incident Response
- Malware Analysis
- Threat Hunting
- Active Directory Environments
- Penetration Testing
- Digital Forensics

This knowledge forms the foundation for advanced packet analysis and cybersecurity investigations.

---

# Next Step

After completing the **Protocols** section, continue with the **Reference**, **Labs**, and **Quizzes** sections to reinforce your knowledge through practical exercises, protocol references, and real-world analysis scenarios.

Happy Learning!