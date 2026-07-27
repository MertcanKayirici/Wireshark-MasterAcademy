# Lab 06 — File Download Analysis

> Capture and analyze file downloads over HTTP and HTTPS using Wireshark.

---

# Overview

Downloading files is one of the most common network activities. Every software update, document, image, or executable travels across the network using application-layer protocols such as HTTP or HTTPS.

In this lab, you will capture a file download, inspect the request and response, analyze HTTP headers, measure transferred data, and observe how Wireshark represents downloaded content.

Understanding file transfers is essential for incident response, malware analysis, digital forensics, and network troubleshooting.

---

# Learning Objectives

After completing this lab, you will be able to:

- Capture file download traffic.
- Identify HTTP or HTTPS download requests.
- Analyze response headers.
- Measure download size.
- Follow TCP streams.
- Export transferred objects (HTTP).
- Compare HTTP and HTTPS downloads.

---

# Difficulty

⭐⭐☆☆☆ Intermediate

---

# Estimated Time

20–30 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Labs 01–05
- Internet connection

---

# Lab Environment

| Component | Value |
|----------|-------|
| Operating System | Windows / Linux / macOS |
| Tool | Wireshark |
| Protocol | HTTP / HTTPS |
| Browser | Any Modern Browser |

---

# Background

When downloading a file, the browser first sends an HTTP request.

The server responds with metadata describing the file before transferring its contents.

Typical workflow:

```text
Browser

↓

HTTP GET

↓

Server

↓

HTTP Response

↓

File Transfer

↓

Download Complete
```

For HTTPS, the same process occurs after the TLS handshake.

---

# Step 1 — Start Wireshark

Launch Wireshark.

Select your active network interface.

Start packet capture.

---

# Step 2 — Download a File

Download a small file.

Examples:

- PDF
- ZIP
- TXT
- PNG
- JPEG

Prefer a file smaller than **10 MB**.

---

# Step 3 — Stop Packet Capture

Once the download completes, stop the packet capture.

---

# Step 4 — Locate the Download

Apply one of the following filters.

HTTP

```text
http
```

HTTPS

```text
tls
```

Identify the request that initiated the download.

---

# Step 5 — Inspect the Request

Locate the HTTP request.

Observe:

- Request Method
- URI
- Host
- User-Agent

Typical request:

```http
GET /files/report.pdf HTTP/1.1
```

---

# Step 6 — Inspect the Response

Locate the corresponding response.

Observe:

- Status Code
- Content-Type
- Content-Length
- Server

Example:

```http
HTTP/1.1 200 OK
```

Questions:

- What file type was downloaded?
- What is the reported file size?

---

# Step 7 — Examine HTTP Headers

Inspect the following headers if available:

- Content-Type
- Content-Length
- Last-Modified
- ETag
- Cache-Control
- Content-Disposition

Example:

```http
Content-Type: application/pdf
```

---

# Step 8 — Follow the TCP Stream

Right-click the download request.

Select:

```text
Follow

↓

TCP Stream
```

If HTTP is used, the transferred data should be visible.

If HTTPS is used, only encrypted data will appear.

---

# Step 9 — Export HTTP Objects (HTTP Only)

If the download used HTTP:

Navigate to:

```text
File

↓

Export Objects

↓

HTTP
```

Wireshark will display recoverable HTTP objects.

Export the downloaded file.

> **Note:** This feature is generally unavailable for encrypted HTTPS traffic unless the session is decrypted.

---

# Step 10 — Measure the Transfer

Observe:

- Total packets
- Total bytes
- Transfer duration

Navigate to:

```text
Statistics

↓

Conversations
```

or

```text
Statistics

↓

Endpoints
```

Review the amount of data exchanged during the download.

---

# Step 11 — Compare HTTP and HTTPS

Compare the following characteristics:

| Feature | HTTP | HTTPS |
|----------|------|--------|
| Encryption | No | Yes |
| Readable Payload | Yes | No |
| Export Objects | Supported | Not normally available |
| TLS Handshake | No | Yes |

---

# Step 12 — Save the Capture

Save the capture as:

```text
lab06_file_download_analysis.pcapng
```

---

# Troubleshooting

## No HTTP Traffic

Possible causes:

- The website automatically redirected to HTTPS.
- Browser cache prevented a new download.

Try downloading a different file.

---

## Cannot Export Objects

Possible causes:

- HTTPS encryption.
- Unsupported protocol.
- Incomplete capture.

---

## Missing Download Request

Possible causes:

- Capture started too late.
- Browser cache reused a previously downloaded file.

Clear the browser cache or download a new file.

---

# Lab Checklist

Before continuing, ensure that:

- A file was downloaded.
- The request was identified.
- The response was identified.
- HTTP headers were inspected.
- Content-Length was examined.
- TCP Stream was followed.
- Transfer statistics were reviewed.
- Capture file was saved.

---

# Challenge

Download three different file types.

Examples:

- PDF
- PNG
- ZIP

Compare:

- Content-Type
- File size
- Number of packets
- Transfer duration

Which file required the most packets?

---

# Bonus Challenge

Download the same file twice.

Observe:

- Does the browser retrieve the file again?
- Is a **304 Not Modified** response returned?
- Are caching headers present?

Explain how browser caching affects network traffic.

---

# Key Takeaways

- File downloads use the standard HTTP request-response model.
- HTTP exposes the transferred content, while HTTPS encrypts it.
- Response headers provide valuable metadata about downloaded files.
- Wireshark can reconstruct HTTP objects from unencrypted traffic.
- Transfer statistics help measure bandwidth usage and download performance.

---

# Next Lab

➡ **Part 03 — Network Protocols**

Continue with **Lab 07 — ARP Analysis**, where you will analyze Address Resolution Protocol (ARP) traffic, understand MAC address resolution, and inspect ARP requests and replies in Wireshark.