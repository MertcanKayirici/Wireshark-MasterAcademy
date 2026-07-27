# Common Ports

Reference Guide

---

# Overview

Network ports identify specific services running on a device.

When a client communicates with a server, the destination port tells the operating system which application should receive the incoming traffic.

Understanding common TCP and UDP ports is essential for:

- Packet Analysis
- Network Troubleshooting
- Penetration Testing
- Digital Forensics
- Security Monitoring
- Incident Response

---

# Learning Objectives

After reading this reference, you will be able to:

- Identify common network ports
- Distinguish between TCP and UDP services
- Recognize ports in Wireshark captures
- Understand the purpose of well-known services
- Detect unusual network activity

---

# What is a Port?

A port is a logical communication endpoint used by transport layer protocols.

```
Application

↓

Port

↓

TCP / UDP

↓

IP Address

↓

Network
```

A complete network connection is identified by:

```
Source IP
Source Port
Destination IP
Destination Port
Protocol
```

This combination is commonly called a **5-tuple**.

---

# Port Ranges

| Range | Description |
|--------|-------------|
| 0–1023 | Well-Known Ports |
| 1024–49151 | Registered Ports |
| 49152–65535 | Dynamic / Ephemeral Ports |

---

# Well-Known TCP Ports

| Port | Service | Description |
|------|----------|-------------|
| 20 | FTP Data | File Transfer Data |
| 21 | FTP | File Transfer Control |
| 22 | SSH | Secure Remote Login |
| 23 | Telnet | Remote Terminal |
| 25 | SMTP | Email Transfer |
| 53 | DNS | Domain Name System |
| 80 | HTTP | Web Traffic |
| 110 | POP3 | Email Retrieval |
| 143 | IMAP | Email Access |
| 443 | HTTPS | Secure Web Traffic |
| 445 | SMB | Windows File Sharing |
| 3389 | RDP | Remote Desktop |

---

# Common UDP Ports

| Port | Service | Description |
|------|----------|-------------|
| 53 | DNS | Name Resolution |
| 67 | DHCP Server | IP Address Assignment |
| 68 | DHCP Client | DHCP Requests |
| 69 | TFTP | Trivial File Transfer |
| 123 | NTP | Time Synchronization |
| 161 | SNMP | Network Management |
| 162 | SNMP Trap | Network Alerts |
| 500 | IKE | IPsec Key Exchange |
| 514 | Syslog | Logging |
| 33434+ | Traceroute | Path Discovery |

---

# Web Services

| Port | Service |
|------|----------|
| 80 | HTTP |
| 443 | HTTPS |
| 8080 | Alternate HTTP |
| 8443 | Alternate HTTPS |

---

# Remote Access

| Port | Service |
|------|----------|
| 22 | SSH |
| 23 | Telnet |
| 3389 | RDP |
| 5900 | VNC |

---

# Email Services

| Port | Service |
|------|----------|
| 25 | SMTP |
| 465 | SMTPS |
| 587 | SMTP Submission |
| 110 | POP3 |
| 995 | POP3S |
| 143 | IMAP |
| 993 | IMAPS |

---

# File Sharing

| Port | Service |
|------|----------|
| 20 | FTP Data |
| 21 | FTP Control |
| 69 | TFTP |
| 445 | SMB |
| 2049 | NFS |

---

# Directory Services

| Port | Service |
|------|----------|
| 53 | DNS |
| 88 | Kerberos |
| 389 | LDAP |
| 636 | LDAPS |
| 3268 | Global Catalog |
| 3269 | Global Catalog SSL |

---

# Database Services

| Port | Database |
|------|-----------|
| 1433 | Microsoft SQL Server |
| 1521 | Oracle Database |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 27017 | MongoDB |

---

# Virtualization & Containers

| Port | Service |
|------|----------|
| 2375 | Docker API |
| 2376 | Docker TLS |
| 6443 | Kubernetes API |
| 10250 | Kubelet |

---

# Common Security Services

| Port | Service |
|------|----------|
| 500 | IPsec IKE |
| 4500 | NAT-T |
| 1812 | RADIUS Authentication |
| 1813 | RADIUS Accounting |

---

# DNS

```
53/TCP
53/UDP
```

Normally:

- UDP → Queries
- TCP → Zone Transfers & Large Responses

---

# HTTP

```
80/TCP
```

Used for:

- Websites
- REST APIs
- Web Applications

---

# HTTPS

```
443/TCP
```

Encrypted HTTP using TLS.

---

# SSH

```
22/TCP
```

Provides:

- Secure Shell
- Remote Administration
- Secure File Transfer (SCP/SFTP)

---

# SMB

```
445/TCP
```

Used for:

- Windows File Sharing
- Active Directory
- Group Policy
- Network Drives

---

# RDP

```
3389/TCP
3389/UDP
```

Provides secure remote desktop access to Windows systems.

---

# Wireshark Display Filters

HTTP

```text
tcp.port == 80
```

HTTPS

```text
tcp.port == 443
```

SSH

```text
tcp.port == 22
```

DNS

```text
port == 53
```

RDP

```text
tcp.port == 3389
```

SMB

```text
tcp.port == 445
```

LDAP

```text
tcp.port == 389
```

MySQL

```text
tcp.port == 3306
```

PostgreSQL

```text
tcp.port == 5432
```

---

# Common Cybersecurity Observations

Analysts frequently monitor:

- Unexpected services
- Unauthorized open ports
- Exposed management interfaces
- High-numbered listening ports
- Suspicious outbound connections
- Unusual database access
- Remote administration traffic

---

# Port Scanning

Attackers commonly perform port scanning to identify available services.

Common scan targets include:

- 22
- 80
- 443
- 445
- 3389
- 1433
- 3306
- 5432

Packet captures often reveal repeated SYN packets directed at multiple destination ports.

---

# Tips

✔ Learn the most common ports by memory.

✔ Do not assume a service always uses its default port.

✔ Combine port analysis with protocol analysis.

✔ Verify services using protocol detection rather than relying only on port numbers.

---

# Summary Table

| Port | Service | Protocol |
|------|----------|----------|
| 20 | FTP Data | TCP |
| 21 | FTP | TCP |
| 22 | SSH | TCP |
| 23 | Telnet | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | TCP / UDP |
| 67 | DHCP Server | UDP |
| 68 | DHCP Client | UDP |
| 80 | HTTP | TCP |
| 88 | Kerberos | TCP / UDP |
| 110 | POP3 | TCP |
| 123 | NTP | UDP |
| 143 | IMAP | TCP |
| 389 | LDAP | TCP / UDP |
| 443 | HTTPS | TCP |
| 445 | SMB | TCP |
| 636 | LDAPS | TCP |
| 1433 | Microsoft SQL Server | TCP |
| 3306 | MySQL | TCP |
| 3389 | RDP | TCP / UDP |
| 5432 | PostgreSQL | TCP |

---

# Summary

Understanding common network ports enables analysts to quickly identify services, interpret packet captures, troubleshoot communication issues, and detect suspicious activity. While default ports provide valuable clues, always confirm the actual application protocol during analysis.

---

# Next Reference

Continue with **05_OSI_Model.md** to review the seven-layer OSI model, the responsibilities of each layer, and how Wireshark maps captured packets to the networking stack.