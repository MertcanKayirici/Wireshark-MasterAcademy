# IMAP (Internet Message Access Protocol)

OSI Layer 7 • Application Layer

---

# Overview

Internet Message Access Protocol (IMAP) is an application layer protocol used by email clients to access and manage email messages stored on a mail server.

Unlike POP3, which typically downloads emails to a single device, IMAP keeps messages on the server and synchronizes them across multiple devices.

This makes IMAP the standard protocol for modern email services such as Gmail, Outlook, and Microsoft 365.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of IMAP.
- Explain how IMAP synchronizes email.
- Identify common IMAP commands.
- Understand mailbox management.
- Analyze IMAP traffic using Wireshark.
- Compare IMAP with POP3.

---

# Why IMAP Matters

Modern users often access the same mailbox from multiple devices.

```
Mail Server

├── Laptop
├── Smartphone
├── Tablet
└── Webmail
```

With IMAP, every device remains synchronized.

---

# IMAP Architecture

```
Mail Client

↓

IMAP

↓

Mail Server

↓

Mailbox
```

Emails remain on the server until explicitly removed.

---

# Default IMAP Ports

| Port | Purpose |
|------|----------|
| TCP 143 | Standard IMAP |
| TCP 993 | IMAP over TLS (IMAPS) |

Modern deployments almost always use encrypted IMAPS.

---

# IMAP Workflow

```
Client

↓

Connect

↓

Authenticate

↓

Select Mailbox

↓

Synchronize Messages

↓

Read / Delete / Move Emails

↓

Disconnect
```

Unlike POP3, emails generally remain stored on the server.

---

# IMAP Features

IMAP supports:

- Multiple folders
- Server-side storage
- Message synchronization
- Read/Unread status
- Flags
- Search
- Partial message download
- Multiple simultaneous clients

---

# Common IMAP Commands

| Command | Description |
|----------|-------------|
| LOGIN | Authenticate user |
| SELECT | Open mailbox |
| LIST | List mailboxes |
| FETCH | Retrieve messages |
| SEARCH | Search mailbox |
| STORE | Update message flags |
| COPY | Copy message |
| MOVE | Move message |
| EXPUNGE | Permanently delete messages |
| LOGOUT | End session |

---

# Example IMAP Session

```text
A001 LOGIN alice password

A001 OK LOGIN completed

A002 SELECT INBOX

A002 OK Mailbox selected

A003 FETCH 1 BODY[]

A003 OK FETCH completed

A004 LOGOUT

A004 OK LOGOUT completed
```

---

# IMAP Message Flags

IMAP tracks message state using flags.

| Flag | Meaning |
|------|---------|
| \Seen | Message has been read |
| \Answered | Reply sent |
| \Flagged | Important message |
| \Deleted | Marked for deletion |
| \Draft | Draft email |
| \Recent | Newly arrived message |

---

# Folder Synchronization

Unlike POP3, IMAP synchronizes folders.

Example:

```
Inbox

↓

Move to Archive

↓

Every Device Updates
```

Changes made on one device immediately appear on all connected devices.

---

# IMAP in Wireshark

Typical protocol stack:

```
Ethernet II

↓

IPv4

↓

TCP

↓

IMAP
```

Visible information may include:

- LOGIN
- SELECT
- FETCH
- SEARCH
- STORE
- LOGOUT

When IMAPS (TLS) is used, message contents and credentials are encrypted.

---

# Common Wireshark Display Filters

Show all IMAP traffic:

```text
imap
```

IMAP on default port:

```text
tcp.port == 143
```

IMAPS:

```text
tcp.port == 993
```

LOGIN commands:

```text
imap.request.command == "LOGIN"
```

FETCH commands:

```text
imap.request.command == "FETCH"
```

SEARCH commands:

```text
imap.request.command == "SEARCH"
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Connect an IMAP email client.
4. Read several emails.
5. Move one email to another folder.
6. Stop the capture.
7. Apply:

```text
imap
```

Observe:

- LOGIN
- SELECT
- FETCH
- STORE
- SEARCH
- LOGOUT

If TLS is enabled, notice that the application data is encrypted.

---

# IMAP Advantages

- Multi-device synchronization
- Server-side storage
- Folder management
- Message flags
- Efficient synchronization
- Partial message download
- Better support for mobile devices

---

# IMAP Limitations

- Requires more server storage
- More complex than POP3
- Higher server resource usage
- Offline access depends on client caching

---

# IMAP vs POP3

| Feature | IMAP | POP3 |
|----------|------|------|
| Server Storage | Yes | Usually No |
| Multi-device Support | Excellent | Limited |
| Folder Synchronization | Yes | No |
| Read Status Sync | Yes | No |
| Partial Download | Yes | No |
| Recommended Today | Yes | Mostly Legacy |

---

# Security Considerations

Potential security risks include:

- Weak passwords
- Credential theft
- Unencrypted IMAP sessions
- Unauthorized mailbox access

Recommended protections:

- IMAPS (TLS)
- Multi-Factor Authentication (MFA)
- Strong passwords
- Regular software updates

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| Authentication Failed | Invalid credentials |
| Mailbox Not Found | Incorrect folder name |
| Synchronization Delays | Network latency |
| TLS Error | Certificate issue |
| Connection Timeout | Firewall or connectivity problem |
| Missing Emails | Mailbox filtering or server configuration |

---

# Summary

In this chapter, you learned:

- What IMAP is
- IMAP architecture
- Common IMAP commands
- Message flags
- Folder synchronization
- Wireshark analysis
- Common display filters
- Advantages over POP3
- Security considerations

IMAP is the modern standard for email retrieval. Its synchronization capabilities make it ideal for users who access their email from multiple devices while maintaining a consistent mailbox across all clients.

---

# Next Chapter

Continue with **24_SMB.md** to learn how the Server Message Block protocol enables file sharing, printer sharing, remote administration, and Active Directory communication in Windows networks.