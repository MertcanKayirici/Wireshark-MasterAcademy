# Quiz 04 — Blue Team

> Test your understanding of network threat detection, malicious traffic analysis, and defensive investigation using Wireshark.

---

# Instructions

Answer each question by selecting the correct option.

This quiz contains:

- 30 Questions
- Multiple Choice Format
- Advanced Level

Recommended time:

```text
45-60 Minutes
```

---

# Questions

## Question 1

What is the primary goal of Blue Team activities?

A) Develop applications

B) Detect, investigate, and respond to security threats

C) Increase internet speed

D) Design websites

---

## Question 2

What is reconnaissance in cybersecurity?

A) Data backup process

B) Information gathering before an attack

C) Encrypting files

D) Updating software

---

## Question 3

Which activity is commonly associated with network reconnaissance?

A) Port scanning

B) File compression

C) Database backup

D) Password storage

---

## Question 4

Which Wireshark filter can help identify TCP SYN scan activity?

A)

```
dns
```

B)

```
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

C)

```
http
```

D)

```
icmp
```

---

## Question 5

What does a large number of SYN packets without completed connections indicate?

A) Possible scanning activity

B) Normal file transfer

C) DNS resolution

D) DHCP renewal

---

## Question 6

What is the purpose of port scanning?

A) Identify available services

B) Encrypt communication

C) Create backups

D) Assign IP addresses

---

## Question 7

What is a brute-force attack?

A) Attempting many credentials until success

B) Blocking network traffic

C) Encrypting packets

D) Changing MAC addresses

---

## Question 8

Which behavior may indicate brute-force activity?

A) Repeated failed login attempts

B) Single successful login

C) Normal DNS query

D) ARP request

---

## Question 9

Which protocol is commonly targeted in SSH brute-force attacks?

A) TCP port 22

B) UDP port 53

C) TCP port 80

D) UDP port 67

---

## Question 10

What is malware traffic analysis?

A) Studying communication behavior of malicious software

B) Creating malware

C) Deleting network logs

D) Installing applications

---

## Question 11

What does C2 mean in cybersecurity?

A) Command and Control

B) Client Connection

C) Certificate Chain

D) Computer Configuration

---

## Question 12

What is beaconing behavior?

A) Regular communication intervals from malware

B) Random keyboard input

C) Hardware failure

D) DNS configuration

---

## Question 13

Which activity may indicate malware communication?

A) Periodic connections to unknown external hosts

B) Normal browser traffic

C) Local file access

D) Printer communication

---

## Question 14

Why are Indicators of Compromise (IOCs) important?

A) They help identify malicious activity

B) They increase bandwidth

C) They replace antivirus software

D) They encrypt traffic

---

## Question 15

Which can be an IOC?

A) IP address

B) Domain name

C) File hash

D) All of the above

---

## Question 16

What is ransomware?

A) Malware that encrypts data and demands payment

B) Network protocol

C) Security tool

D) Backup software

---

## Question 17

Which protocol is commonly involved in ransomware spreading inside networks?

A) SMB

B) DNS

C) ICMP

D) ARP

---

## Question 18

What may indicate ransomware activity in network traffic?

A) Unusual file transfer and SMB activity

B) Normal DNS lookup

C) Single ping packet

D) DHCP request

---

## Question 19

What is DNS tunneling?

A) Using DNS queries as a hidden communication channel

B) Encrypting DNS servers

C) Blocking DNS traffic

D) Replacing IP addresses

---

## Question 20

Which DNS behavior may indicate tunneling?

A) Extremely long and random subdomains

B) Normal domain lookup

C) Local hostname request

D) DHCP communication

---

## Question 21

Why are TXT DNS records sometimes used in attacks?

A) They can carry additional data

B) They assign IP addresses

C) They encrypt all traffic

D) They replace TCP

---

## Question 22

What is data exfiltration?

A) Unauthorized transfer of data outside an organization

B) Installing updates

C) Creating backups

D) Changing passwords

---

## Question 23

Which traffic pattern may indicate data exfiltration?

A) Large outbound transfers to unknown destinations

B) Normal DNS queries

C) Small ICMP packets

D) Local communication

---

## Question 24

Which Wireshark feature helps identify large data transfers?

A) Conversations statistics

B) Color settings

C) Packet comments

D) Interface selection

---

## Question 25

Why should analysts examine communication timelines?

A) To understand attack progression

B) To increase packet size

C) To remove encryption

D) To change protocols

---

## Question 26

What is threat hunting?

A) Proactively searching for threats

B) Creating malware

C) Blocking all traffic

D) Reinstalling systems

---

## Question 27

Why is metadata important when analyzing encrypted traffic?

A) It reveals information such as IPs, timing, and communication patterns

B) It decrypts passwords

C) It removes TLS

D) It changes packets

---

## Question 28

What should an analyst do after identifying suspicious traffic?

A) Collect evidence and investigate further

B) Delete all packets

C) Ignore the activity

D) Restart the network

---

## Question 29

Why is packet evidence important in security investigations?

A) It supports conclusions with technical proof

B) It increases internet speed

C) It changes the operating system

D) It removes malware automatically

---

## Question 30

What is the final goal of a Blue Team investigation?

A) Understand the incident and improve security defenses

B) Create websites

C) Replace network hardware

D) Disable monitoring

---

# Completion

After finishing:

1. Check your answers using:

```text
Answer_Key.md
```

2. Review incorrect concepts.

3. Analyze related Blue Team PCAP files.

---

# Learning References

Related sections:

```text
07_Advanced_Blue_Team

↓

05_Labs / Part_04_Blue_Team

↓

04_Reference
```

---

# Next Quiz

Continue with:

➡ **Part 05 — PCAP Investigation Quiz**