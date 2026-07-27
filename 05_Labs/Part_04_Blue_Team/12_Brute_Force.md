# Lab 12 — Brute Force Detection

> Detect and analyze brute-force authentication attacks using Wireshark.

---

# Overview

A brute-force attack attempts to gain unauthorized access by repeatedly trying different username and password combinations.

Attackers commonly target services such as:

- SSH
- FTP
- HTTP Login Pages
- RDP
- SMB

Although the credentials themselves may be encrypted, brute-force attacks generate distinctive network patterns that can be detected through packet analysis.

In this lab, you will generate a brute-force attack in a controlled environment, capture the traffic, and identify indicators commonly used by SOC analysts.

---

# Learning Objectives

After completing this lab, you will be able to:

- Recognize brute-force attack patterns.
- Analyze repeated authentication attempts.
- Identify failed login behavior.
- Apply protocol-specific display filters.
- Detect abnormal connection frequency.
- Recognize indicators of credential attacks.

---

# Difficulty

⭐⭐⭐☆☆ Intermediate

---

# Estimated Time

30–45 Minutes

---

# Prerequisites

- Wireshark installed
- Kali Linux (recommended)
- Target machine with SSH or FTP enabled
- Hydra installed (recommended)
- Completion of Lab 11

---

# Lab Environment

| Component | Value |
|----------|-------|
| Attacker | Kali Linux |
| Target | Metasploitable / Ubuntu / Windows |
| Tool | Hydra (or similar) |
| Capture Tool | Wireshark |

---

# Background

Unlike a port scan, a brute-force attack focuses on authentication rather than service discovery.

Typical workflow:

```text
Attacker

↓

Login Attempt

↓

Authentication Failed

↓

Login Attempt

↓

Authentication Failed

↓

...

↓

Successful Login (Optional)
```

This repeated pattern creates recognizable traffic.

---

# Step 1 — Start Wireshark

Launch Wireshark.

Start capturing packets on the interface connected to the target.

---

# Step 2 — Generate a Brute-Force Attack

Example using SSH:

```bash
hydra -l admin -P passwords.txt ssh://192.168.56.20
```

Alternatively, use an FTP or HTTP login service.

Allow several authentication attempts to complete.

---

# Step 3 — Stop Packet Capture

Stop the capture after sufficient traffic has been collected.

---

# Step 4 — Filter the Target Protocol

For SSH:

```text
tcp.port == 22
```

For FTP:

```text
tcp.port == 21
```

For HTTP:

```text
http
```

Observe the authentication traffic.

---

# Step 5 — Identify Repeated Connections

Look for:

- Frequent TCP connections.
- Repeated authentication attempts.
- Short intervals between requests.
- Multiple failed sessions.

Questions:

- How many login attempts occurred?
- How quickly were they sent?

---

# Step 6 — Analyze Connection Patterns

Inspect:

- Source IP
- Destination IP
- Source Port
- Destination Port

Determine whether one client is repeatedly connecting to the same service.

---

# Step 7 — Inspect TCP Behavior

Apply:

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

Observe how many new TCP sessions are created.

A brute-force attack often creates numerous short-lived connections.

---

# Step 8 — Analyze Timing

Navigate to:

```text
Statistics

↓

Conversations
```

Observe:

- Number of packets
- Duration
- Bytes transferred

Does the traffic appear automated?

---

# Step 9 — Apply Additional Filters

SSH

```text
tcp.port == 22
```

FTP

```text
tcp.port == 21
```

HTTP

```text
http
```

TCP Reset

```text
tcp.flags.reset == 1
```

Failed TCP Connections

```text
tcp.analysis.retransmission
```

---

# Step 10 — Save the Capture

Save the capture as:

```text
lab12_bruteforce_detection.pcapng
```

---

# Troubleshooting

## No Authentication Traffic

Possible causes:

- Wrong interface selected.
- Attack did not execute.
- Wrong target IP.

---

## No Repeated Connections

Possible causes:

- Attack stopped too early.
- Very small password list.
- Service unavailable.

---

## Authentication Success

If a login succeeds early, the attack may terminate before generating many failed attempts.

Repeat with a larger password list if appropriate for your lab.

---

# Lab Checklist

Before continuing, ensure that:

- Authentication traffic was captured.
- Multiple login attempts were identified.
- Source and destination hosts were identified.
- Timing patterns were analyzed.
- Display filters were applied.
- Capture file was saved.

---

# Challenge

Perform brute-force attempts against two different services.

Examples:

- SSH
- FTP

Compare:

- Number of connections.
- Packet count.
- Session duration.
- Server responses.

Which protocol generates the most noticeable traffic pattern?

---

# Bonus Challenge

Perform one normal login and one brute-force attack.

Compare:

- Number of TCP sessions.
- Timing between connections.
- Total packets.
- Overall network behavior.

How could a SOC analyst distinguish legitimate user activity from an automated attack?

---

# Blue Team Notes

Common indicators of brute-force attacks include:

- Many authentication attempts from a single IP.
- High connection rate.
- Repeated failed logins.
- Multiple short-lived TCP sessions.
- Consistent timing between attempts.

These indicators are frequently correlated with authentication logs, IDS alerts, and firewall events.

---

# Key Takeaways

- Brute-force attacks generate recognizable network patterns.
- Repeated authentication attempts are a strong indicator of malicious activity.
- Wireshark helps visualize connection frequency and timing.
- Network evidence should be combined with host and authentication logs during incident investigations.

---

# Next Lab

➡ **Lab 13 — Malware Traffic Analysis**

In the next lab, you will analyze simulated malware network traffic, identify command-and-control (C2) communication, inspect suspicious DNS and HTTP requests, and recognize common indicators of compromise.