# Answer Key — Final Exam

> Complete answer key and technical explanations for the Wireshark Master Academy Final Exam.

---

# Overview

This document contains:

- Final exam answers
- Technical explanations
- Review recommendations

Use this file after completing the final assessment to evaluate your understanding of:

- Wireshark fundamentals
- Network protocols
- Web traffic analysis
- Blue Team investigation
- PCAP analysis

---

# Section 01 — Fundamentals

## Answers

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Wireshark is a network protocol analyzer used to capture and inspect network traffic. |
| 2 | A | Packet capture allows analysts to observe and analyze network communication. |
| 3 | C | PCAPNG is a commonly used capture format supported by Wireshark. |
| 4 | A | Analysts must select an active network interface before capturing traffic. |
| 5 | A | Packet List Panel displays captured packets. |
| 6 | A | Packet Details Panel shows protocol fields and packet structure. |
| 7 | A | Display filters allow analysts to display only required traffic. |
| 8 | B | The `dns` filter displays DNS communication. |
| 9 | A | The `icmp` filter displays ICMP traffic. |
| 10 | A | Frames operate at Layer 2 while packets operate at Layer 3. |
| 11 | C | The Network Layer handles logical addressing such as IP. |
| 12 | A | TCP and UDP operate at the Transport Layer. |
| 13 | A | Understanding normal traffic helps identify abnormal behavior. |
| 14 | D | Packets contain source, destination, and protocol information. |
| 15 | A | Structured investigation is more effective than random packet inspection. |
| 16 | A | Headers contain control, addressing, and protocol information. |
| 17 | A | Payload represents the actual transmitted data. |
| 18 | A | Wireshark is the primary packet analysis tool used in the academy. |
| 19 | A | Protocols define communication rules between systems. |
| 20 | A | Professional investigations begin with understanding the environment and collecting evidence. |

---

# Section 02 — Protocols

## Answers

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Ethernet enables communication between devices on local networks. |
| 2 | B | Ethernet uses MAC addresses for device identification. |
| 3 | B | ARP resolves IP addresses into MAC addresses. |
| 4 | A | ARP Requests are usually broadcast messages. |
| 5 | B | IP provides logical addressing between networks. |
| 6 | B | IPv4 addresses contain 32 bits. |
| 7 | D | IPv6 addresses contain 128 bits. |
| 8 | B | Ping uses ICMP Echo messages. |
| 9 | A | Echo Request is generated during ping communication. |
| 10 | B | TCP operates at the Transport Layer. |
| 11 | B | TCP communication starts with a SYN packet. |
| 12 | A | TCP handshake follows SYN → SYN/ACK → ACK. |
| 13 | A | TCP provides reliable and ordered communication. |
| 14 | B | FIN is used for normal TCP connection termination. |
| 15 | C | RST immediately resets a TCP connection. |
| 16 | A | UDP provides connectionless communication. |
| 17 | B | DNS commonly uses UDP port 53. |
| 18 | A | DNS translates domain names into IP addresses. |
| 19 | C | A records contain IPv4 addresses. |
| 20 | B | AAAA records contain IPv6 addresses. |
| 21 | A | DHCP provides network configuration information. |
| 22 | A | DORA represents the DHCP configuration process. |
| 23 | A | DHCP follows Discover → Offer → Request → ACK. |
| 24 | A | Protocol analysis reveals communication behavior. |
| 25 | A | Attack activity often appears through protocol behavior. |

---

# Section 03 — Web Analysis

## Answers

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | HTTP transfers information between clients and web servers. |
| 2 | A | HTTP commonly operates over TCP. |
| 3 | B | GET requests retrieve resources from servers. |
| 4 | B | POST requests send data to servers. |
| 5 | B | HTTP 200 indicates successful processing. |
| 6 | A | HTTP 404 means the requested resource was not found. |
| 7 | A | The `http` filter displays HTTP traffic. |
| 8 | D | HTTP headers contain request, client, and server information. |
| 9 | A | HTTP does not provide encryption by default. |
| 10 | B | HTTPS provides encrypted web communication. |
| 11 | B | HTTPS uses TLS for security. |
| 12 | A | TLS provides encryption, authentication, and integrity. |
| 13 | B | Client Hello starts TLS negotiation. |
| 14 | A | Client Hello contains supported TLS versions and cipher suites. |
| 15 | A | Server Hello provides selected TLS parameters. |
| 16 | A | Certificates provide server identity information. |
| 17 | A | The `tls` filter displays TLS communication. |
| 18 | A | Encrypted traffic still exposes metadata. |
| 19 | A | IP addresses and timing information remain visible. |
| 20 | A | Cipher suites define cryptographic algorithms. |
| 21 | A | Follow Stream reconstructs endpoint communication. |
| 22 | A | Export Objects extracts transferred files. |
| 23 | A | Content-Length represents transferred data size. |
| 24 | A | Flow analysis helps understand client-server communication. |
| 25 | A | Web analysis helps identify suspicious activity. |

---

# Section 04 — Blue Team

## Answers

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Blue Team detects, investigates, and responds to threats. |
| 2 | A | Reconnaissance is information gathering before attacks. |
| 3 | A | Port scanning is a common reconnaissance technique. |
| 4 | A | Port scans reveal available services and ports. |
| 5 | A | SYN analysis helps identify scanning behavior. |
| 6 | A | Many incomplete connections may indicate scanning. |
| 7 | A | Brute-force attacks attempt many credentials. |
| 8 | A | Repeated failed authentication attempts indicate brute-force activity. |
| 9 | A | SSH services are commonly targeted. |
| 10 | A | Malware traffic analysis investigates malicious communication. |
| 11 | A | C2 means Command and Control. |
| 12 | A | Beaconing is periodic malware communication. |
| 13 | A | Repeated unknown connections may indicate malware. |
| 14 | A | IOC means Indicator of Compromise. |
| 15 | D | IPs, domains, and hashes can all be IOCs. |
| 16 | A | Ransomware encrypts data and demands payment. |
| 17 | A | SMB is commonly abused for lateral movement. |
| 18 | A | Abnormal SMB activity may indicate ransomware. |
| 19 | A | DNS tunneling hides communication inside DNS requests. |
| 20 | A | Long random subdomains are common indicators. |
| 21 | A | TXT records can contain additional information. |
| 22 | A | Exfiltration is unauthorized data transfer. |
| 23 | A | Large outbound transfers may indicate data theft. |
| 24 | A | Conversations help analyze communication relationships. |
| 25 | A | Timelines reconstruct attacker actions. |
| 26 | A | Threat hunting searches proactively for threats. |
| 27 | A | Metadata remains useful during encrypted analysis. |
| 28 | A | Evidence must be preserved and investigated. |
| 29 | A | Documentation supports investigation conclusions. |
| 30 | A | The goal is improving security defenses. |

---

# Section 05 — PCAP Investigation

## Answers

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | PCAP investigation identifies network activity and threats. |
| 2 | B | Analysts first understand capture context. |
| 3 | A | Endpoints identify active hosts. |
| 4 | A | Conversations show host communication. |
| 5 | A | Protocol Hierarchy displays protocol distribution. |
| 6 | A | Follow Stream reconstructs communication. |
| 7 | A | Timelines show event sequence. |
| 8 | A | IOC means Indicator of Compromise. |
| 9 | D | IPs, domains, and hashes are IOCs. |
| 10 | A | Endpoint analysis reveals important systems. |
| 11 | D | Multiple indicators can reveal suspicious activity. |
| 12 | A | Large transfers may indicate exfiltration. |
| 13 | A | Conversations analyze traffic relationships. |
| 14 | A | Timing reveals communication patterns. |
| 15 | A | Beaconing is periodic malware communication. |
| 16 | A | Metadata remains available in encrypted traffic. |
| 17 | A | TLS exposes connection metadata. |
| 18 | A | IOCs help detect and track threats. |
| 19 | A | Reports contain evidence and findings. |
| 20 | A | Structured analysis is required. |
| 21 | A | Evidence → Analysis → Findings → Report is the correct workflow. |
| 22 | A | Export Objects recovers transferred files. |
| 23 | A | Packet evidence provides technical proof. |
| 24 | A | Repeated external communication may indicate C2. |
| 25 | A | Reconstruction explains incident progression. |
| 26 | A | Attacks may involve multiple protocols. |
| 27 | A | Reports communicate findings and recommendations. |
| 28 | A | IOC lists contain technical indicators. |
| 29 | A | The goal is identifying threats and understanding activity. |
| 30 | A | Final output should be an investigation report. |

---

# Final Result

After reviewing this answer key, you should be able to:

- Analyze packet captures.
- Understand network protocols.
- Investigate suspicious traffic.
- Detect security threats.
- Extract Indicators of Compromise.
- Create professional investigation reports.

---

# Academy Completion

After passing the final exam:

You have completed:

# Wireshark Master Academy

Certificate:

```text
Certificate.md
```