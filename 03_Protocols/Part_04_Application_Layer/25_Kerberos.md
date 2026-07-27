# Kerberos

OSI Layer 7 • Application Layer

---

# Overview

Kerberos is a network authentication protocol that provides secure authentication using **tickets** instead of repeatedly transmitting passwords across the network.

Originally developed at MIT, Kerberos is now the default authentication protocol in **Microsoft Active Directory** environments.

Kerberos provides:

- Strong authentication
- Mutual authentication
- Single Sign-On (SSO)
- Protection against password interception
- Secure authentication for enterprise networks

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of Kerberos.
- Explain the Kerberos authentication process.
- Understand Tickets and the KDC.
- Identify Kerberos components.
- Analyze Kerberos traffic using Wireshark.
- Recognize common Kerberos attacks.

---

# Why Kerberos Matters

In a Windows domain, users authenticate only once.

```
User

↓

Log In

↓

Kerberos Authentication

↓

Access Multiple Services
```

The user can then access file servers, printers, and applications without repeatedly entering credentials.

This capability is known as **Single Sign-On (SSO)**.

---

# Kerberos Components

Kerberos consists of several key components.

```
Client

↓

Key Distribution Center (KDC)

├── Authentication Server (AS)
└── Ticket Granting Server (TGS)

↓

Application Server
```

---

# Key Components

| Component | Purpose |
|-----------|---------|
| Client | User requesting authentication |
| KDC | Central authentication service |
| AS | Verifies user identity |
| TGS | Issues service tickets |
| Service Server | Provides requested service |

---

# Authentication Workflow

The Kerberos authentication process follows these steps.

```
Client

↓

Authentication Server

↓

Ticket Granting Ticket (TGT)

↓

Ticket Granting Server

↓

Service Ticket

↓

Application Server
```

Passwords are never repeatedly transmitted during this process.

---

# Step 1 — Authentication Request (AS-REQ)

The client requests authentication from the Authentication Server.

```
Client

↓

AS-REQ

↓

Authentication Server
```

---

# Step 2 — Authentication Response (AS-REP)

The Authentication Server verifies the client and returns:

- Session Key
- Ticket Granting Ticket (TGT)

```
Authentication Server

↓

AS-REP

↓

Client
```

---

# Step 3 — Ticket Granting Service Request (TGS-REQ)

When the user wants to access a service:

```
Client

↓

TGS-REQ

↓

Ticket Granting Server
```

The client presents the TGT.

---

# Step 4 — Ticket Granting Service Reply (TGS-REP)

The Ticket Granting Server issues a **Service Ticket**.

```
TGS

↓

Service Ticket

↓

Client
```

---

# Step 5 — Service Request (AP-REQ)

The client sends:

- Service Ticket
- Authenticator

to the target server.

```
Client

↓

Application Server
```

---

# Step 6 — Service Response (AP-REP)

The server verifies the ticket.

If valid:

```
Access Granted
```

Communication continues securely.

---

# Kerberos Tickets

Kerberos uses two primary ticket types.

### Ticket Granting Ticket (TGT)

Used to request additional service tickets without re-entering credentials.

---

### Service Ticket

Allows access to a specific service.

Examples:

- File Server
- SQL Server
- Domain Controller
- Print Server

---

# Kerberos Encryption

Kerberos relies on symmetric cryptography.

Modern implementations commonly support:

- AES-128
- AES-256

Older environments may still contain:

- RC4-HMAC (Legacy)

---

# Kerberos Ports

| Port | Purpose |
|------|----------|
| TCP 88 | Kerberos |
| UDP 88 | Kerberos |

Modern Active Directory environments primarily use TCP.

---

# Kerberos in Active Directory

Kerberos is used throughout Active Directory for:

- User Logon
- Domain Authentication
- Group Policy
- File Shares
- SQL Server Authentication
- Remote Desktop Authentication
- Exchange Authentication

---

# Kerberos in Wireshark

Typical protocol stack:

```
Ethernet II

↓

IPv4

↓

TCP

↓

Kerberos
```

Common messages include:

- AS-REQ
- AS-REP
- TGS-REQ
- TGS-REP
- AP-REQ
- AP-REP

---

# Common Wireshark Display Filters

Show all Kerberos traffic:

```text
kerberos
```

Authentication Requests:

```text
kerberos.msg_type == 10
```

Authentication Replies:

```text
kerberos.msg_type == 11
```

Ticket Granting Requests:

```text
kerberos.msg_type == 12
```

Ticket Granting Replies:

```text
kerberos.msg_type == 13
```

Service Requests:

```text
kerberos.msg_type == 14
```

Service Replies:

```text
kerberos.msg_type == 15
```

Traffic on Port 88:

```text
tcp.port == 88
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Log into a Windows domain.
4. Access a shared network folder.
5. Stop the capture.
6. Apply:

```text
kerberos
```

Observe:

- AS-REQ
- AS-REP
- TGS-REQ
- TGS-REP
- AP-REQ
- AP-REP

Notice how tickets are exchanged instead of passwords.

---

# Security Considerations

Although Kerberos is secure, attackers often target its implementation.

Common attacks include:

- Kerberoasting
- AS-REP Roasting
- Pass-the-Ticket
- Golden Ticket
- Silver Ticket
- Overpass-the-Hash

Recommended protections:

- Use strong passwords
- Enforce AES encryption
- Disable legacy encryption methods
- Rotate the KRBTGT account password regularly
- Monitor abnormal Kerberos ticket activity

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| Authentication Failed | Incorrect credentials |
| Clock Skew Error | Client and server time mismatch |
| KDC Unreachable | Domain Controller unavailable |
| Ticket Expired | TGT lifetime exceeded |
| SPN Not Found | Incorrect Service Principal Name |
| Access Denied | Insufficient permissions |

---

# Summary

In this chapter, you learned:

- What Kerberos is
- Kerberos architecture
- The role of the KDC
- Ticket Granting Tickets (TGT)
- Service Tickets
- Authentication workflow
- Active Directory integration
- Wireshark analysis
- Common display filters
- Kerberos security considerations

Kerberos is the foundation of authentication in Windows enterprise environments. A solid understanding of Kerberos is essential for Active Directory administration, penetration testing, incident response, and digital forensics.

---

# Next Chapter

Continue with **26_LDAP.md** to learn how Lightweight Directory Access Protocol (LDAP) is used to query, organize, and manage directory services such as Microsoft Active Directory.