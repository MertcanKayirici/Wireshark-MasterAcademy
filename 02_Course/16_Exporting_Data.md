# Wireshark Master Academy

# Course 16

# Exporting Data

---

## Course Information

**Course Number:** 16

**Difficulty:** Intermediate

**Estimated Reading Time:** 35–50 Minutes

**Prerequisites:** Course 15 – Expert Information

---

# Table of Contents

1. Why Export Data?
2. Exporting Capture Files
3. Exporting Specific Packets
4. Exporting Packet Dissections
5. Exporting Objects
6. Exporting Packet Bytes
7. Exporting as CSV, TXT, JSON
8. Exporting with TShark
9. Best Practices
10. Common Mistakes
11. Summary

---

# 1. Why Export Data?

Packet analysis often produces valuable information that needs to be shared, archived, or used by other tools.

Wireshark allows analysts to export captured traffic in multiple formats depending on the investigation.

Common reasons for exporting include:

- Incident reports
- Digital forensic evidence
- Malware analysis
- Network troubleshooting
- Team collaboration
- Long-term storage

Exporting data preserves investigation results for future reference.

---

## Simple Definition

Imagine taking notes while reading a large book.

Instead of carrying the entire book everywhere, you save only the pages you need.

Exporting in Wireshark works the same way.

```text
Captured Packets
        │
        ▼
 Select Data
        │
        ▼
Export
        │
        ▼
Saved File
```

---

# 2. Exporting Capture Files

The most common export method is saving the entire capture.

Navigate to:

```text
File

↓

Save As
```

Supported formats include:

- PCAPNG
- PCAP

Example:

```text
incident_capture.pcapng
```

Saving the original capture preserves all packet information.

---

# 3. Exporting Specific Packets

Sometimes only a portion of the capture is required.

Example workflow:

```text
Apply Display Filter

↓

Select Packets

↓

File

↓

Export Specified Packets
```

Options include:

- Displayed packets only
- Marked packets only
- Selected packets
- Packet range

This reduces file size and focuses on relevant traffic.

---

# 4. Exporting Packet Dissections

Packet dissections provide a human-readable interpretation of packet contents.

Navigate to:

```text
File

↓

Export Packet Dissections
```

Available formats include:

- Plain Text
- CSV
- JSON
- XML

These exports are commonly included in reports and documentation.

---

# 5. Exporting Objects

Wireshark can reconstruct transferred files from supported protocols.

Navigate to:

```text
File

↓

Export Objects
```

Supported protocols include:

- HTTP
- SMB
- DICOM
- TFTP

Example:

```text
HTTP

↓

image.jpg
```

This feature is frequently used during:

- Malware analysis
- Digital forensics
- Incident response

---

# 6. Exporting Packet Bytes

Raw packet data can also be exported.

Select a packet.

Then:

```text
Packet Bytes

↓

Save As
```

Exporting raw bytes is useful for:

- Reverse engineering
- Protocol development
- Binary analysis
- Custom scripting

---

# 7. Exporting as CSV, TXT, JSON

Wireshark supports several export formats.

| Format | Typical Use |
|----------|-------------|
| PCAPNG | Full capture |
| PCAP | Legacy capture |
| CSV | Spreadsheet analysis |
| TXT | Reports |
| JSON | Automation |
| XML | Structured data |

---

## CSV

Useful for:

- Excel
- Data analysis
- Statistics

---

## TXT

Useful for:

- Documentation
- Reports
- Manual review

---

## JSON

Useful for:

- APIs
- Python scripts
- Automation
- SIEM ingestion

---

# 8. Exporting with TShark

TShark is the command-line version of Wireshark.

Example:

```bash
tshark -r capture.pcapng
```

Export selected fields:

```bash
tshark -r capture.pcapng -T fields -e ip.src -e ip.dst
```

Export as JSON:

```bash
tshark -r capture.pcapng -T json
```

TShark is commonly used in:

- Automation
- SOC environments
- Log pipelines
- Large-scale packet processing

---

# 9. Best Practices

When exporting data:

- Keep the original capture unchanged.
- Export only relevant packets when sharing.
- Use meaningful filenames.
- Include timestamps where appropriate.
- Document applied Display Filters.
- Protect sensitive information before distribution.

Proper documentation improves reproducibility and collaboration.

---

# 10. Common Mistakes

## Sharing Entire Captures

Large captures may contain unrelated or sensitive information.

Export only the packets necessary for the investigation.

---

## Forgetting Applied Filters

Recipients may not understand why packets were selected.

Document any Display Filters used before exporting.

---

## Overwriting Original Files

Always preserve the original capture.

Create separate copies for analysis and reporting.

---

## Ignoring Sensitive Data

Packet captures may contain:

- Usernames
- Email addresses
- Cookies
- Session tokens
- Internal IP addresses

Review exported files before sharing.

---

# 11. Summary

After completing this course, you should understand:

- Why exporting data is important
- How to export capture files
- How to export selected packets
- Packet dissections
- Exporting transferred objects
- Exporting raw packet bytes
- Available export formats
- TShark export capabilities
- Best practices
- Common mistakes

Exporting data allows analysts to preserve, share, automate, and document packet analysis effectively.

---

# Key Takeaways

✓ Wireshark supports multiple export formats.

✓ PCAPNG preserves the complete capture.

✓ Display Filters help export only relevant packets.

✓ TShark enables automated exports.

✓ Always protect sensitive information before sharing exported data.

---

# Next Course

## Course 17

**TShark**