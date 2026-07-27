# DHCP (Dynamic Host Configuration Protocol)

OSI Layer 7 • Application Layer

---

# Overview

Dynamic Host Configuration Protocol (DHCP) is a network management protocol that automatically assigns IP configuration information to devices joining a network.

Instead of manually configuring every device, DHCP provides essential network parameters such as:

- IP Address
- Subnet Mask
- Default Gateway
- DNS Servers
- Lease Time

This greatly simplifies network administration and reduces configuration errors.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand the purpose of DHCP.
- Explain how DHCP automatically assigns IP addresses.
- Understand the DORA process.
- Identify DHCP packet fields.
- Analyze DHCP traffic in Wireshark.
- Troubleshoot common DHCP issues.

---

# Why DHCP Matters

Imagine configuring every computer manually.

```
Computer 1

↓

Configure IP

↓

Computer 2

↓

Configure IP

↓

Computer 300

↓

Configure IP
```

This is inefficient and prone to mistakes.

DHCP automates the entire process.

---

# What Information Does DHCP Provide?

A DHCP server can automatically assign:

- IP Address
- Subnet Mask
- Default Gateway
- DNS Server
- Domain Name
- Lease Duration
- NTP Server (optional)
- Other network options

---

# DHCP Communication

DHCP uses the **DORA** process.

```
Client

↓

Discover

↓

Offer

↓

Request

↓

ACK

↓

Ready to Use Network
```

---

# Step 1 — DHCP Discover

The client does not yet have an IP address.

It broadcasts a **DHCP Discover** message.

```
Client

↓

Broadcast

↓

Who can give me an IP address?
```

Destination:

```
255.255.255.255
```

---

# Step 2 — DHCP Offer

The DHCP server responds with an available address.

```
DHCP Server

↓

Offer

↓

192.168.1.100
```

The offer also includes additional network configuration.

---

# Step 3 — DHCP Request

The client accepts one of the offered addresses.

```
Client

↓

Request

↓

I'd like to use

192.168.1.100
```

---

# Step 4 — DHCP ACK

The server confirms the assignment.

```
Server

↓

ACK

↓

IP Address Assigned
```

The client can now communicate on the network.

---

# The DORA Process

```
Client                     DHCP Server

Discover --------------->

          <-------------- Offer

Request --------------->

          <-------------- ACK
```

This sequence occurs whenever a client initially joins the network or renews its lease.

---

# DHCP Lease

IP addresses are assigned temporarily.

Example:

```
Lease Time

24 Hours
```

Before the lease expires, the client attempts to renew it.

---

# DHCP Packet Structure

```
+------------------------------+
| Message Type                 |
+------------------------------+
| Transaction ID               |
+------------------------------+
| Client IP Address            |
+------------------------------+
| Your IP Address              |
+------------------------------+
| Server IP Address            |
+------------------------------+
| Gateway IP Address           |
+------------------------------+
| Client MAC Address           |
+------------------------------+
| DHCP Options                 |
+------------------------------+
```

---

# Important Fields

| Field | Description |
|--------|-------------|
| Transaction ID | Matches requests and replies |
| Client MAC | Hardware address of the client |
| Your IP Address | Assigned IP |
| Server Identifier | DHCP server address |
| Lease Time | Duration of assignment |
| DHCP Options | Additional configuration |

---

# Common DHCP Ports

| Port | Usage |
|------|-------|
| UDP 67 | DHCP Server |
| UDP 68 | DHCP Client |

---

# DHCP Options

Common options include:

| Option | Purpose |
|---------|---------|
| 1 | Subnet Mask |
| 3 | Default Gateway |
| 6 | DNS Server |
| 15 | Domain Name |
| 51 | Lease Time |
| 53 | DHCP Message Type |
| 54 | DHCP Server Identifier |

---

# DHCP in Wireshark

Typical packet structure:

```
Ethernet II

↓

IPv4

↓

UDP

↓

DHCP
```

Important fields include:

- Transaction ID
- Client MAC Address
- Assigned IP Address
- DHCP Message Type
- Lease Time
- DHCP Options

---

# Common Wireshark Display Filters

Show all DHCP traffic:

```text
dhcp
```

or

```text
bootp
```

Discover packets:

```text
dhcp.option.dhcp == 1
```

Offer packets:

```text
dhcp.option.dhcp == 2
```

Request packets:

```text
dhcp.option.dhcp == 3
```

ACK packets:

```text
dhcp.option.dhcp == 5
```

DHCP traffic by port:

```text
udp.port == 67 || udp.port == 68
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Disconnect and reconnect your network adapter (or renew your DHCP lease).
4. Stop the capture.
5. Locate the DHCP exchange.
6. Identify:
   - Discover
   - Offer
   - Request
   - ACK
7. Examine:
   - Assigned IP Address
   - Lease Time
   - DNS Server
   - Default Gateway

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| No IP Address Assigned | DHCP server unavailable |
| APIPA Address (169.254.x.x) | DHCP request failed |
| IP Address Conflict | Duplicate IP assignment |
| Unable to Renew Lease | DHCP server unreachable |
| Incorrect Gateway | DHCP option misconfigured |
| Incorrect DNS | DHCP option misconfigured |

---

# Security Considerations

Common DHCP-related attacks include:

- Rogue DHCP Server
- DHCP Starvation
- DHCP Spoofing
- Man-in-the-Middle (MITM)

Monitoring DHCP traffic with Wireshark can help identify unauthorized DHCP servers and abnormal lease behavior.

---

# Summary

In this chapter, you learned:

- What DHCP is
- Why DHCP is important
- The DORA process
- DHCP leases
- DHCP packet structure
- Common DHCP options
- Wireshark analysis
- Common display filters
- Basic DHCP security concepts

DHCP is one of the foundational protocols in modern networks. Understanding how IP addresses are assigned automatically is essential for network administration, troubleshooting, and security analysis.

---

# Next Chapter

Continue with **15_HTTP.md** to learn how web browsers and servers communicate using the Hypertext Transfer Protocol, including requests, responses, headers, cookies, status codes, and packet analysis in Wireshark.