# Wireshark Master Academy

# Course 17

# TShark

---

## Course Information

**Course Number:** 17

**Difficulty:** Intermediate

**Estimated Reading Time:** 60–75 Minutes

**Prerequisites:** Course 16 – Exporting Data

---

# Table of Contents

1. What is TShark?
2. Why Use TShark?
3. Installing TShark
4. Basic Commands
5. Reading Capture Files
6. Live Packet Capture
7. Display Filters
8. Capture Filters
9. Exporting Data
10. Extracting Specific Fields
11. Statistics
12. Automation with Scripts
13. Real-World Examples
14. Best Practices
15. Common Mistakes
16. Summary

---

# 1. What is TShark?

TShark is the command-line version of Wireshark.

While Wireshark provides a graphical interface (GUI), TShark performs packet capture and analysis entirely from the terminal.

Internally, both applications use the same packet dissection engine.

This means:

- Same protocol support
- Same display filters
- Same decoding engine
- Same analysis capabilities

The only major difference is the interface.

```text
             Wireshark Engine
                    │
     ┌──────────────┴──────────────┐
     │                             │
Graphical Interface          Command Line
   Wireshark                   TShark
```

---

# 2. Why Use TShark?

Although Wireshark is easier for beginners, TShark becomes essential in professional environments.

It is widely used in:

- SOCs (Security Operations Centers)
- Servers without GUI
- Linux environments
- Docker containers
- Cloud infrastructure
- Automation pipelines
- Bash scripts
- Incident response

Advantages include:

- Low resource usage
- Fast execution
- Easy automation
- Script integration
- Remote server compatibility

---

# 3. Installing TShark

### Linux

Debian / Ubuntu

```bash
sudo apt update
sudo apt install tshark
```

---

Fedora

```bash
sudo dnf install wireshark-cli
```

---

Arch Linux

```bash
sudo pacman -S wireshark-cli
```

---

### Windows

Installing Wireshark also installs TShark.

Typical location:

```text
C:\Program Files\Wireshark\tshark.exe
```

---

### Verify Installation

```bash
tshark --version
```

Example output:

```text
TShark (Wireshark) 4.x.x
```

---

# 4. Basic Commands

Display help

```bash
tshark --help
```

Display version

```bash
tshark --version
```

List interfaces

```bash
tshark -D
```

Example output

```text
1. Ethernet
2. Wi-Fi
3. Loopback
```

---

# 5. Reading Capture Files

Open a capture file

```bash
tshark -r capture.pcapng
```

Output

```text
Packet 1
Packet 2
Packet 3
...
```

Unlike Wireshark, the output appears directly in the terminal.

---

Read only the first packets

```bash
tshark -r capture.pcapng -c 20
```

The `-c` option limits the number of displayed packets.

---

# 6. Live Packet Capture

Capture from interface 1

```bash
tshark -i 1
```

Capture 100 packets

```bash
tshark -i 1 -c 100
```

Save capture

```bash
tshark -i 1 -w capture.pcapng
```

Capture and stop after 500 packets

```bash
tshark -i 1 -c 500 -w office_network.pcapng
```

---

# 7. Display Filters

TShark supports exactly the same Display Filters as Wireshark.

HTTP traffic

```bash
tshark -r capture.pcapng -Y http
```

DNS traffic

```bash
tshark -r capture.pcapng -Y dns
```

TCP traffic

```bash
tshark -r capture.pcapng -Y tcp
```

Traffic from one IP

```bash
tshark -r capture.pcapng -Y "ip.addr==192.168.1.15"
```

HTTP POST requests

```bash
tshark -r capture.pcapng -Y "http.request.method == POST"
```

---

# 8. Capture Filters

Capture Filters are applied while packets are being captured.

Capture only HTTP

```bash
tshark -i 1 -f "tcp port 80"
```

Capture only HTTPS

```bash
tshark -i 1 -f "tcp port 443"
```

Capture only DNS

```bash
tshark -i 1 -f "port 53"
```

Capture traffic from one host

```bash
tshark -i 1 -f "host 192.168.1.20"
```

---

# 9. Exporting Data

Save capture

```bash
tshark -i 1 -w network_capture.pcapng
```

Convert capture to JSON

```bash
tshark -r capture.pcapng -T json
```

Convert capture to XML

```bash
tshark -r capture.pcapng -T pdml
```

Convert capture to plain text

```bash
tshark -r capture.pcapng > packets.txt
```

---

# 10. Extracting Specific Fields

This is one of TShark's most powerful capabilities.

Extract source IP

```bash
tshark -r capture.pcapng -T fields -e ip.src
```

Extract destination IP

```bash
tshark -r capture.pcapng -T fields -e ip.dst
```

Extract protocol

```bash
tshark -r capture.pcapng -T fields -e _ws.col.Protocol
```

Extract HTTP Host

```bash
tshark -r capture.pcapng -T fields -e http.host
```

Multiple fields

```bash
tshark -r capture.pcapng \
-T fields \
-e frame.number \
-e ip.src \
-e ip.dst \
-e tcp.port
```

Example output

```text
1 192.168.1.15 8.8.8.8 443
2 192.168.1.15 1.1.1.1 53
```

---

# 11. Statistics

Protocol hierarchy

```bash
tshark -r capture.pcapng -z io,phs
```

Endpoints

```bash
tshark -r capture.pcapng -z endpoints,ip
```

Conversations

```bash
tshark -r capture.pcapng -z conv,tcp
```

HTTP statistics

```bash
tshark -r capture.pcapng -z http,stat
```

These commands allow statistical analysis without opening the graphical interface.

---

# 12. Automation with Scripts

Example Bash script

```bash
#!/bin/bash

tshark -r capture.pcapng \
-Y dns \
-T fields \
-e dns.qry.name \
> dns_requests.txt
```

Example PowerShell

```powershell
tshark -r capture.pcapng `
-Y http `
-T fields `
-e http.host
```

Automation is extremely useful for:

- Daily reports
- Threat hunting
- SOC workflows
- Scheduled monitoring
- Batch analysis

---

# 13. Real-World Examples

## Find DNS Queries

```bash
tshark -r capture.pcapng -Y dns
```

---

## Detect Retransmissions

```bash
tshark -r capture.pcapng \
-Y tcp.analysis.retransmission
```

---

## Count HTTP Requests

```bash
tshark -r capture.pcapng \
-Y http.request
```

---

## Export All Source IP Addresses

```bash
tshark -r capture.pcapng \
-T fields \
-e ip.src
```

---

## Analyze TLS Traffic

```bash
tshark -r capture.pcapng \
-Y tls
```

---

# 14. Best Practices

- Keep TShark updated.
- Learn Display Filters thoroughly.
- Prefer scripts for repetitive tasks.
- Save original capture files.
- Export only necessary information.
- Use automation whenever possible.
- Verify outputs before reporting.
- Combine TShark with Bash or PowerShell.

---

# 15. Common Mistakes

## Confusing Display and Capture Filters

Remember:

```text
Capture Filter

↓

Before Capture
```

```text
Display Filter

↓

After Capture
```

---

## Forgetting Quotation Marks

Incorrect

```bash
-Y ip.addr==192.168.1.5
```

Preferred

```bash
-Y "ip.addr==192.168.1.5"
```

---

## Exporting Too Much Data

Very large captures can produce enormous output files.

Always filter before exporting when possible.

---

## Ignoring Exit Codes

When automating with scripts, always check whether TShark completed successfully.

---

# 16. Summary

After completing this course, you should understand:

- What TShark is
- Differences between Wireshark and TShark
- Installation
- Basic commands
- Reading captures
- Live packet capture
- Display Filters
- Capture Filters
- Exporting data
- Extracting fields
- Statistics
- Automation
- Real-world usage
- Best practices
- Common mistakes

TShark combines the analytical power of Wireshark with the flexibility of the command line, making it an essential tool for cybersecurity professionals, system administrators, network engineers, and automation workflows.

---

# Key Takeaways

✓ TShark is Wireshark's command-line interface.

✓ It uses the same protocol analysis engine as Wireshark.

✓ Display Filters and Capture Filters work exactly as in Wireshark.

✓ TShark excels at automation and large-scale analysis.

✓ Learning TShark is an important step toward professional packet analysis.

---

# Next Course

## Course 18

**Performance Tips**