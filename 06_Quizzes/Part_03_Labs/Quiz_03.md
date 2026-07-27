# Quiz 03 — Web Analysis

> Test your understanding of HTTP, HTTPS, TLS, certificates, and web traffic analysis using Wireshark.

---

# Instructions

Answer each question by selecting the correct option.

This quiz contains:

- 25 Questions
- Multiple Choice Format
- Intermediate Level

Recommended time:

```
30-40 Minutes
```

---

# Questions

## Question 1

What is the main purpose of HTTP?

A) Encrypt network traffic

B) Transfer data between web clients and servers

C) Assign IP addresses

D) Resolve MAC addresses

---

## Question 2

Which protocol is HTTP built on top of?

A) TCP

B) ARP

C) DHCP

D) ICMP

---

## Question 3

Which HTTP method is commonly used to request data from a server?

A) POST

B) DELETE

C) GET

D) CONNECT

---

## Question 4

Which HTTP method is commonly used to send data to a server?

A) GET

B) POST

C) OPTIONS

D) TRACE

---

## Question 5

What does HTTP status code 200 represent?

A) Server error

B) Successful request

C) Unauthorized access

D) Redirect

---

## Question 6

What does HTTP status code 404 indicate?

A) Resource not found

B) Successful connection

C) Encryption failure

D) Authentication success

---

## Question 7

Which Wireshark filter displays HTTP traffic?

A)

```
dns
```

B)

```
http
```

C)

```
tcp.flags
```

D)

```
arp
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

A) It does not use encryption by default

B) It cannot transfer files

C) It does not use TCP

D) It cannot communicate with servers

---

## Question 10

What is the main purpose of HTTPS?

A) Increase network speed

B) Provide encrypted web communication

C) Replace DNS

D) Assign IP addresses

---

## Question 11

HTTPS commonly uses which security protocol?

A) FTP

B) TLS

C) ARP

D) DHCP

---

## Question 12

What is TLS mainly responsible for?

A) File compression

B) Secure communication encryption

C) IP assignment

D) MAC address resolution

---

## Question 13

Which message starts a TLS handshake?

A) Server Hello

B) Client Hello

C) Finished

D) Alert

---

## Question 14

Which TLS message is sent by the server after receiving Client Hello?

A) Server Hello

B) Client Request

C) TCP FIN

D) DNS Response

---

## Question 15

What information can be found in a TLS Certificate?

A) Server identity information

B) User password

C) MAC address

D) Local files

---

## Question 16

Which Wireshark filter displays TLS traffic?

A)

```
tls
```

B)

```
http
```

C)

```
dns
```

D)

```
icmp
```

---

## Question 17

Why can HTTPS traffic still be analyzed even when encrypted?

A) Metadata such as IP addresses and timing information remains visible

B) Encryption does not exist

C) Passwords are always visible

D) TLS removes all packets

---

## Question 18

What does TLS Client Hello contain?

A) Supported versions and cipher suites

B) User files

C) Database records

D) MAC addresses only

---

## Question 19

What is a cipher suite?

A) A group of cryptographic algorithms used for secure communication

B) A network cable

C) A Wireshark filter

D) A DNS record

---

## Question 20

Which Wireshark feature can reconstruct HTTP communication?

A) Follow Stream

B) Ping

C) ARP Table

D) DHCP Renew

---

## Question 21

What is the purpose of "Export Objects" in Wireshark?

A) Recover transferred files from captured traffic

B) Encrypt packets

C) Change IP addresses

D) Block websites

---

## Question 22

Which HTTP method is commonly associated with uploading data?

A) GET

B) POST

C) HEAD

D) TRACE

---

## Question 23

What does Content-Length represent in HTTP?

A) Size of transferred data

B) Encryption key

C) Server location

D) MAC address

---

## Question 24

During web traffic analysis, why should analysts examine communication flow?

A) To understand complete client-server interaction

B) To delete packets

C) To increase bandwidth

D) To disable encryption

---

## Question 25

Why is web traffic analysis important for security professionals?

A) It helps detect suspicious communication and attacks

B) It replaces firewalls

C) It removes malware automatically

D) It creates websites

---

# Completion

After finishing:

1. Check your answers using:

```
Answer_Key.md
```

2. Review incorrect concepts.

3. Practice with:

```
Part 02 — Web Analysis Labs
```

---

# Learning References

Related sections:

```text
03_Protocols / Part_04_Application_Layer

↓

05_Labs / Part_02_Web_Analysis

↓

04_Reference
```

---

# Next Quiz

Continue with:

➡ **Part 04 — Blue Team Quiz**