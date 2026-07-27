# Wireshark Master Academy

# Course 07

# Capture Filters

---

## Course Information

**Course Number:** 07

**Difficulty:** Beginner

**Estimated Reading Time:** 45–60 Minutes

**Prerequisites:** Course 06 – Understanding Packet Structure

---

# Table of Contents

1. What are Capture Filters?
2. Why Use Capture Filters?
3. How Capture Filters Work
4. Capture Filters vs Display Filters
5. Basic Capture Filter Syntax
6. Common Capture Filters
7. Combining Capture Filters
8. Best Practices
9. Common Mistakes
10. Summary

---

# 1. What are Capture Filters?

Capture Filters determine **which packets Wireshark records** during a packet capture.

Unlike Display Filters, Capture Filters work **before packets are saved**.

Only packets matching the specified filter are captured.

This helps reduce:

- Unnecessary traffic
- Memory usage
- CPU usage
- Capture file size

---

## Simple Definition

Imagine placing a security guard at the entrance of a building.

The guard only allows specific people inside.

Everyone else is turned away.

Capture Filters work the same way.

```text
Incoming Network Traffic
          │
          ▼
   Capture Filter
          │
 ┌────────┴────────┐
 ▼                 ▼
Capture         Ignore
```

Only approved packets are stored.

---

# 2. Why Use Capture Filters?

Modern networks generate thousands or even millions of packets.

Capturing everything may result in:

- Very large PCAP files
- Slow analysis
- High storage usage
- Increased CPU consumption

Capture Filters allow analysts to collect only relevant traffic.

Common examples include:

- HTTP traffic
- DNS requests
- SSH sessions
- Specific IP addresses
- Specific TCP or UDP ports

---

# 3. How Capture Filters Work

Capture Filters are applied **before** packet capture begins.

Workflow:

```text
Network Traffic
        │
        ▼
Capture Filter
        │
        ▼
Packet Matches?
   │          │
 Yes         No
   │          │
   ▼          ▼
Captured   Discarded
```

Packets that do not match the filter are never saved.

---

# 4. Capture Filters vs Display Filters

Many beginners confuse these two concepts.

| Feature | Capture Filter | Display Filter |
|----------|----------------|----------------|
| Applied Before Capture | ✓ | ✗ |
| Applied After Capture | ✗ | ✓ |
| Reduces File Size | ✓ | ✗ |
| Hides Packets | ✗ | ✓ |
| Uses BPF Syntax | ✓ | ✗ |

A simple way to remember:

- **Capture Filters decide what to record.**
- **Display Filters decide what to show.**

---

# 5. Basic Capture Filter Syntax

Capture Filters use **Berkeley Packet Filter (BPF)** syntax.

General format:

```text
keyword value
```

Example:

```text
host 192.168.1.10
```

This captures traffic involving the specified host.

---

## Common Keywords

| Keyword | Description |
|----------|-------------|
| host | Match an IP address |
| src | Source address |
| dst | Destination address |
| port | TCP or UDP port |
| tcp | TCP traffic |
| udp | UDP traffic |
| icmp | ICMP traffic |
| arp | ARP traffic |
| net | Network range |

---

# 6. Common Capture Filters

## Capture All TCP Traffic

```text
tcp
```

---

## Capture All UDP Traffic

```text
udp
```

---

## Capture HTTP Traffic

```text
tcp port 80
```

---

## Capture HTTPS Traffic

```text
tcp port 443
```

---

## Capture DNS Traffic

```text
port 53
```

---

## Capture SSH

```text
tcp port 22
```

---

## Capture ICMP

```text
icmp
```

---

## Capture Traffic From One Host

```text
host 192.168.1.100
```

---

## Capture Traffic From Source

```text
src host 192.168.1.100
```

---

## Capture Traffic To Destination

```text
dst host 192.168.1.100
```

---

## Capture an Entire Network

```text
net 192.168.1.0/24
```

---

# 7. Combining Capture Filters

Multiple conditions can be combined using logical operators.

---

## AND

Both conditions must be true.

```text
tcp and port 443
```

---

## OR

Either condition can be true.

```text
port 80 or port 443
```

---

## NOT

Exclude specific traffic.

```text
not arp
```

---

## Complex Example

```text
host 192.168.1.10 and tcp port 443
```

This captures HTTPS traffic involving the specified host.

---

# 8. Best Practices

When using Capture Filters:

- Capture only what you need.
- Test filters before long captures.
- Keep filters as simple as possible.
- Record filter settings for documentation.
- Verify captured packets before ending the session.
- Prefer Display Filters when unsure what traffic will be needed later.

---

# 9. Common Mistakes

## Confusing Capture and Display Filters

One of the most common beginner mistakes.

Remember:

Capture Filters cannot be applied after packets have already been captured.

---

## Using an Incorrect Interface

Even a perfect Capture Filter will collect nothing if the wrong network interface is selected.

---

## Filtering Too Much

Overly restrictive filters may exclude important packets needed for troubleshooting.

---

## Filtering Too Little

Capturing all traffic can produce extremely large capture files that are difficult to analyze.

---

# 10. Summary

After completing this course, you should understand:

- What Capture Filters are
- Why they are important
- How they work
- The difference between Capture Filters and Display Filters
- Basic BPF syntax
- Common Capture Filter examples
- Logical operators
- Best practices
- Common mistakes

Capture Filters are an essential skill for efficient packet collection and are the first step toward focused network analysis.

---

# Key Takeaways

✓ Capture Filters determine which packets are recorded.

✓ They use Berkeley Packet Filter (BPF) syntax.

✓ They reduce capture size and improve performance.

✓ They cannot be applied after the capture has finished.

✓ Simple filters are usually easier to maintain and troubleshoot.

---

# Next Course

## Course 08

**Display Filters**