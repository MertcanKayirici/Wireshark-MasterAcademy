# HTTP (Hypertext Transfer Protocol)

OSI Layer 7 • Application Layer

---

# Overview

Hypertext Transfer Protocol (HTTP) is the foundation of communication on the World Wide Web.

Whenever you open a website, submit a form, download a file, or access a web API, HTTP is typically responsible for exchanging data between the client and the server.

HTTP is a **stateless**, **request-response** protocol that operates on top of TCP.

---

# Learning Objectives

After completing this chapter, you will be able to:

- Understand how HTTP works.
- Explain the Request-Response model.
- Identify HTTP methods.
- Interpret HTTP status codes.
- Understand HTTP headers.
- Analyze HTTP traffic using Wireshark.

---

# Why HTTP Matters

Every time you visit a website:

```
Browser

↓

HTTP Request

↓

Web Server

↓

HTTP Response

↓

Web Page
```

Without HTTP, web browsers would not know how to request or receive web content.

---

# HTTP Communication

HTTP follows a simple request-response model.

```
Client

↓

Request

↓

Server

↓

Response

↓

Client
```

Each request is independent from previous requests.

---

# Stateless Protocol

HTTP is **stateless**, meaning the server does not automatically remember previous requests.

Example:

```
Request 1

↓

Completed

↓

Request 2

↓

Treated as a New Request
```

State is typically maintained using cookies, sessions, or tokens.

---

# HTTP Request Structure

```
Request Line

↓

Headers

↓

Blank Line

↓

Message Body (Optional)
```

Example:

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Chrome
Accept: text/html
```

---

# HTTP Response Structure

```
Status Line

↓

Headers

↓

Blank Line

↓

Response Body
```

Example:

```http
HTTP/1.1 200 OK

Content-Type: text/html

<html>
...
</html>
```

---

# HTTP Methods

| Method | Purpose |
|---------|---------|
| GET | Retrieve data |
| POST | Send data |
| PUT | Replace existing resource |
| PATCH | Partially update resource |
| DELETE | Remove resource |
| HEAD | Retrieve headers only |
| OPTIONS | Supported methods |
| TRACE | Diagnostic requests |

---

# GET Request

Retrieves information from the server.

Example:

```http
GET /products HTTP/1.1
```

No request body is normally included.

---

# POST Request

Sends data to the server.

Example:

```http
POST /login HTTP/1.1
```

Often used for:

- Login forms
- Registration
- File uploads
- API requests

---

# PUT vs PATCH

PUT replaces an entire resource.

PATCH updates only selected fields.

Example:

```
PUT

↓

Replace Entire Object

PATCH

↓

Modify Specific Fields
```

---

# DELETE Request

Removes a resource.

```http
DELETE /users/15 HTTP/1.1
```

---

# Common HTTP Status Codes

## Success

| Code | Meaning |
|------|---------|
| 200 | OK |
| 201 | Created |
| 204 | No Content |

---

## Redirection

| Code | Meaning |
|------|---------|
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |

---

## Client Errors

| Code | Meaning |
|------|---------|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 429 | Too Many Requests |

---

## Server Errors

| Code | Meaning |
|------|---------|
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

---

# Common HTTP Headers

| Header | Purpose |
|----------|---------|
| Host | Target domain |
| User-Agent | Client information |
| Accept | Accepted content types |
| Content-Type | Body format |
| Content-Length | Body size |
| Authorization | Authentication |
| Cookie | Session information |
| Set-Cookie | Creates cookies |
| Referer | Previous page |
| Cache-Control | Caching policy |

---

# Cookies

Cookies allow servers to recognize returning users.

Example:

```
Server

↓

Set-Cookie

↓

Browser

↓

Cookie Stored

↓

Future Requests

↓

Cookie Sent
```

Cookies are commonly used for:

- Authentication
- Session management
- User preferences
- Shopping carts

---

# HTTP Ports

| Port | Protocol |
|------|----------|
| TCP 80 | HTTP |
| TCP 443 | HTTPS (Encrypted) |

---

# HTTP in Wireshark

Typical packet structure:

```
Ethernet II

↓

IPv4

↓

TCP

↓

HTTP
```

Common fields include:

- Request Method
- URI
- Response Code
- Host
- User-Agent
- Content-Type
- Cookies

---

# Common Wireshark Display Filters

Show all HTTP traffic:

```text
http
```

GET requests:

```text
http.request.method == "GET"
```

POST requests:

```text
http.request.method == "POST"
```

Responses:

```text
http.response
```

404 responses:

```text
http.response.code == 404
```

200 responses:

```text
http.response.code == 200
```

---

# Practical Exercise

1. Open Wireshark.
2. Start capturing packets.
3. Visit an HTTP website (or use a local HTTP server).
4. Stop the capture.
5. Filter using:

```text
http
```

6. Examine:

- Request Method
- URI
- Status Code
- Host Header
- User-Agent
- Cookies
- Content-Type

---

# Security Considerations

HTTP traffic is transmitted in **plain text**.

This means attackers may observe:

- Usernames
- Passwords
- Cookies
- API Requests
- Personal Information

For this reason, modern websites use **HTTPS**, which encrypts HTTP communication using TLS.

---

# Common Troubleshooting Scenarios

| Problem | Possible Cause |
|----------|----------------|
| 404 Not Found | Resource missing |
| 403 Forbidden | Access denied |
| 500 Internal Server Error | Server-side application error |
| Slow Page Load | Network latency or server delay |
| Redirect Loop | Incorrect redirect configuration |
| Missing Cookies | Authentication problems |

---

# Summary

In this chapter, you learned:

- What HTTP is
- Request-Response communication
- Stateless architecture
- HTTP methods
- Status codes
- HTTP headers
- Cookies
- HTTP packet analysis
- Common Wireshark display filters
- Basic HTTP security considerations

HTTP is the foundation of web communication. Understanding how HTTP requests and responses work is essential for web development, API analysis, penetration testing, digital forensics, and network troubleshooting.

---

# Next Chapter

Continue with **16_HTTPS_TLS.md** to learn how TLS encrypts HTTP traffic, protects sensitive information, and secures modern web communications.