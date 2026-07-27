# Wireshark Master Academy

# Course 08

# Display Filters

---

## Course Information

**Course Number:** 08

**Difficulty:** Beginner

**Estimated Reading Time:** 60–75 Minutes

**Prerequisites:** Course 07 – Capture Filters

---

# Table of Contents

1. What are Display Filters?
2. Why Use Display Filters?
3. Display Filters vs Capture Filters
4. Display Filter Syntax
5. Comparison Operators
6. Logical Operators
7. Common Display Filters
8. Advanced Display Filters
9. Filter Expressions
10. Coloring with Display Filters
11. Best Practices
12. Common Mistakes
13. Summary

---

# 1. What are Display Filters?

Display Filters determine **which captured packets are visible** inside Wireshark.

Unlike Capture Filters, Display Filters do **not** remove packets from the capture file.

Instead, they temporarily hide packets that do not match the filter.

This allows analysts to focus only on the traffic relevant to their investigation.

---

## Simple Definition

Imagine reading a 500-page book while looking only for pages mentioning "Wireshark."

Instead of tearing out the other pages, you simply hide them temporarily.

Display Filters work exactly the same way.

```text
Captured Packets
        │
        ▼
 Display Filter
        │
 ┌──────┴──────┐
 ▼             ▼
Shown       Hidden
```

The hidden packets are still present in the capture.

---

# 2. Why Use Display Filters?

Modern packet captures often contain thousands or millions of packets.

Finding useful information without filtering is extremely difficult.

Display Filters help you:

- Focus on specific protocols
- Investigate a single conversation
- Find errors quickly
- Troubleshoot applications
- Analyze suspicious traffic
- Reduce visual clutter

---

# 3. Display Filters vs Capture Filters

Although their names are similar, they serve different purposes.

| Feature | Capture Filter | Display Filter |
|----------|----------------|----------------|
| Applied Before Capture | ✓ | ✗ |
| Applied After Capture | ✗ | ✓ |
| Removes Packets | ✓ | ✗ |
| Hides Packets | ✗ | ✓ |
| Syntax | BPF | Wireshark Filter Language |

Remember:

**Capture Filters decide what to save.**

**Display Filters decide what to show.**

---

# 4. Display Filter Syntax

Display Filters use the Wireshark Display Filter Language.

General syntax:

```text
field operator value
```

Example:

```text
ip.addr == 192.168.1.10
```

This displays every packet involving that IP address.

---

## Common Fields

| Field | Description |
|--------|-------------|
| ip.addr | Source or Destination IP |
| ip.src | Source IP |
| ip.dst | Destination IP |
| tcp.port | TCP Port |
| udp.port | UDP Port |
| http | HTTP Traffic |
| dns | DNS Traffic |
| tls | TLS Traffic |
| arp | ARP Traffic |
| icmp | ICMP Traffic |

---

# 5. Comparison Operators

Display Filters support several comparison operators.

| Operator | Meaning |
|-----------|---------|
| == | Equal |
| != | Not Equal |
| > | Greater Than |
| < | Less Than |
| >= | Greater or Equal |
| <= | Less or Equal |
| contains | Contains text |
| matches | Regular Expression |

Example:

```text
tcp.port == 80
```

---

# 6. Logical Operators

Logical operators combine multiple conditions.

## AND

```text
ip.addr == 192.168.1.10 and tcp
```

---

## OR

```text
http or dns
```

---

## NOT

```text
not arp
```

---

## Parentheses

```text
(http or https) and ip.addr == 192.168.1.10
```

Parentheses improve readability and control evaluation order.

---

# 7. Common Display Filters

## HTTP

```text
http
```

---

## HTTPS (TLS)

```text
tls
```

---

## DNS

```text
dns
```

---

## TCP

```text
tcp
```

---

## UDP

```text
udp
```

---

## ICMP

```text
icmp
```

---

## ARP

```text
arp
```

---

## IPv4

```text
ip
```

---

## IPv6

```text
ipv6
```

---

## SSH

```text
ssh
```

---

## FTP

```text
ftp
```

---

## DHCP

```text
dhcp
```

---

## Display One Host

```text
ip.addr == 192.168.1.100
```

---

## Display Source Host

```text
ip.src == 192.168.1.100
```

---

## Display Destination Host

```text
ip.dst == 192.168.1.100
```

---

## Display TCP Port

```text
tcp.port == 443
```

---

## Display UDP Port

```text
udp.port == 53
```

---

# 8. Advanced Display Filters

Display Filters support very powerful searches.

## Retransmissions

```text
tcp.analysis.retransmission
```

---

## Duplicate ACKs

```text
tcp.analysis.duplicate_ack
```

---

## TCP Reset

```text
tcp.flags.reset == 1
```

---

## SYN Packets

```text
tcp.flags.syn == 1
```

---

## FIN Packets

```text
tcp.flags.fin == 1
```

---

## HTTP GET Requests

```text
http.request.method == "GET"
```

---

## HTTP POST Requests

```text
http.request.method == "POST"
```

---

## DNS Queries

```text
dns.flags.response == 0
```

---

## DNS Responses

```text
dns.flags.response == 1
```

---

# 9. Filter Expressions

Display Filters can inspect protocol fields directly.

Example:

```text
ip.src == 192.168.1.5
```

Meaning:

- Protocol → IP
- Field → Source Address
- Operator → Equal
- Value → 192.168.1.5

More complex example:

```text
tcp.port == 443 and ip.dst == 192.168.1.10
```

This displays HTTPS traffic sent to the specified destination.

---

# 10. Coloring with Display Filters

Wireshark uses Display Filters to create Coloring Rules.

Example:

```text
tcp.flags.reset == 1
```

Every TCP Reset packet can automatically appear in a specific color.

Benefits include:

- Faster investigations
- Easier protocol identification
- Improved visibility
- Reduced analysis time

---

# 11. Best Practices

When using Display Filters:

- Start with broad filters.
- Gradually narrow the results.
- Use protocol names whenever possible.
- Combine filters logically.
- Save frequently used filters.
- Verify syntax before applying.

---

# 12. Common Mistakes

## Using Capture Filter Syntax

Incorrect:

```text
host 192.168.1.1
```

Correct:

```text
ip.addr == 192.168.1.1
```

---

## Typographical Errors

Incorrect field names produce invalid filters.

Wireshark highlights syntax errors automatically.

---

## Overly Complex Filters

Very long filter expressions become difficult to maintain.

Break complex investigations into multiple simpler filters.

---

## Assuming Hidden Means Deleted

Display Filters never delete captured packets.

They only control visibility.

---

# 13. Summary

After completing this course, you should understand:

- What Display Filters are
- How they differ from Capture Filters
- Display Filter syntax
- Comparison operators
- Logical operators
- Common protocol filters
- Advanced analysis filters
- Coloring Rules
- Best practices
- Common mistakes

Display Filters are one of Wireshark's most powerful features and are essential for efficient packet analysis.

---

# Key Takeaways

✓ Display Filters control visibility, not capture.

✓ They use Wireshark's own filter language.

✓ Complex investigations often require multiple filters.

✓ Advanced filters help identify network anomalies.

✓ Mastering Display Filters dramatically improves analysis efficiency.

---

# Next Course

## Course 09

**Follow Stream**