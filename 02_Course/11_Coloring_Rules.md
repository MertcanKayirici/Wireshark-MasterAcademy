# Wireshark Master Academy

# Course 11

# Coloring Rules

---

## Course Information

**Course Number:** 11

**Difficulty:** Intermediate

**Estimated Reading Time:** 35–50 Minutes

**Prerequisites:** Course 10 – Name Resolution

---

# Table of Contents

1. What are Coloring Rules?
2. Why Use Coloring Rules?
3. How Coloring Rules Work
4. Default Coloring Rules
5. Creating Custom Coloring Rules
6. Coloring Rule Priority
7. Practical Examples
8. Managing Coloring Rules
9. Best Practices
10. Summary

---

# 1. What are Coloring Rules?

Coloring Rules allow Wireshark to automatically highlight packets based on specific conditions.

Instead of manually identifying packets, Wireshark applies different background and text colors according to user-defined rules.

This makes important traffic easier to identify during packet analysis.

---

## Simple Definition

Imagine reading a textbook with different colored highlighters.

- Yellow for important concepts
- Red for mistakes
- Green for definitions
- Blue for examples

Coloring Rules work the same way for network packets.

```text
Packet List

Green  → Normal Traffic

Yellow → Warnings

Red    → Errors

Blue   → DNS

Purple → HTTP
```

Colors help analysts recognize patterns much faster.

---

# 2. Why Use Coloring Rules?

Large packet captures often contain thousands of packets.

Without visual organization, important events can easily be overlooked.

Coloring Rules help analysts:

- Detect errors quickly
- Identify protocols
- Spot suspicious traffic
- Separate client and server communication
- Recognize retransmissions
- Improve investigation speed

Visual analysis is often much faster than reading packet details individually.

---

# 3. How Coloring Rules Work

Every packet is compared against a list of filter expressions.

If a packet matches a rule, Wireshark applies the corresponding colors.

Workflow:

```text
Captured Packet
        │
        ▼
Check Rule #1
        │
 Match?
        │
   Yes
        ▼
Apply Color

Otherwise

Check Rule #2
```

The first matching rule is usually applied, depending on rule priority.

---

# 4. Default Coloring Rules

Wireshark includes many predefined Coloring Rules.

Examples include:

| Traffic | Typical Purpose |
|----------|-----------------|
| TCP | General TCP traffic |
| UDP | UDP traffic |
| HTTP | Web requests |
| DNS | DNS packets |
| ARP | Address Resolution Protocol |
| ICMP | Ping traffic |
| TCP Retransmissions | Network issues |
| TCP Reset | Connection termination |
| Bad TCP | TCP anomalies |

These rules provide immediate visual feedback after installation.

---

# 5. Creating Custom Coloring Rules

Users can create their own Coloring Rules using Display Filter expressions.

General workflow:

```text
View

↓

Coloring Rules

↓

New Rule

↓

Enter Filter

↓

Choose Colors

↓

Save
```

Example:

Rule Name:

```text
HTTPS Traffic
```

Filter:

```text
tcp.port == 443
```

Every HTTPS packet will now appear using the selected colors.

---

# 6. Coloring Rule Priority

Sometimes a packet matches multiple Coloring Rules.

Example:

A packet may be:

- TCP
- HTTPS
- Retransmission

Which color should Wireshark display?

Rule priority determines the result.

```text
Rule 1
   │
Match?
   │
 Yes
   ▼
Stop

Otherwise

Rule 2
```

Rules near the top of the list generally have higher priority.

Proper ordering prevents unexpected colors.

---

# 7. Practical Examples

## DNS Packets

Filter:

```text
dns
```

Purpose:

Quickly identify all DNS traffic.

---

## HTTP Requests

Filter:

```text
http
```

Purpose:

Highlight web traffic.

---

## TCP Retransmissions

Filter:

```text
tcp.analysis.retransmission
```

Purpose:

Identify possible network congestion or packet loss.

---

## TCP Reset

Filter:

```text
tcp.flags.reset == 1
```

Purpose:

Locate unexpected connection terminations.

---

## ICMP

Filter:

```text
icmp
```

Purpose:

Highlight Ping requests and responses.

---

## Suspicious Host

Filter:

```text
ip.addr == 192.168.1.200
```

Purpose:

Track communication involving a specific device.

---

# 8. Managing Coloring Rules

Coloring Rules can be:

- Enabled
- Disabled
- Edited
- Deleted
- Reordered
- Exported (through profile configuration)

Maintaining a well-organized rule set improves long-term usability.

Many analysts create different profiles with different Coloring Rules for:

- Incident Response
- Malware Analysis
- Network Troubleshooting
- Threat Hunting

---

# 9. Best Practices

When working with Coloring Rules:

- Keep colors consistent.
- Use meaningful rule names.
- Avoid creating too many similar rules.
- Prioritize critical traffic.
- Test every rule before using it in production.
- Review rules periodically.

Good Coloring Rules improve productivity without creating visual clutter.

---

# 10. Summary

After completing this course, you should understand:

- What Coloring Rules are
- Why they improve packet analysis
- How Coloring Rules work
- Default Wireshark Coloring Rules
- Creating custom rules
- Rule priority
- Practical examples
- Managing Coloring Rules
- Best practices

Coloring Rules provide an effective visual layer that helps analysts identify important traffic quickly and efficiently.

---

# Key Takeaways

✓ Coloring Rules visually classify packets.

✓ They are based on Display Filter expressions.

✓ Default rules cover many common protocols and events.

✓ Custom rules can be created for specific investigation needs.

✓ Well-designed Coloring Rules significantly improve analysis speed.

---

# Next Course

## Course 12

**Profiles**