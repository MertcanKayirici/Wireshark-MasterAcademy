# Wireshark Master Academy

# Course 14

# IO Graphs

---

## Course Information

**Course Number:** 14

**Difficulty:** Intermediate

**Estimated Reading Time:** 45–60 Minutes

**Prerequisites:** Course 13 – Statistics

---

# Table of Contents

1. What are IO Graphs?
2. Why Use IO Graphs?
3. Opening IO Graphs
4. Understanding the Interface
5. Graph Configuration
6. Using Display Filters
7. Common Graph Types
8. Practical Analysis Scenarios
9. Best Practices
10. Common Mistakes
11. Summary

---

# 1. What are IO Graphs?

IO (Input/Output) Graphs provide a graphical representation of network traffic over time.

Instead of reading thousands of packets individually, IO Graphs visualize traffic patterns, making it easier to identify spikes, drops, and unusual activity.

IO Graphs are one of Wireshark's most powerful visualization tools.

---

## Simple Definition

Imagine monitoring electricity usage in a building.

Rather than reading every meter every second, you observe a graph showing power consumption throughout the day.

IO Graphs work similarly for network traffic.

```text
Thousands of Packets
         │
         ▼
     IO Graph
         │
         ▼
Traffic Visualization
```

---

# 2. Why Use IO Graphs?

Packet captures often contain millions of packets.

Reading them individually is inefficient.

IO Graphs help analysts:

- Detect traffic spikes
- Identify packet loss
- Discover network congestion
- Compare protocols
- Monitor bandwidth usage
- Investigate attacks
- Visualize communication trends

Graphs make abnormal behavior much easier to recognize.

---

# 3. Opening IO Graphs

Navigate to:

```text
Statistics

↓

IO Graphs
```

The IO Graph window displays one or more graphs representing packet activity over time.

Each graph can visualize different types of traffic.

---

# 4. Understanding the Interface

The IO Graph window contains several components.

| Component | Description |
|-----------|-------------|
| Graph Area | Displays traffic over time |
| Filter Field | Selects which packets to graph |
| Y Axis | Packet count, bytes, or bits |
| X Axis | Time |
| Graph List | Multiple graph configurations |

Example:

```text
Packets

1200 │
1000 │
 800 │
 600 │      ▲
 400 │    ▲ ▲
 200 │  ▲   ▲
   0 └────────────────────► Time
```

---

# 5. Graph Configuration

Each graph can be customized.

Common options include:

- Display Filter
- Color
- Style
- Interval
- Calculation Type

Available calculations include:

- Packets per Tick
- Bytes per Tick
- Bits per Tick
- Average
- Maximum
- Minimum

This flexibility allows analysts to focus on specific aspects of network activity.

---

# 6. Using Display Filters

IO Graphs support Display Filters.

Example:

Only HTTP traffic:

```text
http
```

Only DNS traffic:

```text
dns
```

Only TCP traffic:

```text
tcp
```

Only HTTPS traffic:

```text
tls
```

Only traffic from one host:

```text
ip.addr == 192.168.1.10
```

Each graph may use a different filter, allowing multiple traffic types to be compared simultaneously.

---

# 7. Common Graph Types

## Total Traffic

Displays all captured packets.

Useful for obtaining an overview of network activity.

---

## HTTP Traffic

Filter:

```text
http
```

Shows web application activity.

---

## DNS Activity

Filter:

```text
dns
```

Useful for detecting bursts of DNS requests.

---

## TCP Retransmissions

Filter:

```text
tcp.analysis.retransmission
```

Highlights periods of network instability.

---

## ICMP Activity

Filter:

```text
icmp
```

Useful for monitoring Ping traffic.

---

## TLS Traffic

Filter:

```text
tls
```

Visualizes encrypted communications.

---

# 8. Practical Analysis Scenarios

## Detecting a DDoS Attack

Symptoms:

- Sudden traffic spike
- Large number of packets
- Continuous high activity

IO Graphs clearly display abnormal traffic peaks.

---

## Finding Packet Loss

Filter:

```text
tcp.analysis.retransmission
```

Frequent retransmissions often indicate:

- Congestion
- Packet loss
- Network instability

---

## Monitoring Web Traffic

Filter:

```text
http
```

Observe:

- Busy periods
- Quiet periods
- Request frequency

---

## Comparing Multiple Protocols

Example:

Graph 1:

```text
http
```

Graph 2:

```text
dns
```

Graph 3:

```text
tls
```

Comparing graphs reveals how different protocols behave during the same capture.

---

# 9. Best Practices

When using IO Graphs:

- Begin with total traffic.
- Add protocol-specific graphs.
- Use meaningful Display Filters.
- Compare multiple graphs.
- Investigate unexpected spikes.
- Confirm graph observations with packet analysis.

Graphs provide an overview but should always be validated with packet inspection.

---

# 10. Common Mistakes

## Using Overly Broad Filters

Graphing all traffic may hide important protocol-specific behavior.

---

## Ignoring Time Scale

Different interval sizes may produce very different visualizations.

Always verify the selected interval.

---

## Assuming Every Spike Indicates an Attack

Traffic spikes may result from:

- Software updates
- File transfers
- Backups
- Video streaming

Always investigate the underlying packets.

---

## Relying Only on Graphs

IO Graphs summarize traffic but do not explain why events occurred.

Detailed packet analysis is still necessary.

---

# 11. Summary

After completing this course, you should understand:

- What IO Graphs are
- Why they are useful
- How to open IO Graphs
- Graph components
- Graph configuration
- Display Filter integration
- Practical investigation scenarios
- Best practices
- Common mistakes

IO Graphs transform raw packet data into visual insights, helping analysts quickly identify trends, anomalies, and performance issues.

---

# Key Takeaways

✓ IO Graphs visualize network traffic over time.

✓ Display Filters can generate protocol-specific graphs.

✓ Multiple graphs can be compared simultaneously.

✓ Traffic spikes should always be investigated further.

✓ IO Graphs are an essential tool for performance analysis and incident response.

---

# Next Course

## Course 15

**Expert Information**