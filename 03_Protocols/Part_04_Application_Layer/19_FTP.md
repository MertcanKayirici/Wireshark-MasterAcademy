# FTP (File Transfer Protocol)

OSI Layer 7 • Application Layer

---

# Overview

File Transfer Protocol (FTP) is one of the oldest Internet protocols designed for transferring files between a client and a server.

FTP allows users to:

- Upload files
- Download files
- Rename files
- Delete files
- Browse directories
- Manage remote files

Unlike HTTP, FTP uses **two separate TCP connections**:

- Control Connection
- Data Connection

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand how FTP works.
- Explain the Control and Data channels.
- Differentiate Active and Passive modes.
- Identify common FTP commands.
- Analyze FTP traffic using Wireshark.
- Understand FTP security limitations.

---

# Why FTP Matters

FTP enables reliable file transfers between systems.

Example:

```
FTP Client

↓

Upload report.pdf

↓

FTP Server
```

Typical use cases include:

- Website deployment
- Backup transfers
- Internal file sharing
- Legacy enterprise systems

---

# FTP Architecture

FTP uses two separate connections.

```
FTP Client

├── Control Connection
└── Data Connection

↓

FTP Server
```

---

# Control Connection

The Control Connection manages communication between the client and server.

Examples include:

- Login
- Authentication
- Commands
- Status messages

Default port:

```
TCP 21
```

---

# Data Connection

The Data Connection transfers the actual file contents.

Examples:

- Upload
- Download
- Directory listing

Default port:

```
TCP 20 (Active Mode)

or

Dynamic Port (Passive Mode)
```

---

# FTP Communication

Typical sequence:

```
Client

↓

Connect Port 21

↓

Login

↓

Request File

↓

Open Data Connection

↓

Transfer File

↓

Close Data Connection
```

---

# FTP Authentication

The client usually sends:

```
USER

↓

PASS
```

Example:

```text
USER admin
PASS password123
```

**Important:**

Classic FTP sends credentials in **plain text**.

---

# Common FTP Commands

| Command | Description |
|----------|-------------|
| USER | Username |
| PASS | Password |
| LIST | List directory |
| PWD | Current directory |
| CWD | Change directory |
| RETR | Download file |
| STOR | Upload file |
| DELE | Delete file |
| MKD | Create directory |
| RMD | Remove directory |
| QUIT | Disconnect |

---

# Active Mode

In Active Mode:

```
Client

↓

Port 21

↓

Server

↓

Server opens Data Connection

↓

Client
```

The server initiates the data connection.

---

# Passive Mode

In Passive Mode:

```
Client

↓

Server Port 21

↓

Server provides Port

↓

Client opens Data Connection
```

The client initiates both connections.

Passive mode is preferred because it works better with NAT and firewalls.

---

# Active vs Passive

| Feature | Active | Passive |
|----------|---------|----------|
| Data Connection Initiated By | Server | Client |
| Firewall Friendly | No | Yes |
| Modern Networks | Rare | Common |

---

# FTP Packet Structure

Typical communication:

```
TCP

↓

FTP Commands

↓

FTP Responses

↓

File Data
```

---

# FTP Response Codes

| Code | Meaning |
|------|---------|
| 150 | File transfer starting |
| 200 | Command successful |
| 220 | Service ready |
| 226 | Transfer complete |
| 230 | Login successful |
| 331 | Username accepted |
| 421 | Service unavailable |
| 530 | Login incorrect |
| 550 | File unavailable |

---

# FTP in Wireshark

Typical packet stack:

```
Ethernet II

↓

IPv4

↓

TCP

↓

FTP
```

Wireshark can display:

- Commands
- Usernames
- Passwords
- File names
- Server responses

Since FTP is unencrypted, all of this information is visible.

---

# Common Wireshark Display Filters

Show all FTP traffic:

```text
ftp
```

FTP Commands:

```text
ftp.request.command
```

FTP Responses:

```text
ftp.response.code
```

Control Connection:

```text
tcp.port == 21
```

Active Mode Data:

```text
tcp.port == 20
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Connect to an FTP server.
4. Upload or download a file.
5. Stop the capture.
6. Apply:

```text
ftp
```

7. Observe:

- USER command
- PASS command
- LIST command
- RETR command
- STOR command
- Server response codes

Notice that usernames, passwords, and commands are transmitted in plain text.

---

# Security Considerations

Classic FTP provides **no encryption**.

An attacker capturing network traffic can easily read:

- Usernames
- Passwords
- File names
- Directory structure
- File contents

Because of these risks, FTP should not be used over untrusted networks.

Secure alternatives include:

- FTPS (FTP over TLS)
- SFTP (SSH File Transfer Protocol)

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| Login Failed | Incorrect username or password |
| Transfer Timeout | Firewall blocking data connection |
| Directory Listing Fails | Active/Passive mode mismatch |
| File Upload Failed | Permission denied |
| Connection Refused | FTP service unavailable |
| Slow Transfer | Network congestion |

---

# Summary

In this chapter, you learned:

- What FTP is
- FTP architecture
- Control and Data connections
- Active and Passive modes
- FTP commands
- Response codes
- Wireshark analysis
- Common display filters
- FTP security risks

Although FTP is still encountered in legacy systems, it is largely being replaced by encrypted alternatives. Understanding FTP remains valuable for network troubleshooting, penetration testing, and digital forensics.

---

# Next Chapter

Continue with **20_SSH.md** to learn how Secure Shell provides encrypted remote access, secure command execution, tunneling, and secure file transfers.