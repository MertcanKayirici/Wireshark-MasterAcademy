# Wireshark Master Academy

# Course 09

# Follow Stream

---

## Course Information

**Course Number:** 09

**Difficulty:** Intermediate

**Estimated Reading Time:** 40–60 Minutes

**Prerequisites:** Course 08 – Display Filters

---

# Table of Contents

1. What is Follow Stream?
2. Why Use Follow Stream?
3. How Follow Stream Works
4. Following a TCP Stream
5. Following a UDP Stream
6. Stream Window
7. Stream Content Formats
8. Practical Examples
9. Limitations
10. Best Practices
11. Summary

---

# 1. What is Follow Stream?

Follow Stream is one of Wireshark's most useful analysis features.

It reconstructs an entire conversation between two endpoints by collecting all related packets and displaying them in chronological order.

Instead of analyzing packets individually, analysts can observe the complete communication session.

Supported protocols include:

- TCP
- UDP
- HTTP
- FTP
- Telnet
- SMTP
- Many application-layer protocols

---

## Simple Definition

Imagine receiving hundreds of text messages mixed together from different people.

Instead of reading every message individually, Follow Stream gathers only the conversation between two specific people.

```text
Packet List

A
B
A
C
B
A
C
A
B

↓

Follow Stream

A
A
A
A
```

Only packets belonging to the selected communication session are displayed.

---

# 2. Why Use Follow Stream?

Network captures often contain thousands of unrelated packets.

Follow Stream helps analysts:

- Reconstruct conversations
- Read application data
- Understand requests and responses
- Troubleshoot communication problems
- Analyze malware traffic
- Recover transmitted information
- Investigate suspicious activity

Without Follow Stream, manually identifying related packets can be difficult.

---

# 3. How Follow Stream Works

When a packet is selected, Wireshark identifies the communication session using protocol-specific information.

For TCP, this includes:

- Source IP
- Destination IP
- Source Port
- Destination Port

Packets matching the same conversation are grouped together.

Workflow:

```text
Packet Selected
        │
        ▼
Identify Conversation
        │
        ▼
Collect Related Packets
        │
        ▼
Reconstruct Session
        │
        ▼
Display Conversation
```

---

# 4. Following a TCP Stream

TCP is the most commonly used protocol with Follow Stream.

To follow a TCP conversation:

1. Select a TCP packet.
2. Right-click the packet.
3. Choose **Follow → TCP Stream**.

Wireshark automatically reconstructs the conversation.

Example:

```text
Client
   │
HTTP GET /
   │
────────────►
             Server

             HTTP/1.1 200 OK
◄────────────
```

This allows analysts to inspect the complete exchange.

---

# 5. Following a UDP Stream

Although UDP is connectionless, Wireshark can still group packets based on communication endpoints.

Examples include:

- DNS
- VoIP
- Streaming applications
- Online gaming
- Video conferencing

Workflow:

```text
Client
    │
DNS Query
    │
────────►
          DNS Server

          DNS Response
◄────────
```

UDP Streams are useful for analyzing request-response protocols.

---

# 6. Stream Window

The Follow Stream window displays the reconstructed conversation.

Typical information includes:

- Client requests
- Server responses
- Text-based protocols
- Binary data
- Packet order

The packet list is automatically filtered to show only packets belonging to that stream.

---

# 7. Stream Content Formats

Wireshark allows different display formats.

Common formats include:

| Format | Description |
|----------|-------------|
| ASCII | Human-readable text |
| Hex Dump | Raw hexadecimal data |
| Raw | Original bytes |
| C Arrays | C programming format |
| EBCDIC | IBM encoding |

ASCII is commonly used for HTTP, SMTP, FTP, and Telnet analysis.

Hex Dump is preferred for binary protocols.

---

# 8. Practical Examples

## HTTP Analysis

Follow the complete web request.

Example:

```http
GET /index.html HTTP/1.1

Host: example.com
```

Server response:

```http
HTTP/1.1 200 OK
```

---

## FTP Session

Observe:

- USER command
- PASS command
- File transfers
- Server responses

---

## Telnet Session

Since Telnet is unencrypted, commands and responses can often be viewed directly.

Example:

```text
login

password

dir

exit
```

---

## Malware Investigation

Follow Stream helps analysts:

- Recover command-and-control traffic
- Inspect malicious HTTP requests
- Analyze beacon communications
- Identify suspicious payloads

---

# 9. Limitations

Follow Stream has some limitations.

Encrypted protocols such as HTTPS or SSH cannot be read directly unless decryption keys are available.

Other limitations include:

- Fragmented captures
- Missing packets
- Corrupted capture files
- Incomplete sessions

The quality of reconstruction depends on the completeness of the capture.

---

# 10. Best Practices

When using Follow Stream:

- Start with suspicious packets.
- Verify the selected protocol.
- Compare multiple streams.
- Use Display Filters together with Follow Stream.
- Inspect both client and server messages.
- Save important conversations for documentation.

---

# 11. Summary

After completing this course, you should understand:

- What Follow Stream is
- Why it is useful
- How TCP Streams work
- How UDP Streams work
- Stream display formats
- Practical investigation examples
- Limitations
- Best practices

Follow Stream is one of Wireshark's most valuable features because it transforms thousands of packets into meaningful conversations.

---

# Key Takeaways

✓ Follow Stream reconstructs complete communication sessions.

✓ TCP Streams are fully reassembled in chronological order.

✓ UDP Streams group packets based on communication endpoints.

✓ Text-based protocols become much easier to analyze.

✓ Follow Stream significantly accelerates network investigations.

---

# Next Course

## Course 10

**Name Resolution**