# HTTP Status Codes

Reference Guide

---

# Overview

Whenever a client sends an HTTP request, the server responds with a **status code** indicating the result of that request.

HTTP status codes are grouped into five categories based on their first digit.

Understanding these codes is essential for:

- Web Application Analysis
- API Debugging
- Network Troubleshooting
- Penetration Testing
- Digital Forensics
- Wireshark Analysis

---

# Learning Objectives

After reading this reference, you will be able to:

- Understand HTTP status code categories
- Identify successful and failed requests
- Analyze HTTP responses in Wireshark
- Troubleshoot web applications
- Recognize common server-side issues

---

# Status Code Categories

| Range | Meaning |
|--------|----------|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client Error |
| 5xx | Server Error |

---

# HTTP Response Example

```
Client

↓

GET /index.html

↓

Server

↓

HTTP/1.1 200 OK
```

---

# 1xx — Informational

The request has been received and processing continues.

| Code | Meaning |
|------|----------|
| 100 | Continue |
| 101 | Switching Protocols |
| 102 | Processing |
| 103 | Early Hints |

These responses are temporary and usually invisible to users.

---

# 2xx — Success

The request completed successfully.

| Code | Meaning |
|------|----------|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 206 | Partial Content |

---

## 200 OK

The request succeeded.

Typical examples:

- Loading a webpage
- Successful API request
- Successful file download

---

## 201 Created

A new resource has been created.

Common in:

- REST APIs
- User registration
- File uploads

---

## 202 Accepted

The request has been accepted but is still being processed.

Often used by:

- Background jobs
- Queue systems
- Asynchronous APIs

---

## 204 No Content

The request succeeded.

No response body is returned.

Commonly used for:

- DELETE requests
- Update operations

---

# 3xx — Redirection

The client must perform another action.

| Code | Meaning |
|------|----------|
| 301 | Moved Permanently |
| 302 | Found |
| 303 | See Other |
| 304 | Not Modified |
| 307 | Temporary Redirect |
| 308 | Permanent Redirect |

---

## 301 Moved Permanently

The resource has permanently changed location.

Search engines update their indexes accordingly.

---

## 302 Found

Temporary redirect.

Often used during:

- Login workflows
- Authentication
- Temporary maintenance

---

## 304 Not Modified

The browser should use its cached version.

Benefits:

- Faster loading
- Reduced bandwidth
- Improved performance

---

# 4xx — Client Errors

The request contains an error.

| Code | Meaning |
|------|----------|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 408 | Request Timeout |
| 409 | Conflict |
| 429 | Too Many Requests |

---

## 400 Bad Request

The request is malformed.

Possible causes:

- Invalid syntax
- Missing parameters
- Incorrect request format

---

## 401 Unauthorized

Authentication is required.

Common examples:

- Missing token
- Invalid credentials
- Expired session

---

## 403 Forbidden

The server understands the request but refuses access.

Possible reasons:

- Missing permissions
- IP restrictions
- Access policies

---

## 404 Not Found

The requested resource does not exist.

Common causes:

- Invalid URL
- Deleted resource
- Typographical error

---

## 405 Method Not Allowed

The requested HTTP method is not supported.

Example:

```
POST

↓

Endpoint only supports

↓

GET
```

---

## 429 Too Many Requests

The client exceeded the allowed request rate.

Usually caused by:

- API rate limiting
- Brute-force protection
- DDoS mitigation

---

# 5xx — Server Errors

The request was valid, but the server failed to process it.

| Code | Meaning |
|------|----------|
| 500 | Internal Server Error |
| 501 | Not Implemented |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

---

## 500 Internal Server Error

Unexpected server failure.

Possible causes:

- Application crash
- Unhandled exception
- Database failure

---

## 502 Bad Gateway

A gateway or proxy received an invalid response from an upstream server.

Often seen with:

- Reverse proxies
- Load balancers
- API gateways

---

## 503 Service Unavailable

The server is temporarily unavailable.

Common causes:

- Maintenance
- Overload
- Resource exhaustion

---

## 504 Gateway Timeout

An upstream server failed to respond in time.

Common in distributed systems and microservices.

---

# HTTP Status Codes in Wireshark

Typical packet:

```
Frame

↓

Ethernet II

↓

IPv4

↓

TCP

↓

HTTP

↓

HTTP/1.1 404 Not Found
```

---

# Common Wireshark Fields

| Field | Description |
|--------|-------------|
| http.response.code | Status Code |
| http.response.phrase | Status Message |
| http.response | HTTP Response |
| http.request | HTTP Request |

---

# Useful Display Filters

All HTTP responses

```text
http.response
```

200 OK

```text
http.response.code == 200
```

301 Redirect

```text
http.response.code == 301
```

404 Not Found

```text
http.response.code == 404
```

500 Internal Server Error

```text
http.response.code == 500
```

All client errors

```text
http.response.code >= 400
```

All server errors

```text
http.response.code >= 500
```

---

# Common Troubleshooting Scenarios

| Status Code | Typical Cause |
|-------------|---------------|
| 200 | Request successful |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 401 | Authentication required |
| 403 | Permission denied |
| 404 | Resource not found |
| 429 | Rate limiting |
| 500 | Application error |
| 502 | Reverse proxy issue |
| 503 | Server unavailable |
| 504 | Upstream timeout |

---

# Security Considerations

HTTP status codes may reveal useful information during security assessments.

Examples:

- **401** may indicate authentication endpoints.
- **403** confirms a resource exists but access is restricted.
- **404** may help identify missing or hidden resources.
- **500** may expose application errors or misconfigurations.
- **429** may indicate rate-limiting or brute-force protection.

Security professionals should interpret status codes together with headers, response bodies, and server behavior.

---

# Tips

✔ A **200** response does not always mean the application behaved correctly.

✔ Repeated **500** errors may indicate server-side problems.

✔ **429** responses often appear during automated testing or scanning.

✔ Combine HTTP status codes with request methods and response times for deeper analysis.

---

# Summary

HTTP status codes provide immediate insight into how a web server handled a request. Understanding their meaning enables faster troubleshooting, efficient web application analysis, and more effective investigation of HTTP traffic in Wireshark.

---

# Next Reference

Continue with **15_Useful_Display_Filters.md** for a practical collection of frequently used Wireshark display filters organized by protocol, troubleshooting scenario, and cybersecurity use case.