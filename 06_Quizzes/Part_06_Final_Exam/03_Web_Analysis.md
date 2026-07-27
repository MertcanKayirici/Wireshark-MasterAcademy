# Final Exam 03 — Web Analysis

> Evaluate your understanding of HTTP, HTTPS, TLS, certificates, and web traffic investigation using Wireshark.

---

# Overview

Web communication is one of the most common sources of network traffic.

Security analysts must understand how web protocols work in order to investigate:

- Suspicious requests
- Data transfers
- Encrypted communication
- Web-based attacks
- Malicious connections
- Application behavior

This section evaluates knowledge of:

- HTTP
- HTTPS
- TLS
- Certificates
- Web traffic analysis
- Encrypted traffic investigation

---

# Exam Information

| Property | Value |
|---|---|
| Section | Web Analysis |
| Questions | 25 |
| Difficulty | Intermediate |
| Weight | 20% |

---

# Instructions

Answer each question carefully.

Focus on:

- Client-server communication
- HTTP behavior
- TLS handshake
- Encryption concepts
- Certificate analysis
- Wireshark web traffic investigation

---

# Questions

## Question 1

What is the main purpose of HTTP?

A) Encrypt communication

B) Transfer data between web clients and servers

C) Assign IP addresses

D) Resolve MAC addresses

---

## Question 2

Which protocol does HTTP commonly use?

A) TCP

B) ARP

C) DHCP

D) ICMP

---

## Question 3

Which HTTP method is normally used to retrieve resources?

A) POST

B) GET

C) DELETE

D) PATCH

---

## Question 4

Which HTTP method is commonly used to submit data?

A) GET

B) POST

C) TRACE

D) OPTIONS

---

## Question 5

What does HTTP status code 200 mean?

A) Authentication failed

B) Successful request

C) Server unavailable

D) Redirect

---

## Question 6

What does HTTP status code 404 indicate?

A) Resource not found

B) Successful connection

C) Encryption enabled

D) Server certificate verified

---

## Question 7

Which Wireshark filter displays HTTP traffic?

A)

```text
http
```

B)

```text
dns
```

C)

```text
arp
```

D)

```text
icmp
```

---

## Question 8

What information can HTTP headers contain?

A) Browser information

B) Server information

C) Request details

D) All of the above

---

## Question 9

Why is HTTP considered insecure?

A) It does not provide encryption by default

B) It cannot transfer files

C) It does not use TCP

D) It cannot communicate with servers

---

## Question 10

What is the main purpose of HTTPS?

A) Increase bandwidth

B) Provide secure encrypted communication

C) Replace DNS

D) Assign IP addresses

---

## Question 11

Which protocol provides security for HTTPS?

A) FTP

B) TLS

C) ARP

D) DHCP

---

## Question 12

What does TLS provide?

A) Encryption and secure communication

B) IP addressing

C) MAC resolution

D) File compression

---

## Question 13

Which message starts the TLS handshake?

A) Server Hello

B) Client Hello

C) Finished

D) Alert

---

## Question 14

What does the TLS Client Hello contain?

A) Supported versions and cipher suites

B) User passwords

C) Local files

D) MAC addresses

---

## Question 15

What does the TLS Server Hello provide?

A) Server-selected security parameters

B) User credentials

C) DNS records

D) Firewall rules

---

## Question 16

What information can a TLS certificate provide?

A) Server identity information

B) User passwords

C) Private keys

D) Local documents

---

## Question 17

Which Wireshark filter displays TLS traffic?

A)

```text
tls
```

B)

```text
http
```

C)

```text
dns
```

D)

```text
arp
```

---

## Question 18

Why can HTTPS traffic still be analyzed?

A) Metadata remains visible

B) Encryption does not exist

C) All content is readable

D) TLS removes packets

---

## Question 19

Which information may remain visible in encrypted traffic?

A) IP addresses and connection timing

B) User passwords

C) Private encryption keys

D) Plaintext files

---

## Question 20

What is a cipher suite?

A) A collection of cryptographic algorithms

B) A network cable

C) A DNS record

D) A firewall rule

---

## Question 21

What is the purpose of Follow Stream?

A) Reconstruct communication between endpoints

B) Delete packets

C) Encrypt traffic

D) Change IP addresses

---

## Question 22

What is the purpose of Export Objects?

A) Extract transferred files from captured traffic

B) Block websites

C) Change protocols

D) Modify packets

---

## Question 23

What does Content-Length represent in HTTP?

A) Size of transferred content

B) Encryption key length

C) Server IP address

D) MAC address

---

## Question 24

Why should analysts examine complete web communication flow?

A) To understand client-server interaction

B) To remove encryption

C) To change requests

D) To disable protocols

---

## Question 25

Why is web traffic analysis important for security professionals?

A) It helps detect suspicious communication and attacks

B) It replaces all security tools

C) It automatically removes malware

D) It creates websites

---

# Completion

After completing this section:

Continue with:

```text
04_Blue_Team.md
```

Review answers using:

```text
Answer_Key.md
```

---

# Section Goal

By completing this section, you should understand:

- HTTP communication
- HTTPS security
- TLS handshake process
- Certificate analysis
- Web traffic investigation
- Encrypted traffic analysis
- Security-focused web monitoring

---

# Next Section

Continue with:

➡ **Final Exam 04 — Blue Team**