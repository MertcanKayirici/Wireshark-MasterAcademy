# SSH (Secure Shell)

OSI Layer 7 • Application Layer

---

# Overview

Secure Shell (SSH) is a cryptographic network protocol used to securely access and manage remote systems over an untrusted network.

SSH encrypts all communication between the client and the server, protecting:

- Usernames
- Passwords
- Commands
- File Transfers
- Configuration Data

SSH has largely replaced insecure protocols such as Telnet for remote administration.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of SSH.
- Explain how SSH establishes a secure connection.
- Differentiate password and public key authentication.
- Understand SSH tunneling.
- Analyze SSH traffic using Wireshark.
- Recognize common SSH security practices.

---

# Why SSH Matters

System administrators often need to manage remote servers.

Instead of physically accessing each server:

```
Administrator

↓

SSH

↓

Remote Linux Server
```

SSH provides a secure encrypted communication channel over the network.

---

# SSH Features

SSH provides several capabilities:

- Remote terminal access
- Secure command execution
- Secure file transfer (SFTP/SCP)
- Port forwarding
- Tunneling
- Remote administration

---

# SSH Architecture

```
SSH Client

↓

Encrypted TCP Connection

↓

SSH Server
```

The server listens for incoming SSH connections.

Default port:

```
TCP 22
```

---

# SSH Connection Process

```
Client

↓

TCP Connection

↓

Version Exchange

↓

Key Exchange

↓

Server Authentication

↓

User Authentication

↓

Encrypted Session
```

---

# SSH Handshake

The SSH handshake establishes a secure communication channel.

Steps include:

1. Version Exchange
2. Algorithm Negotiation
3. Key Exchange
4. Server Authentication
5. Session Key Creation
6. User Authentication

After these steps, all communication is encrypted.

---

# Authentication Methods

SSH supports multiple authentication mechanisms.

### Password Authentication

```
Username

↓

Password

↓

Access Granted
```

Simple but less secure.

---

### Public Key Authentication

```
Private Key

↓

Digital Signature

↓

Server Verification

↓

Access Granted
```

This is the recommended authentication method for production systems.

---

# Public and Private Keys

SSH uses asymmetric cryptography.

```
Private Key

↓

Never Shared

↓

Public Key

↓

Stored on Server
```

Only the owner of the private key can authenticate successfully.

---

# Host Keys

Every SSH server has a unique host key.

When connecting for the first time:

```
Client

↓

Verify Host Fingerprint

↓

Store Known Host
```

Future connections compare the stored fingerprint to detect impersonation.

---

# SSH Tunneling

SSH can securely forward network traffic through an encrypted tunnel.

Common types:

- Local Port Forwarding
- Remote Port Forwarding
- Dynamic Port Forwarding (SOCKS Proxy)

Example:

```
Local Application

↓

SSH Tunnel

↓

Remote Database
```

---

# SCP and SFTP

SSH also enables secure file transfers.

### SCP

Secure file copying between systems.

### SFTP

Secure File Transfer Protocol.

Supports:

- Upload
- Download
- Rename
- Delete
- Directory Browsing

Unlike FTP, all communication is encrypted.

---

# SSH in Wireshark

Typical packet structure:

```
Ethernet II

↓

IPv4

↓

TCP

↓

SSH
```

Visible information includes:

- Protocol Version
- Key Exchange Algorithms
- Host Key Algorithms
- Packet Lengths
- Message Types

The actual commands and transferred data remain encrypted.

---

# Common Wireshark Display Filters

Show all SSH traffic:

```text
ssh
```

SSH traffic on default port:

```text
tcp.port == 22
```

Key Exchange packets:

```text
ssh.kex
```

Authentication packets:

```text
ssh.auth
```

> **Note:** Depending on the Wireshark version, some SSH-specific fields may not be available. In that case, filtering by `ssh` or `tcp.port == 22` is the most reliable approach.

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Connect to a Linux server using SSH.
4. Execute a few commands.
5. Stop the capture.
6. Apply:

```text
ssh
```

Observe:

- TCP Connection
- Version Exchange
- Key Exchange
- Encrypted Packets

Notice that the terminal commands are **not readable** because they are encrypted.

---

# Security Best Practices

For secure SSH deployments:

- Use Public Key Authentication
- Disable Password Authentication when possible
- Disable Root Login
- Use Strong Key Algorithms
- Keep OpenSSH Updated
- Restrict Access with Firewalls
- Enable Multi-Factor Authentication (MFA)
- Monitor Authentication Logs

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| Connection Refused | SSH service not running |
| Permission Denied | Invalid credentials or key |
| Host Key Changed | Possible server reinstall or MITM attack |
| Authentication Failed | Incorrect key or password |
| Timeout | Firewall or network issue |
| Port Closed | SSH not listening on port 22 |

---

# Comparison: Telnet vs SSH

| Feature | Telnet | SSH |
|----------|---------|------|
| Encryption | ❌ No | ✅ Yes |
| Authentication | Basic | Strong |
| Remote Shell | ✅ Yes | ✅ Yes |
| File Transfer | ❌ No | ✅ SFTP / SCP |
| Recommended Today | ❌ No | ✅ Yes |

---

# Summary

In this chapter, you learned:

- What SSH is
- SSH architecture
- Connection establishment
- Authentication methods
- Public and private keys
- Host keys
- SSH tunneling
- SCP and SFTP
- Wireshark analysis
- Common display filters
- Security best practices

SSH is the industry standard for secure remote administration. It provides confidentiality, integrity, and authentication, making it one of the most important protocols for system administrators, cybersecurity professionals, and penetration testers.

---

# Next Chapter

Continue with **21_SMTP.md** to learn how email messages are transmitted between mail clients and servers, including SMTP commands, message flow, and packet analysis in Wireshark.