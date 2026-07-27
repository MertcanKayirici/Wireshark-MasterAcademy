# Wireshark Master Academy

# Course 10

# Name Resolution

---

## Course Information

**Course Number:** 10

**Difficulty:** Intermediate

**Estimated Reading Time:** 35–50 Minutes

**Prerequisites:** Course 09 – Follow Stream

---

# Table of Contents

1. What is Name Resolution?
2. Why Name Resolution Matters
3. Types of Name Resolution
4. DNS Name Resolution
5. MAC Address Resolution
6. Network Name Resolution in Wireshark
7. Configuring Name Resolution
8. Advantages and Disadvantages
9. Best Practices
10. Summary

---

# 1. What is Name Resolution?

Name Resolution is the process of translating human-readable names or hardware addresses into more meaningful information.

Computers communicate using numerical addresses, but humans prefer descriptive names.

For example:

```text
google.com

↓

142.250.190.78
```

Instead of remembering IP addresses, users simply type domain names.

Wireshark can automatically perform these translations during packet analysis.

---

## Simple Definition

Imagine looking at a phone number.

```text
+90 555 123 45 67
```

Without a contact list, it is just a number.

With your contacts:

```text
Ahmet
```

The number becomes meaningful.

Name Resolution performs the same task for network addresses.

---

# 2. Why Name Resolution Matters

Analyzing only IP addresses can become difficult.

Compare the following examples.

Without Name Resolution:

```text
192.168.1.25

142.250.190.78

8.8.8.8
```

With Name Resolution:

```text
Laptop

google.com

dns.google
```

The second view is significantly easier to understand.

Benefits include:

- Faster investigations
- Improved readability
- Easier troubleshooting
- Better documentation
- Simplified packet analysis

---

# 3. Types of Name Resolution

Wireshark supports several kinds of name resolution.

| Type | Example |
|------|----------|
| DNS Resolution | google.com |
| MAC Resolution | Intel, Cisco |
| Transport Resolution | HTTP, HTTPS |
| Network Resolution | Hostnames |
| VLAN Resolution | VLAN Names |

Each type improves packet readability.

---

# 4. DNS Name Resolution

DNS (Domain Name System) converts domain names into IP addresses.

Example:

```text
example.com

↓

93.184.216.34
```

When enabled, Wireshark attempts to resolve IP addresses into hostnames.

Example:

Without resolution:

```text
142.250.190.78
```

With resolution:

```text
google.com
```

---

# 5. MAC Address Resolution

Every network interface has a MAC address.

Example:

```text
00:1A:2B:3C:4D:5E
```

Wireshark can identify the manufacturer.

Example:

Without resolution:

```text
00:1A:2B:3C:4D:5E
```

With resolution:

```text
Intel_3C:4D:5E
```

This helps identify hardware vendors quickly.

---

# 6. Network Name Resolution in Wireshark

Wireshark supports several resolution options.

Typical categories include:

- Resolve MAC Addresses
- Resolve Network Addresses
- Resolve Transport Names
- Resolve VLAN Names

These options can be enabled or disabled independently.

Workflow:

```text
Captured Packet
        │
        ▼
Address Found
        │
        ▼
Lookup Database
        │
        ▼
Display Friendly Name
```

---

# 7. Configuring Name Resolution

Name Resolution settings can be found under:

```text
View

↓

Name Resolution
```

Common options include:

✓ Resolve Physical Addresses

✓ Resolve Network Addresses

✓ Resolve Transport Names

✓ Resolve VLAN Identifiers

Analysts can enable only the options needed for a particular investigation.

---

# 8. Advantages and Disadvantages

## Advantages

- Easier packet analysis
- Human-readable output
- Faster investigations
- Better reporting
- Improved protocol understanding

---

## Disadvantages

Sometimes Name Resolution may:

- Slow packet loading
- Require DNS queries
- Produce incorrect hostnames
- Depend on external resources
- Create inconsistent results between environments

For forensic investigations, many analysts disable automatic DNS lookups to preserve the original evidence.

---

# 9. Best Practices

When using Name Resolution:

- Enable MAC resolution during hardware identification.
- Enable DNS resolution for general troubleshooting.
- Disable external lookups during forensic investigations.
- Verify resolved names when accuracy is critical.
- Document whether Name Resolution was enabled during analysis.

---

# 10. Summary

After completing this course, you should understand:

- What Name Resolution is
- Why it improves packet analysis
- Different types of Name Resolution
- DNS resolution
- MAC address resolution
- Wireshark Name Resolution settings
- Advantages and disadvantages
- Best practices

Proper use of Name Resolution makes packet analysis faster and more intuitive while maintaining flexibility for advanced investigations.

---

# Key Takeaways

✓ Name Resolution converts addresses into meaningful names.

✓ DNS resolution replaces IP addresses with hostnames.

✓ MAC resolution identifies hardware manufacturers.

✓ Name Resolution improves readability but should be used carefully during forensic investigations.

✓ Analysts should understand when to enable or disable different resolution options.

---

# Next Course

## Course 11

**Coloring Rules**