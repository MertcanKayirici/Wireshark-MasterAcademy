# Lab 04 — HTTP Analysis

> Capture and analyze HTTP requests and responses to understand how web communication works before encryption.

---

# Overview

Hypertext Transfer Protocol (HTTP) is the foundation of communication on the World Wide Web.

Although most modern websites now use HTTPS, understanding plain HTTP is essential because it clearly reveals every part of the communication process.

In this lab, you will capture HTTP traffic, inspect requests and responses, analyze headers, methods, status codes, and understand how browsers communicate with web servers.

---

# Learning Objectives

After completing this lab, you will be able to:

- Capture HTTP traffic.
- Identify HTTP requests and responses.
- Analyze HTTP methods.
- Examine HTTP headers.
- Interpret HTTP status codes.
- Apply HTTP display filters.
- Follow an HTTP conversation.

---

# Difficulty

⭐☆☆☆☆ Beginner

---

# Estimated Time

20–30 Minutes

---

# Prerequisites

- Wireshark installed
- Completion of Labs 01–03
- Internet connection

---

# Lab Environment

| Component | Value |
|----------|-------|
| Operating System | Windows / Linux / macOS |
| Tool | Wireshark |
| Protocol | HTTP |
| Default Port | TCP 80 |

---

# Background

HTTP follows a simple request-response model.

```
Browser

↓

HTTP Request

↓

Web Server

↓

HTTP Response

↓

Browser
```

Unlike HTTPS, HTTP traffic is transmitted in plaintext.

---

# Step 1 — Start Wireshark

Launch Wireshark.

Select your active network interface.

Start packet capture.

---

# Step 2 — Generate HTTP Traffic

Visit one of the following websites:

- http://neverssl.com
- Any local HTTP server
- Your own HTTP lab environment

Allow the page to load completely.

---

# Step 3 — Stop Packet Capture

Stop packet capture.

---

# Step 4 — Filter HTTP Packets

Apply:

```text
http
```

Only HTTP packets should remain.

---

# Step 5 — Identify the HTTP Request

Locate the first HTTP request.

Example:

```http
GET /
HTTP/1.1
```

Observe:

- Request Method
- URI
- HTTP Version

---

# Step 6 — Inspect Request Headers

Expand:

```
Hypertext Transfer Protocol
```

Locate:

- Host
- User-Agent
- Accept
- Accept-Encoding
- Connection

Questions:

- Which browser generated the request?
- Which host was requested?

---

# Step 7 — Identify the Response

Locate the corresponding response.

Example:

```http
HTTP/1.1 200 OK
```

Observe:

- Status Code
- Status Message
- Content-Type
- Content-Length
- Server

---

# Step 8 — Analyze HTTP Methods

Try to identify the request method.

Common methods include:

- GET
- POST
- HEAD
- PUT
- DELETE
- OPTIONS

Most normal browsing traffic uses **GET**.

---

# Step 9 — Examine HTTP Status Codes

Examples:

| Status Code | Meaning |
|-------------|---------|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found |
| 404 | Not Found |
| 500 | Internal Server Error |

Which status code did your request receive?

---

# Step 10 — Follow the TCP Stream

Right-click an HTTP packet.

Select:

```
Follow

↓

TCP Stream
```

Observe the complete HTTP conversation.

Notice that all data is readable because HTTP is not encrypted.

---

# Step 11 — Apply Additional Filters

HTTP GET requests

```text
http.request.method == "GET"
```

HTTP Responses

```text
http.response
```

Status Code 200

```text
http.response.code == 200
```

Status Code 404

```text
http.response.code == 404
```

---

# Step 12 — Save the Capture

Save the capture as:

```text
lab04_http_analysis.pcapng
```

---

# Troubleshooting

## No HTTP Packets

Possible causes:

- Website automatically redirected to HTTPS.
- Browser cache.
- Incorrect display filter.

Use an HTTP-only website such as **http://neverssl.com**.

---

## No Response

Possible causes:

- Server unavailable.
- Internet connection interrupted.
- Firewall restrictions.

---

## HTTP Redirect

If you observe:

```
301

or

302
```

The server redirected your browser to another resource.

---

# Lab Checklist

Before continuing, ensure that:

- HTTP packets were captured.
- Requests were identified.
- Responses were identified.
- HTTP headers were inspected.
- Status codes were analyzed.
- TCP Stream was followed.
- Capture file was saved.

---

# Challenge

Visit three different HTTP pages.

Compare:

- User-Agent headers.
- Server headers.
- Status codes.
- Content-Length values.

Which response contained the largest amount of data?

---

# Bonus Challenge

Open the same HTTP page using two different browsers.

Examples:

- Firefox
- Chrome
- Edge

Compare their:

- User-Agent
- Accept headers
- Accept-Language
- Accept-Encoding

What differences do you observe?

---

# Key Takeaways

- HTTP is an unencrypted application-layer protocol.
- Every request generates a corresponding response.
- HTTP headers provide valuable information about both the client and server.
- Status codes indicate the outcome of a request.
- Wireshark can reconstruct complete HTTP conversations.

---

# Next Lab

➡ **Lab 05 — HTTPS & TLS Analysis**

In the next lab, you will analyze encrypted HTTPS traffic, inspect the TLS handshake, examine certificates, and understand how secure web communication is established.