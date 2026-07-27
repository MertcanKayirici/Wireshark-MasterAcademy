# SMTP (Simple Mail Transfer Protocol)

OSI Layer 7 • Application Layer

---

# Overview

Simple Mail Transfer Protocol (SMTP) is the standard protocol used to send email messages across IP networks.

SMTP is responsible for:

- Sending emails from clients to mail servers
- Relaying emails between mail servers
- Delivering outgoing messages

SMTP **does not retrieve emails**. Email retrieval is handled by **POP3** or **IMAP**.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of SMTP.
- Explain how email delivery works.
- Identify common SMTP commands.
- Understand SMTP response codes.
- Analyze SMTP traffic using Wireshark.
- Recognize common email security mechanisms.

---

# Why SMTP Matters

Whenever you send an email:

```
Mail Client

↓

SMTP

↓

Mail Server

↓

Recipient Mail Server

↓

Recipient Inbox
```

SMTP is responsible for transferring the message to its destination.

---

# Email Delivery Process

```
Sender

↓

Mail Client

↓

SMTP Server

↓

Internet

↓

Recipient SMTP Server

↓

Mailbox
```

The recipient later retrieves the email using POP3 or IMAP.

---

# SMTP Architecture

```
Mail Client

↓

SMTP Server

↓

SMTP Relay (Optional)

↓

Destination Mail Server
```

SMTP servers communicate using TCP.

---

# Default SMTP Ports

| Port | Purpose |
|------|----------|
| TCP 25 | Server-to-Server Communication |
| TCP 587 | Message Submission (Recommended) |
| TCP 465 | SMTP over TLS (SMTPS) |

Modern email clients typically use **587** with **STARTTLS**.

---

# SMTP Session

A typical SMTP session:

```
Client

↓

HELO / EHLO

↓

MAIL FROM

↓

RCPT TO

↓

DATA

↓

QUIT
```

---

# Common SMTP Commands

| Command | Description |
|----------|-------------|
| HELO | Identify client |
| EHLO | Extended HELO |
| MAIL FROM | Sender address |
| RCPT TO | Recipient address |
| DATA | Email content |
| RSET | Reset session |
| NOOP | No operation |
| VRFY | Verify user |
| QUIT | End session |

---

# Example SMTP Conversation

```text
Client: EHLO client.example

Server: 250 Hello

Client: MAIL FROM:<alice@example.com>

Server: 250 OK

Client: RCPT TO:<bob@example.com>

Server: 250 OK

Client: DATA

Server: 354 Start mail input

Client: Hello Bob!

Client: .

Server: 250 Message Accepted

Client: QUIT

Server: 221 Bye
```

---

# SMTP Response Codes

| Code | Meaning |
|------|---------|
| 220 | Service Ready |
| 221 | Closing Connection |
| 235 | Authentication Successful |
| 250 | Requested Action Completed |
| 354 | Start Message Input |
| 421 | Service Unavailable |
| 450 | Mailbox Busy |
| 451 | Local Error |
| 550 | Mailbox Unavailable |
| 554 | Transaction Failed |

---

# Email Message Structure

An email consists of:

```
Headers

↓

Blank Line

↓

Message Body
```

Example headers:

- From
- To
- Subject
- Date
- Message-ID
- MIME-Version
- Content-Type

---

# MIME

SMTP originally supported only plain text.

MIME (Multipurpose Internet Mail Extensions) adds support for:

- HTML Emails
- Images
- PDFs
- Audio
- Video
- File Attachments

---

# SMTP Authentication

Modern SMTP servers require authentication before accepting messages.

Common methods:

- Username / Password
- OAuth
- Client Certificates (less common)

Authentication prevents unauthorized email relaying.

---

# STARTTLS

SMTP originally transmitted data in plain text.

STARTTLS upgrades an existing SMTP connection to an encrypted TLS session.

```
SMTP

↓

STARTTLS

↓

TLS Handshake

↓

Encrypted SMTP Session
```

---

# SMTP in Wireshark

Typical protocol stack:

```
Ethernet II

↓

IPv4

↓

TCP

↓

SMTP
```

Common visible elements include:

- SMTP Commands
- Response Codes
- Email Headers
- Sender
- Recipient

If STARTTLS is used, the message content becomes encrypted after the TLS negotiation.

---

# Common Wireshark Display Filters

Show SMTP traffic:

```text
smtp
```

SMTP over Port 25:

```text
tcp.port == 25
```

Message Submission:

```text
tcp.port == 587
```

SMTPS:

```text
tcp.port == 465
```

STARTTLS:

```text
smtp.req.command == "STARTTLS"
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Send a test email using an SMTP client.
4. Stop the capture.
5. Apply:

```text
smtp
```

Observe:

- EHLO
- MAIL FROM
- RCPT TO
- DATA
- SMTP Response Codes
- STARTTLS (if used)

---

# Security Considerations

Potential SMTP-related threats include:

- Open Relay Abuse
- Email Spoofing
- Spam Campaigns
- Credential Theft
- Phishing
- STARTTLS Downgrade Attacks

Modern mail systems mitigate these risks using:

- TLS
- SPF
- DKIM
- DMARC

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| Authentication Failed | Invalid credentials |
| Relay Denied | Unauthorized relay attempt |
| Mail Not Delivered | DNS or MX record issue |
| STARTTLS Failure | TLS configuration problem |
| Connection Timeout | Firewall or server unavailable |
| Mail Rejected | Spam or policy filtering |

---

# Summary

In this chapter, you learned:

- What SMTP is
- How email delivery works
- SMTP architecture
- SMTP commands
- Response codes
- MIME
- SMTP Authentication
- STARTTLS
- Wireshark analysis
- Common display filters
- SMTP security considerations

SMTP is the backbone of email transmission. Understanding SMTP is essential for network administrators, cybersecurity professionals, and anyone responsible for diagnosing email delivery issues.

---

# Next Chapter

Continue with **22_POP3.md** to learn how email clients retrieve messages from mail servers and how POP3 differs from IMAP.