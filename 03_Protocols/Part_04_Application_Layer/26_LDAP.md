# LDAP (Lightweight Directory Access Protocol)

OSI Layer 7 • Application Layer

---

# Overview

Lightweight Directory Access Protocol (LDAP) is an application layer protocol used to access and manage directory services over a network.

A directory service stores structured information about users, computers, groups, printers, and other network resources.

LDAP is widely used in enterprise environments, especially with **Microsoft Active Directory**, **OpenLDAP**, and other identity management systems.

Unlike a relational database, LDAP is optimized for **fast read operations** and hierarchical organization.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of LDAP.
- Explain LDAP directory structure.
- Understand Distinguished Names (DNs).
- Learn common LDAP operations.
- Analyze LDAP traffic using Wireshark.
- Recognize LDAP security considerations.

---

# Why LDAP Matters

In an enterprise network, thousands of users and devices must be managed.

```
Administrator

↓

LDAP Directory

├── Users
├── Computers
├── Groups
├── Printers
└── Organizational Units
```

Applications can query the directory to authenticate users and retrieve information without maintaining separate user databases.

---

# LDAP Directory Structure

LDAP organizes data in a hierarchical tree.

```
dc=company,dc=com

│

├── ou=Users

│   ├── cn=Alice

│   ├── cn=Bob

│   └── cn=Charlie

│

├── ou=Groups

│   ├── IT

│   └── HR

│

└── ou=Computers
```

Each object has a unique location within the directory.

---

# LDAP Components

| Component | Description |
|-----------|-------------|
| Directory Server | Stores directory data |
| Client | Sends LDAP queries |
| Entry | Individual object |
| Attribute | Property of an object |
| Distinguished Name (DN) | Unique object identifier |

---

# Distinguished Name (DN)

Every LDAP object has a unique Distinguished Name.

Example:

```text
cn=Alice,ou=Users,dc=company,dc=com
```

Breakdown:

| Component | Meaning |
|-----------|---------|
| cn | Common Name |
| ou | Organizational Unit |
| dc | Domain Component |

---

# Common Object Classes

LDAP stores different types of objects.

Examples:

- User
- Group
- Computer
- Printer
- Organizational Unit (OU)
- Domain

Each object contains attributes describing it.

---

# Common Attributes

Example user:

```
cn=Alice

↓

mail

↓

alice@company.com

↓

telephoneNumber

↓

department

↓

title
```

Applications retrieve these attributes using LDAP queries.

---

# LDAP Operations

Common LDAP operations include:

| Operation | Description |
|-----------|-------------|
| Bind | Authenticate |
| Search | Find objects |
| Compare | Compare attribute values |
| Add | Create object |
| Modify | Update object |
| Delete | Remove object |
| Modify DN | Rename or move object |
| Unbind | Close session |

---

# LDAP Authentication

Before accessing directory data, a client usually authenticates.

```
Client

↓

Bind Request

↓

Directory Server

↓

Authentication

↓

Access Granted
```

---

# LDAP Search

Applications often search the directory.

Example:

```
Find User

↓

Username

↓

LDAP Search

↓

User Information
```

This process is commonly used during application login.

---

# LDAP Filters

Example search filter:

```text
(uid=alice)
```

Search for users in IT:

```text
(department=IT)
```

Find all users:

```text
(objectClass=user)
```

LDAP filters are powerful tools for querying directory data.

---

# LDAP Ports

| Port | Purpose |
|------|----------|
| TCP 389 | LDAP |
| TCP 636 | LDAPS (LDAP over TLS) |

Modern enterprise environments typically use LDAPS for secure communication.

---

# LDAP in Active Directory

Microsoft Active Directory uses LDAP extensively.

LDAP is commonly used for:

- User lookups
- Group membership
- Authentication support
- Address Book queries
- Application integration
- Identity management

---

# LDAP in Wireshark

Typical packet structure:

```
Ethernet II

↓

IPv4

↓

TCP

↓

LDAP
```

Common operations visible in captures include:

- Bind Request
- Bind Response
- Search Request
- Search Result Entry
- Search Result Done
- Unbind Request

When LDAPS is used, the payload is encrypted.

---

# Common Wireshark Display Filters

Show LDAP traffic:

```text
ldap
```

LDAP on default port:

```text
tcp.port == 389
```

LDAPS:

```text
tcp.port == 636
```

Bind Requests:

```text
ldap.messageID && ldap.bindRequest
```

Search Requests:

```text
ldap.searchRequest
```

Search Results:

```text
ldap.searchResEntry
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Authenticate to an LDAP server.
4. Perform a directory search.
5. Stop the capture.
6. Apply:

```text
ldap
```

Observe:

- Bind Request
- Search Request
- Search Result Entry
- Search Result Done
- Unbind

If LDAPS is enabled, notice that the application data is encrypted.

---

# Security Considerations

LDAP itself does not provide encryption.

Common security risks include:

- Plain-text credentials
- Unauthorized directory enumeration
- Weak authentication
- Information disclosure

Recommended protections:

- Use LDAPS (TLS)
- Restrict anonymous binds
- Apply least-privilege permissions
- Monitor abnormal LDAP queries
- Enable auditing and logging

---

# Common LDAP Attacks

Attackers frequently target LDAP in Active Directory environments.

Examples include:

- LDAP Enumeration
- Anonymous Bind Abuse
- Credential Harvesting
- Directory Information Disclosure
- Privilege Escalation through Misconfigured Permissions

These attacks are often performed during the reconnaissance phase of a penetration test.

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| Bind Failed | Invalid credentials |
| Search Returns No Results | Incorrect search base or filter |
| Connection Refused | LDAP service unavailable |
| TLS Handshake Failure | Certificate issue |
| Slow Queries | Large directory or inefficient filter |
| Access Denied | Insufficient permissions |

---

# Summary

In this chapter, you learned:

- What LDAP is
- LDAP directory structure
- Distinguished Names (DN)
- LDAP objects and attributes
- Common LDAP operations
- Authentication
- Directory searches
- Active Directory integration
- Wireshark analysis
- Common display filters
- LDAP security considerations

LDAP is one of the core technologies behind enterprise identity management. Understanding LDAP is essential for Active Directory administration, penetration testing, incident response, digital forensics, and identity and access management (IAM).

---

# Next Chapter

Continue with **27_RDP.md** to learn how Remote Desktop Protocol enables graphical remote administration of Windows systems, including authentication, encryption, session management, and packet analysis in Wireshark.