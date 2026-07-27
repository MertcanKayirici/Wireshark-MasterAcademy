# Quiz 05 — PCAP Investigation

> Test your ability to analyze unknown packet captures, investigate suspicious activity, and reconstruct security incidents using Wireshark.

---

# Instructions

Answer each question by selecting the correct option.

This quiz contains:

- 30 Questions
- Multiple Choice Format
- Expert Level

Recommended time:

```text
60 Minutes
```

---

# Questions

## Question 1

What is the primary purpose of PCAP analysis?

A) Modify network traffic

B) Investigate captured network communication

C) Increase bandwidth

D) Configure routers

---

## Question 2

What should an analyst do first when receiving an unknown PCAP file?

A) Immediately search for malware

B) Understand the environment and review capture information

C) Delete unnecessary packets

D) Change packet contents

---

## Question 3

Which Wireshark feature provides information about active hosts?

A) Endpoints

B) Color Rules

C) Preferences

D) Interface Settings

---

## Question 4

Which Wireshark feature shows communication relationships between hosts?

A) Conversations

B) Packet Bytes

C) Display Theme

D) Capture Options

---

## Question 5

Why is Protocol Hierarchy useful?

A) It shows protocol distribution in the capture

B) It changes packet protocols

C) It blocks traffic

D) It encrypts packets

---

## Question 6

What is the purpose of Follow Stream?

A) Reconstruct communication between endpoints

B) Remove packets

C) Change IP addresses

D) Start a new capture

---

## Question 7

Which information helps identify suspicious communication?

A) Unknown destinations

B) Unusual ports

C) Abnormal traffic volume

D) All of the above

---

## Question 8

Why is creating a timeline important during an investigation?

A) It shows the sequence of events

B) It increases packet size

C) It removes encryption

D) It changes protocols

---

## Question 9

What does IOC stand for?

A) Internet Operation Center

B) Indicator of Compromise

C) Internal Object Control

D) Internet Output Command

---

## Question 10

Which can be an Indicator of Compromise?

A) IP address

B) Domain name

C) File hash

D) All of the above

---

## Question 11

Why should analysts examine endpoints first?

A) To identify important communication sources and destinations

B) To delete traffic

C) To disable protocols

D) To change filters

---

## Question 12

What does a large outbound transfer from an internal host potentially indicate?

A) Possible data exfiltration

B) Normal ARP communication

C) DHCP renewal

D) DNS caching

---

## Question 13

Which Wireshark statistics option helps analyze traffic between hosts?

A)

```text
Statistics → Conversations
```

B)

```text
File → Save
```

C)

```text
Edit → Preferences
```

D)

```text
Help → About
```

---

## Question 14

What does packet timing help analysts understand?

A) Communication patterns and possible beaconing

B) MAC address format

C) File permissions

D) Screen resolution

---

## Question 15

What is beaconing behavior?

A) Regular periodic communication from malware

B) A normal browser refresh

C) DHCP assignment

D) ARP resolution

---

## Question 16

Why should encrypted traffic still be investigated?

A) Metadata can reveal suspicious behavior

B) Encryption does not exist

C) All encrypted traffic is malicious

D) Packets cannot be analyzed

---

## Question 17

Which information can still be visible in TLS traffic?

A) IP addresses and connection timing

B) User passwords

C) Private encryption keys

D) Plaintext files

---

## Question 18

What is the purpose of extracting IOCs?

A) Allow detection and tracking of threats

B) Increase network speed

C) Change packet headers

D) Replace firewalls

---

## Question 19

What should an analyst document during an investigation?

A) Evidence and findings

B) Personal opinions only

C) Random packets

D) Unrelated information

---

## Question 20

Why should analysts avoid looking at packets randomly?

A) Investigation requires structured analysis

B) Packets cannot be viewed

C) Wireshark blocks analysis

D) PCAP files are encrypted

---

## Question 21

Which order represents a common investigation workflow?

A)

```text
Evidence → Analysis → Findings → Report
```

B)

```text
Delete → Restart → Ignore
```

C)

```text
Scan → Attack → Hide
```

D)

```text
Change → Remove → Close
```

---

## Question 22

What can Export Objects help analysts do?

A) Recover transferred files

B) Change protocols

C) Encrypt traffic

D) Block websites

---

## Question 23

Why is packet evidence important?

A) It supports conclusions with technical proof

B) It improves internet speed

C) It removes malware automatically

D) It replaces authentication

---

## Question 24

What may indicate command and control communication?

A) Repeated communication with suspicious external hosts

B) Normal DNS cache usage

C) Local file access

D) Printer traffic

---

## Question 25

What is attack reconstruction?

A) Understanding how an incident happened step-by-step

B) Creating a new attack

C) Deleting logs

D) Installing software

---

## Question 26

Why should analysts correlate multiple protocols?

A) Attack activity may appear across different protocols

B) Protocols are unrelated

C) It reduces packet count

D) It disables encryption

---

## Question 27

What is the purpose of an incident report?

A) Communicate findings and recommended actions

B) Modify PCAP files

C) Increase bandwidth

D) Replace monitoring tools

---

## Question 28

Which information should be included in an IOC list?

A) IP addresses, domains, ports, hashes

B) Keyboard settings

C) Screen resolution

D) User wallpaper

---

## Question 29

What is the main goal of PCAP investigation?

A) Understand network activity and identify threats

B) Create applications

C) Replace operating systems

D) Configure databases

---

## Question 30

After completing a PCAP investigation, what should the analyst produce?

A) Investigation report

B) New operating system

C) Network cable

D) Software license

---

# Completion

After finishing:

1. Check your answers using:

```text
Answer_Key.md
```

2. Review incorrect investigation concepts.

3. Practice with additional PCAP challenges.

---

# Learning References

Related sections:

```text
05_Labs / Part_05_CTF_Investigation

↓

07_Advanced_Blue_Team

↓

04_Reference
```

---

# Next Step

Continue with:

➡ **Part 06 — Final Exam**