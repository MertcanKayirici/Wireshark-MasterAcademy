# Wireshark Master Academy

# Course 15

# Expert Information

---

## Course Information

**Course Number:** 15

**Difficulty:** Intermediate

**Estimated Reading Time:** 45–60 Minutes

**Prerequisites:** Course 14 – IO Graphs

---

# Table of Contents

1. What is Expert Information?
2. Why Expert Information Matters
3. Opening Expert Information
4. Severity Levels
5. Event Categories
6. Common Expert Events
7. Investigating Network Problems
8. Practical Analysis Scenarios
9. Best Practices
10. Common Mistakes
11. Summary

---

# 1. What is Expert Information?

Expert Information is a Wireshark feature that automatically analyzes captured packets and highlights potential problems, unusual behavior, and noteworthy events.

Instead of manually searching through thousands of packets, Wireshark identifies suspicious or abnormal conditions and groups them into an easy-to-read report.

Expert Information is especially useful during:

- Network troubleshooting
- Performance analysis
- Incident response
- Malware investigations
- Protocol debugging

---

## Simple Definition

Imagine a doctor reviewing your medical test results.

Instead of expecting you to interpret every value yourself, the doctor highlights abnormal findings that require attention.

Expert Information performs a similar role for network traffic.

```text
Captured Packets
        │
        ▼
Expert Analysis Engine
        │
        ▼
Important Events
```

It does not replace manual analysis, but it quickly points analysts toward areas that deserve closer inspection.

---

# 2. Why Expert Information Matters

Modern packet captures often contain hundreds of thousands of packets.

Finding problems manually can be time-consuming.

Expert Information helps analysts:

- Detect TCP problems
- Identify retransmissions
- Locate duplicate acknowledgments
- Find malformed packets
- Detect protocol violations
- Identify unusual communication patterns
- Reduce investigation time

Rather than starting with individual packets, analysts can begin with the most significant events.

---

# 3. Opening Expert Information

Expert Information can be accessed from:

```text
Analyze

↓

Expert Information
```

The window displays detected events grouped by severity and category.

---

# 4. Severity Levels

Expert Information classifies events according to their importance.

| Severity | Meaning |
|----------|---------|
| Chat | Informational events |
| Note | Interesting observations |
| Warning | Potential problems |
| Error | Serious protocol or communication issues |

---

## Chat

General informational messages.

Usually not related to network problems.

Example:

- Normal TCP connection

---

## Note

Events that deserve attention but are not necessarily errors.

Example:

- Connection established
- Session completed

---

## Warning

Indicates possible communication problems.

Examples:

- TCP Retransmission
- Duplicate ACK
- Zero Window

Warnings should be investigated further.

---

## Error

Represents serious issues.

Examples include:

- Malformed Packet
- Protocol Violation
- Checksum Errors
- Invalid Packet Structure

Errors may indicate faulty software, corrupted traffic, or malicious activity.

---

# 5. Event Categories

Expert Information organizes events by category.

Common categories include:

| Category | Description |
|----------|-------------|
| Checksum | Packet integrity problems |
| Sequence | TCP ordering issues |
| Response Time | Slow communication |
| Malformed | Invalid packet format |
| Security | Suspicious behavior |
| Protocol | Protocol violations |

Grouping events helps analysts prioritize investigations.

---

# 6. Common Expert Events

## TCP Retransmission

Occurs when a packet must be sent again.

Possible causes:

- Packet loss
- Congestion
- High latency

---

## Duplicate ACK

The receiver repeatedly acknowledges the same sequence number.

Often indicates:

- Missing packets
- Out-of-order delivery

---

## Zero Window

The receiving device temporarily cannot accept more data.

Possible causes:

- Slow application
- Resource exhaustion

---

## TCP Reset (RST)

Indicates that a connection was immediately terminated.

Possible reasons:

- Closed service
- Firewall
- Application error

---

## Malformed Packet

A packet does not conform to protocol specifications.

Possible causes:

- Corrupted capture
- Software bugs
- Malicious traffic
- Unsupported protocol implementation

---

# 7. Investigating Network Problems

Expert Information helps analysts locate common network issues.

Example workflow:

```text
Open Capture
      │
      ▼
Open Expert Information
      │
      ▼
Review Errors
      │
      ▼
Review Warnings
      │
      ▼
Inspect Related Packets
      │
      ▼
Determine Root Cause
```

This structured approach significantly reduces investigation time.

---

# 8. Practical Analysis Scenarios

## Slow Website

Expert Information reveals:

- TCP Retransmissions
- High Response Times
- Duplicate ACKs

---

## Packet Loss

Symptoms:

- Numerous retransmissions
- Duplicate ACKs
- Out-of-order packets

---

## Server Connectivity Problems

Possible findings:

- TCP Reset
- Connection Refused
- Timeout

---

## Malware Investigation

Expert Information may reveal:

- Abnormal protocol behavior
- Unexpected resets
- Malformed packets
- Unusual communication patterns

These indicators should be correlated with packet-level analysis.

---

# 9. Best Practices

When using Expert Information:

- Review Errors first.
- Investigate Warnings next.
- Correlate findings with IO Graphs.
- Use Display Filters to isolate related packets.
- Verify suspicious events manually.
- Do not rely solely on automated analysis.

Expert Information is a guide—not a replacement for analyst expertise.

---

# 10. Common Mistakes

## Assuming Every Warning is a Problem

Some warnings occur during normal network operation.

Always investigate the surrounding packets.

---

## Ignoring Informational Events

Chat and Note messages can provide valuable context during investigations.

---

## Skipping Manual Verification

Expert Information highlights potential issues but does not explain their exact cause.

Packet-level inspection remains essential.

---

## Treating Expert Information as a Security Scanner

Expert Information detects protocol anomalies, not vulnerabilities.

It should not be considered a vulnerability assessment tool.

---

# 11. Summary

After completing this course, you should understand:

- What Expert Information is
- Why it is valuable
- Severity levels
- Event categories
- Common expert events
- Practical investigation workflows
- Best practices
- Common mistakes

Expert Information provides an intelligent starting point for network investigations by automatically highlighting significant events within captured traffic.

---

# Key Takeaways

✓ Expert Information automatically detects unusual network events.

✓ Events are grouped by severity and category.

✓ TCP retransmissions and duplicate ACKs are among the most common warnings.

✓ Errors should always be investigated carefully.

✓ Expert Information is most effective when combined with packet-level analysis.

---

# Next Course

## Course 16

**Exporting Data**