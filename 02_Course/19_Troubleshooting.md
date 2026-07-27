# Wireshark Master Academy

# Course 19

# Best Practices

---

## Course Information

**Course Number:** 19

**Difficulty:** Intermediate

**Estimated Reading Time:** 40–55 Minutes

**Prerequisites:** Course 18 – Performance Tips

---

# Table of Contents

1. Introduction
2. Capture Only What You Need
3. Keep the Original Capture Safe
4. Use Filters Effectively
5. Organize Your Workflow
6. Document Your Investigation
7. Validate Your Findings
8. Protect Sensitive Information
9. Automate Repetitive Tasks
10. Continue Learning
11. Real-World Workflow
12. Best Practices Checklist
13. Common Mistakes
14. Summary

---

# 1. Introduction

Throughout this academy, you have learned how to:

- Capture traffic
- Analyze packets
- Apply filters
- Read protocols
- Generate statistics
- Export findings
- Use TShark
- Improve performance

Knowing the features of Wireshark is only part of becoming a skilled analyst.

Professional analysts also follow consistent workflows and best practices.

These practices improve:

- Accuracy
- Speed
- Documentation quality
- Team collaboration
- Investigation reproducibility

---

## Simple Definition

Imagine two mechanics repairing the same car.

Mechanic A randomly removes parts.

Mechanic B follows a structured checklist.

Although both may eventually solve the problem, the second mechanic works faster, makes fewer mistakes, and can explain every step.

Network analysis is no different.

```text
Knowledge

+

Good Workflow

=

Professional Investigation
```

---

# 2. Capture Only What You Need

One of the biggest mistakes beginners make is capturing everything.

Large captures become difficult to analyze.

Instead, identify:

- Target device
- Target protocol
- Target application
- Time window

Example

Instead of:

```text
Entire Company Network
```

Capture:

```text
Only DNS Server

Only Web Server

Only Client

Only Specific VLAN
```

Smaller captures mean:

- Faster analysis
- Lower RAM usage
- Easier troubleshooting

---

# 3. Keep the Original Capture Safe

Never modify your original evidence.

Instead:

```text
Original Capture

↓

Create Copy

↓

Analyze Copy

↓

Export Results
```

Advantages:

- Preserves evidence
- Prevents accidental modification
- Supports forensic investigations
- Enables repeated analysis

This is especially important during incident response and digital forensics.

---

# 4. Use Filters Effectively

Avoid manually scrolling through thousands of packets.

Instead, use:

## Capture Filters

Reduce unnecessary packets before capture begins.

Example

```text
host 192.168.1.25
```

---

## Display Filters

Focus only on relevant packets after the capture.

Examples

```text
dns
```

```text
http
```

```text
tcp.flags.syn == 1
```

```text
ip.addr == 10.10.10.15
```

Good filtering dramatically reduces investigation time.

---

# 5. Organize Your Workflow

Professional analysts rarely jump randomly between packets.

A structured workflow is more effective.

Example:

```text
Capture Traffic

↓

Protocol Hierarchy

↓

Endpoints

↓

Conversations

↓

IO Graphs

↓

Expert Information

↓

Display Filters

↓

Packet Inspection

↓

Export Results

↓

Documentation
```

Following a consistent process ensures important evidence is not overlooked.

---

# 6. Document Your Investigation

A good investigation is useless if no one can understand it later.

Always document:

- Investigation objective
- Capture location
- Capture duration
- Applied filters
- Important packets
- Findings
- Conclusions

Example

```text
Incident:

Slow Web Server

Display Filter:

http

Observation:

Large number of TCP Retransmissions

Conclusion:

Packet loss between client and server
```

Documentation is as important as the analysis itself.

---

# 7. Validate Your Findings

Do not trust the first conclusion you reach.

Instead:

```text
Observation

↓

Verify

↓

Compare

↓

Confirm
```

For example:

Traffic spike

↓

Check IO Graph

↓

Review Conversations

↓

Inspect Packets

↓

Confirm Cause

Professional analysts verify before reporting.

---

# 8. Protect Sensitive Information

Packet captures may contain confidential information.

Examples include:

- Passwords (unencrypted protocols)
- Email addresses
- Authentication tokens
- Cookies
- Session IDs
- Internal IP addresses
- Usernames

Before sharing a capture:

- Remove unnecessary packets.
- Export only relevant traffic.
- Review sensitive fields.
- Follow organizational security policies.

Protecting sensitive information is a professional responsibility.

---

# 9. Automate Repetitive Tasks

If you perform the same analysis repeatedly, automate it.

Examples:

- Daily DNS reports
- HTTP statistics
- Endpoint extraction
- TLS analysis
- Protocol summaries

Use:

- TShark
- Bash
- PowerShell
- Python

Automation reduces human error and saves time.

---

# 10. Continue Learning

Wireshark supports thousands of protocols.

Learning never truly ends.

Continue studying:

- TCP internals
- TLS
- HTTP/2
- HTTP/3
- QUIC
- IPv6
- SMB
- Kerberos
- LDAP
- DNSSEC
- Industrial protocols
- Cloud networking

The more protocols you understand, the more effective your packet analysis becomes.

---

# 11. Real-World Workflow

Example SOC Investigation

```text
Receive Alert

↓

Collect PCAP

↓

Review Protocol Hierarchy

↓

Identify Endpoints

↓

Review Conversations

↓

Generate IO Graphs

↓

Open Expert Information

↓

Apply Display Filters

↓

Inspect Suspicious Packets

↓

Export Evidence

↓

Write Incident Report
```

This workflow is commonly used in Security Operations Centers (SOCs).

---

# 12. Best Practices Checklist

Before finishing an investigation, verify the following:

✓ Original capture preserved

✓ Capture filters documented

✓ Display filters documented

✓ Important packets bookmarked

✓ Statistics reviewed

✓ IO Graphs analyzed

✓ Expert Information reviewed

✓ Sensitive data protected

✓ Findings validated

✓ Report completed

---

# 13. Common Mistakes

## Relying Only on Colors

Coloring Rules help navigation but should never replace packet analysis.

---

## Ignoring Statistics

Many problems become obvious in the Statistics window before examining individual packets.

---

## Jumping to Conclusions

A single suspicious packet does not necessarily indicate an attack.

Always collect additional evidence.

---

## Poor Documentation

Weeks later, you may forget:

- Why packets were captured
- Which filters were applied
- Which conclusions were reached

Good documentation prevents this.

---

## Ignoring Automation

Manual analysis is valuable, but repetitive tasks should be automated whenever possible.

---

# 14. Summary

After completing this course, you should understand:

- Professional investigation habits
- Effective capture strategies
- Safe evidence handling
- Efficient filtering
- Structured workflows
- Proper documentation
- Validation techniques
- Sensitive data protection
- Automation opportunities
- Common analyst mistakes

These best practices help transform technical knowledge into professional, repeatable, and reliable packet analysis workflows.

---

# Key Takeaways

✓ Capture only relevant traffic.

✓ Preserve original evidence.

✓ Apply filters strategically.

✓ Follow a structured investigation workflow.

✓ Document every important step.

✓ Verify conclusions before reporting.

✓ Protect sensitive information.

✓ Automate repetitive analysis tasks.

---

# Next Course

## Course 20

**Real-World Workflows**