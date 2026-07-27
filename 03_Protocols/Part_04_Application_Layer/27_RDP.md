# RDP (Remote Desktop Protocol)

OSI Layer 7 • Application Layer

---

# Overview

Remote Desktop Protocol (RDP) is a proprietary protocol developed by Microsoft that enables users to remotely access and control another computer through a graphical interface.

Unlike SSH, which provides a command-line interface, RDP allows users to interact with a complete graphical desktop environment as if they were sitting in front of the remote computer.

RDP is widely used by:

- System Administrators
- IT Support Teams
- Help Desk Engineers
- Cloud Administrators
- Enterprise Organizations

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of RDP.
- Explain how an RDP session is established.
- Understand authentication and encryption in RDP.
- Analyze RDP traffic using Wireshark.
- Identify common RDP attacks.
- Apply security best practices.

---

# Why RDP Matters

Organizations often need to manage computers remotely.

Instead of traveling to each workstation:

```
Administrator

↓

Remote Desktop

↓

Windows Server

↓

Full Graphical Desktop
```

RDP enables secure remote administration from virtually anywhere.

---

# RDP Architecture

```
RDP Client

↓

TCP Connection

↓

RDP Server

↓

Remote Desktop Session
```

The client establishes a secure session with the remote system.

---

# Default RDP Port

| Port | Purpose |
|------|----------|
| TCP 3389 | Remote Desktop Protocol |
| UDP 3389 | Modern RDP Performance Features |

Recent Windows versions may use both TCP and UDP to improve responsiveness.

---

# RDP Connection Process

```
Client

↓

TCP Connection

↓

Protocol Negotiation

↓

TLS / CredSSP

↓

Authentication

↓

Desktop Session

↓

Keyboard / Mouse / Display Updates
```

---

# Authentication

Modern RDP typically uses:

- Windows Credentials
- Kerberos
- NTLM
- Network Level Authentication (NLA)

Authentication occurs before the desktop session is created.

---

# Network Level Authentication (NLA)

NLA improves security by requiring authentication before allocating desktop resources.

```
Client

↓

Authenticate

↓

Success

↓

Desktop Created
```

Without NLA:

```
Desktop Created

↓

Authentication
```

NLA helps protect against denial-of-service attacks and reduces unnecessary resource usage.

---

# Encryption

Modern RDP supports encrypted communication using TLS.

Protected information includes:

- User credentials
- Screen updates
- Clipboard contents
- Keyboard input
- Mouse input
- File transfers (if enabled)

---

# RDP Session Features

An RDP session can provide:

- Remote Desktop
- Clipboard Sharing
- Drive Redirection
- Printer Redirection
- Audio Redirection
- Smart Card Authentication
- Multi-monitor Support

---

# RDP Packet Flow

Typical communication:

```
TCP

↓

Negotiation

↓

TLS Handshake

↓

Authentication

↓

Encrypted Desktop Traffic
```

Once authentication succeeds, display updates and user input are exchanged continuously.

---

# RDP in Active Directory

In enterprise environments, RDP often integrates with:

- Active Directory
- Kerberos
- Group Policy
- Remote Desktop Services (RDS)
- Windows Server

Access permissions are typically managed using domain groups and security policies.

---

# RDP in Wireshark

Typical packet stack:

```
Ethernet II

↓

IPv4

↓

TCP

↓

TPKT

↓

T.125

↓

RDP
```

Depending on the configuration, you may also observe:

- TLS
- CredSSP
- Kerberos
- NTLM

After encryption is established, desktop data is no longer readable.

---

# Common Wireshark Display Filters

Show RDP traffic:

```text
rdp
```

Traffic on the default RDP port:

```text
tcp.port == 3389
```

UDP-based RDP traffic:

```text
udp.port == 3389
```

TLS traffic associated with RDP:

```text
tls && tcp.port == 3389
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Connect to a Windows system using Remote Desktop.
4. Log in successfully.
5. Stop the capture.
6. Apply:

```text
tcp.port == 3389
```

Observe:

- TCP Connection
- Protocol Negotiation
- TLS Handshake
- Authentication
- Encrypted Application Data

Notice that user actions and screen contents are encrypted.

---

# Security Considerations

RDP is a frequent target for attackers because it provides direct access to Windows systems.

Common threats include:

- Brute Force Attacks
- Credential Stuffing
- Password Spraying
- BlueKeep (CVE-2019-0708)
- Session Hijacking
- Unauthorized Remote Access

Organizations should monitor RDP usage and restrict unnecessary exposure to the Internet.

---

# Security Best Practices

To secure RDP deployments:

- Enable Network Level Authentication (NLA)
- Use Multi-Factor Authentication (MFA)
- Restrict access using firewalls
- Use a VPN for remote access
- Disable unused accounts
- Apply security updates regularly
- Monitor failed login attempts
- Use strong passwords
- Limit administrative access

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| Connection Refused | RDP service disabled |
| Authentication Failed | Invalid credentials |
| Black Screen | Graphics or driver issue |
| Slow Performance | Network latency or bandwidth limitations |
| TLS Error | Certificate configuration issue |
| Cannot Reach Host | Firewall or routing problem |

---

# RDP vs SSH

| Feature | RDP | SSH |
|----------|-----|-----|
| Graphical Interface | ✅ Yes | ❌ No |
| Command Line | Limited | ✅ Yes |
| Default Port | 3389 | 22 |
| Encryption | ✅ Yes | ✅ Yes |
| Common Systems | Windows | Linux / Unix |
| Remote Desktop | ✅ Yes | ❌ No |

---

# Summary

In this chapter, you learned:

- What RDP is
- RDP architecture
- Connection establishment
- Network Level Authentication (NLA)
- Encryption
- Active Directory integration
- Wireshark analysis
- Common display filters
- Security best practices
- Common attacks against RDP

RDP is one of the most important remote administration protocols in Windows environments. Understanding its operation, authentication mechanisms, and security considerations is essential for system administrators, cybersecurity professionals, incident responders, and penetration testers.

---

# Part Summary

Congratulations! You have completed **Part 04 – Application Layer Protocols**.

You now understand the most important application layer protocols encountered in modern networks, including:

- DNS
- DHCP
- HTTP
- HTTPS/TLS
- HTTP/2
- HTTP/3
- FTP
- SSH
- SMTP
- POP3
- IMAP
- SMB
- Kerberos
- LDAP
- RDP

These protocols form the foundation of web communication, email systems, authentication, file sharing, and remote administration. Mastering them is essential for network analysis, digital forensics, penetration testing, Active Directory security, and incident response.

---

# Next Part

Continue with **Part_05_Network_Services** (or your next planned module) to explore higher-level enterprise services, infrastructure protocols, and real-world network architectures.