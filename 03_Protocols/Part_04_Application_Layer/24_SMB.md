# SMB (Server Message Block)

OSI Layer 7 • Application Layer

---

# Overview

Server Message Block (SMB) is an application layer protocol used primarily in Windows environments for sharing files, printers, named pipes, and other network resources.

SMB enables multiple computers to securely access shared resources over a network as if they were local.

Modern Windows domains, Active Directory environments, and enterprise networks rely heavily on SMB for daily operations.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of SMB.
- Explain how SMB communication works.
- Identify common SMB versions.
- Understand file sharing and authentication.
- Analyze SMB traffic using Wireshark.
- Recognize common SMB-related security issues.

---

# Why SMB Matters

Imagine a company where employees need access to shared documents.

```
Employee PC

↓

SMB

↓

File Server

↓

Shared Documents
```

Instead of copying files to every computer, SMB allows centralized file sharing.

---

# SMB Features

SMB supports numerous network services, including:

- File Sharing
- Printer Sharing
- Directory Browsing
- Remote Administration
- Named Pipes
- Inter-Process Communication (IPC)

---

# SMB Architecture

```
SMB Client

↓

TCP Connection

↓

SMB Server

↓

Shared Resources
```

The client requests access to files or services hosted by the server.

---

# Default SMB Ports

| Port | Purpose |
|------|----------|
| TCP 445 | Direct SMB (Modern Standard) |
| TCP 139 | SMB over NetBIOS (Legacy) |

Modern Windows systems primarily use **TCP 445**.

---

# SMB Communication Process

```
Client

↓

TCP Connection

↓

Authentication

↓

Tree Connect

↓

Open File

↓

Read / Write Data

↓

Close File
```

---

# SMB Versions

| Version | Description |
|----------|-------------|
| SMB 1.0 | Legacy (Deprecated) |
| SMB 2.0 | Improved Performance |
| SMB 2.1 | Better Scalability |
| SMB 3.0 | Encryption Support |
| SMB 3.1.1 | Enhanced Security |

SMBv1 is considered insecure and should be disabled whenever possible.

---

# SMB Authentication

Authentication is commonly performed using:

- NTLM
- Kerberos (Active Directory)

Example:

```
Client

↓

Authentication

↓

SMB Server

↓

Access Granted
```

---

# SMB Shares

A server can expose multiple shared folders.

Example:

```
\\FileServer\Documents

\\FileServer\Projects

\\FileServer\Backups

\\PrintServer\Printers
```

Each share can have its own permissions.

---

# SMB Operations

Common SMB operations include:

- Create File
- Open File
- Read File
- Write File
- Rename File
- Delete File
- Close File

---

# SMB Packet Flow

Typical communication:

```
TCP

↓

SMB Negotiation

↓

Session Setup

↓

Tree Connect

↓

File Operations

↓

Session Close
```

---

# SMB in Active Directory

SMB plays a critical role in Windows domains.

It is commonly used for:

- Group Policy distribution
- SYSVOL access
- NETLOGON shares
- File servers
- Administrative shares (C$, ADMIN$)

---

# SMB in Wireshark

Typical packet stack:

```
Ethernet II

↓

IPv4

↓

TCP

↓

SMB2
```

Common fields include:

- SMB Command
- Session ID
- Tree ID
- File Name
- Share Name
- Status Code

---

# Common Wireshark Display Filters

Show SMB traffic:

```text
smb
```

Modern SMB:

```text
smb2
```

SMB over TCP 445:

```text
tcp.port == 445
```

Legacy SMB over NetBIOS:

```text
tcp.port == 139
```

Tree Connect requests:

```text
smb2.cmd == 3
```

Create/Open File requests:

```text
smb2.cmd == 5
```

Read requests:

```text
smb2.cmd == 8
```

Write requests:

```text
smb2.cmd == 9
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Access a shared folder on another Windows machine.
4. Open or copy a file.
5. Stop the capture.
6. Apply:

```text
smb2
```

Observe:

- Negotiation
- Session Setup
- Tree Connect
- Create File
- Read
- Write
- Close

---

# Security Considerations

SMB has historically been a major attack target.

Common threats include:

- SMB Relay Attacks
- Pass-the-Hash
- Lateral Movement
- EternalBlue (MS17-010)
- WannaCry Ransomware
- Unauthorized File Access

Recommended protections:

- Disable SMBv1
- Enable SMB Signing where appropriate
- Use SMB Encryption (SMB 3.x)
- Apply security updates
- Restrict access with firewalls
- Use least-privilege permissions

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| Access Denied | Incorrect permissions |
| Cannot Connect | SMB service unavailable |
| Authentication Failed | NTLM/Kerberos issue |
| Slow File Transfers | Network congestion |
| Share Not Found | Incorrect share name |
| Connection Reset | Firewall or server issue |

---

# Summary

In this chapter, you learned:

- What SMB is
- SMB architecture
- SMB communication process
- SMB versions
- Authentication methods
- File sharing
- Active Directory integration
- Wireshark analysis
- Common display filters
- SMB security considerations

SMB is one of the most important protocols in Windows enterprise environments. Understanding SMB is essential for system administrators, digital forensics investigators, incident responders, and penetration testers.

---

# Next Chapter

Continue with **25_Kerberos.md** to learn how Kerberos provides secure authentication in Active Directory using tickets, the Key Distribution Center (KDC), and mutual authentication.