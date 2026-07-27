# Wireshark Master Academy

# Course 12

# Profiles

---

## Course Information

**Course Number:** 12

**Difficulty:** Intermediate

**Estimated Reading Time:** 30–45 Minutes

**Prerequisites:** Course 11 – Coloring Rules

---

# Table of Contents

1. What are Profiles?
2. Why Use Profiles?
3. Profile Components
4. Creating a Profile
5. Switching Between Profiles
6. Managing Profiles
7. Example Profiles
8. Best Practices
9. Common Mistakes
10. Summary

---

# 1. What are Profiles?

Profiles allow users to save different Wireshark configurations for different analysis scenarios.

Instead of changing settings every time, you can switch between preconfigured environments with a single click.

Each profile stores its own preferences, making investigations more organized and efficient.

A profile may include:

- Display Filters
- Coloring Rules
- Window Layout
- Visible Columns
- Font Settings
- Name Resolution Settings
- Protocol Preferences

---

## Simple Definition

Imagine having different desks prepared for different tasks.

One desk is arranged for studying.

Another is organized for drawing.

A third is prepared for programming.

Instead of reorganizing the same desk every day, you simply move to the desk already prepared.

Profiles work in exactly the same way.

```text
Wireshark

│

├── Profile 1 → Network Troubleshooting

├── Profile 2 → Malware Analysis

├── Profile 3 → Incident Response

└── Profile 4 → Protocol Learning
```

Each profile contains its own customized workspace.

---

# 2. Why Use Profiles?

Different investigations require different settings.

For example:

Network troubleshooting focuses on:

- TCP
- ICMP
- DNS

Malware analysis may require:

- HTTP
- HTTPS
- DNS
- Suspicious IP addresses

Instead of manually changing filters, colors, and layouts each time, profiles allow instant switching.

Benefits include:

- Faster investigations
- Consistent analysis
- Reduced setup time
- Better organization
- Improved productivity

---

# 3. Profile Components

Each profile can store many configuration options.

Common profile components include:

| Component | Description |
|-----------|-------------|
| Display Filters | Saved filter expressions |
| Coloring Rules | Packet highlighting |
| Columns | Visible packet columns |
| Fonts | Interface font settings |
| Layout | Window arrangement |
| Name Resolution | Resolution preferences |
| Protocol Preferences | Protocol-specific settings |

Profiles keep these settings independent from one another.

---

# 4. Creating a Profile

Creating a profile is straightforward.

Typical workflow:

```text
Edit

↓

Configuration Profiles

↓

New

↓

Enter Profile Name

↓

Save
```

Example profile names:

- Blue Team
- Red Team
- DNS Analysis
- Malware Investigation
- HTTP Analysis

After creating the profile, customize the interface as needed.

---

# 5. Switching Between Profiles

Profiles can be changed at any time.

Workflow:

```text
Current Profile

↓

Select Another Profile

↓

Apply Configuration

↓

Continue Analysis
```

Wireshark immediately updates:

- Colors
- Filters
- Columns
- Layout
- Preferences

No restart is required.

---

# 6. Managing Profiles

Profiles can be:

- Created
- Renamed
- Duplicated
- Deleted
- Imported
- Exported

Duplicating an existing profile is often faster than creating one from scratch.

Exporting profiles also allows teams to share standardized analysis environments.

---

# 7. Example Profiles

## Network Troubleshooting

Focus:

- TCP
- ICMP
- DNS
- Retransmissions

---

## Malware Analysis

Focus:

- HTTP
- HTTPS
- DNS
- Suspicious domains
- Command-and-Control traffic

---

## Incident Response

Focus:

- Authentication
- Lateral movement
- SMB
- Kerberos
- LDAP

---

## VoIP Analysis

Focus:

- SIP
- RTP
- RTCP

---

## Wireless Analysis

Focus:

- 802.11
- WPA
- Beacon Frames
- Probe Requests

---

# 8. Best Practices

When using Profiles:

- Create a separate profile for each investigation type.
- Use descriptive profile names.
- Backup important profiles.
- Share standardized profiles with your team.
- Remove outdated profiles periodically.
- Keep each profile focused on a specific workflow.

Well-designed profiles improve both speed and consistency.

---

# 9. Common Mistakes

## Using One Profile for Everything

A single profile quickly becomes cluttered.

Separate workflows into different profiles.

---

## Forgetting to Save Changes

Configuration changes may be lost if not saved.

Always verify that your profile has been updated.

---

## Too Many Profiles

Creating dozens of nearly identical profiles makes navigation difficult.

Keep profiles organized and purposeful.

---

## Inconsistent Naming

Avoid generic names like:

```text
New Profile

Test

Profile1
```

Prefer descriptive names such as:

```text
SOC Investigation

DNS Analysis

Threat Hunting
```

---

# 10. Summary

After completing this course, you should understand:

- What Profiles are
- Why Profiles improve workflow
- What settings Profiles can store
- How to create a Profile
- How to switch between Profiles
- How to manage Profiles
- Practical Profile examples
- Best practices
- Common mistakes

Profiles help analysts work more efficiently by providing customized environments tailored to different investigation scenarios.

---

# Key Takeaways

✓ Profiles store independent Wireshark configurations.

✓ They improve efficiency and consistency.

✓ Different investigations benefit from different Profiles.

✓ Profiles can be imported, exported, and shared.

✓ A well-organized Profile system saves time during packet analysis.

---

# Next Course

## Course 13

**Statistics**