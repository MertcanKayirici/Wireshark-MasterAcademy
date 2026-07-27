# Answer Key — Quiz 02 Protocols

> Answer key and explanations for the Wireshark Protocols quiz.

---

# Overview

This document contains:

- Correct answers
- Protocol explanations
- Learning references

Use this file after completing the quiz to review protocol concepts and improve network analysis skills.

---

# Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Ethernet provides communication between devices on a local network. |
| 2 | C | Ethernet uses MAC addresses to identify network interfaces. |
| 3 | C | A standard MAC address is 48 bits long. |
| 4 | B | ARP resolves IP addresses to MAC addresses on a local network. |
| 5 | B | ARP Request asks which device owns a specific IP address. |
| 6 | A | ARP Requests are usually broadcast because the destination MAC address is unknown. |
| 7 | B | IP operates at the Network Layer and provides logical addressing. |
| 8 | B | IPv6 provides a much larger address space than IPv4. |
| 9 | B | IPv4 addresses contain 32 bits. |
| 10 | D | IPv6 addresses contain 128 bits. |
| 11 | C | Ping uses ICMP Echo Request and Echo Reply messages. |
| 12 | B | Ping generates ICMP Echo Request messages. |
| 13 | C | TCP connections begin with a SYN packet. |
| 14 | B | TCP handshake follows SYN → SYN/ACK → ACK. |
| 15 | A | TCP provides reliable, ordered, and error-checked communication. |
| 16 | D | RST immediately resets a TCP connection. |
| 17 | A | UDP is connectionless and does not guarantee delivery. |
| 18 | A | DNS commonly uses UDP port 53 for queries. |
| 19 | B | DNS translates domain names into IP addresses. |
| 20 | C | A record stores IPv4 addresses. |
| 21 | B | AAAA record stores IPv6 addresses. |
| 22 | B | DHCP provides clients with network configuration information. |
| 23 | B | DORA describes the DHCP client configuration process. |
| 24 | A | DHCP follows Discover → Offer → Request → ACK. |
| 25 | A | Protocol identification helps analysts understand communication behavior. |

---

# Score Evaluation

| Score | Level |
|---|---|
| 90-100% | Excellent |
| 70-89% | Good |
| 50-69% | Needs Review |
| Below 50% | Repeat Protocol Fundamentals |

---

# Recommended Review Topics

If you answered incorrectly, review:

---

## Ethernet & ARP

Study:

- MAC addresses
- Ethernet frames
- ARP Request
- ARP Reply
- Local network communication

---

## IP Protocols

Study:

- IPv4 structure
- IPv6 addressing
- Network Layer responsibilities
- Logical addressing

---

## ICMP

Study:

- Echo Request
- Echo Reply
- Error messages
- Network troubleshooting

---

## TCP

Study:

- Three-Way Handshake
- TCP flags
- Reliable communication
- Connection termination

---

## UDP

Study:

- Connectionless communication
- Speed vs reliability
- Common UDP applications

---

## DNS & DHCP

Study:

- DNS resolution
- DNS record types
- DHCP DORA process
- Client-server communication

---

# Practical Exercises

Apply your knowledge in Wireshark.

---

## ARP Analysis

Capture ARP traffic.

Identify:

- Sender IP
- Target IP
- Sender MAC
- Target MAC

---

## TCP Handshake Analysis

Analyze a TCP connection.

Identify:

- SYN
- SYN/ACK
- ACK

---

## DNS Query Analysis

Analyze DNS communication.

Identify:

- Query name
- Response address
- Record type

---

# Learning References

Related sections:

```text
03_Protocols

↓

05_Labs / Part_03_Network_Protocols

↓

04_Reference
```

---

# Next Step

Continue with:

➡ **Part 03 — Web Analysis Quiz**