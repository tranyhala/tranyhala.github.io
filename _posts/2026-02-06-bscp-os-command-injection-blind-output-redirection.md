---
title: "Blind OS Command Injection: Exfiltrate Output via File Redirection"
date: 2026-02-06 09:20:00 +0700
categories: [BSCP, OS Command Injection]
tags: [portswigger, web-security-academy, lab, os-command-injection, blind]
toc: true
---

**Source:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/os-command-injection)  
**Level:** Practitioner  
**Status:** Not solved

---

## Summary

| Field | Value |
|-------|-------|
| **Vulnerability** | Blind OS command injection in the feedback function |
| **Attack surface** | User-supplied feedback details (e.g. email) |
| **Objective** | Execute `whoami` and retrieve the output |
| **Methodology** | Burp Active Scan → manual exploitation with output redirection |

The application passes user input into a shell command but does **not** return the command output in the response (blind). Output redirection is used to write the result to a file in a writable, web-accessible directory, then read that file via the image loading URL.

---

## Solution Walkthrough

### Phase 1: Discovery (Burp Active Scan)

**Objective:** Detect OS command injection in the feedback function.

1. Open Burp Suite and configure the browser to use it as a proxy.
2. Navigate to the lab and submit **feedback** (fill in email, subject, message).
3. In **Proxy > HTTP history**, identify the request that submits feedback.
4. Right-click the request → **Scan** (or send to **Scanner**).
5. Launch an **Active scan** and wait for completion.
6. Review findings under **Dashboard > Issue activity**—note OS command injection in the feedback parameters.

### Phase 2: Exploitation (output redirection)

**Objective:** Execute `whoami` and retrieve its output despite the blind scenario.

The lab provides:

- **Writable folder:** `/var/www/images/`
- **Web-accessible:** The app serves product catalog images from this path.

**Step 1: Inject command and redirect output to a file**

1. Intercept the **feedback submission** request in Burp Proxy (or Repeater).
2. Modify the `email` parameter to inject `whoami` and redirect output to a file in the writable folder:

   ```
   ||whoami>/var/www/images/output.txt||
   ```

   Full parameter example:

   ```
   email=||whoami>/var/www/images/output.txt||
   ```

3. Send the request. The command runs; its output is written to `/var/www/images/output.txt`.

**Step 2: Retrieve the output via image loading**

1. Identify how the app loads images—typically a request with a `filename` parameter (e.g. `GET /image?filename=123.jpg`).
2. Intercept a request that loads a product image.
3. Change the `filename` parameter to the output file:

   ```
   filename=output.txt
   ```

4. Send the modified request. The response body contains the content of `output.txt`—the output of `whoami` (the current username).
5. Lab solved when the username is visible in the response.

---

## Key Concepts

### Blind command injection

When the application executes injected commands but does **not** return their output in the HTTP response. You must find another way to exfiltrate results.

### Output redirection

| Operator | Meaning | Example |
|----------|---------|---------|
| `>` | Overwrite file with stdout | `whoami > /var/www/images/out.txt` |
| `>>` | Append stdout to file | `whoami >> /var/www/images/out.txt` |
| `2>` | Redirect stderr | `whoami 2> /var/www/images/err.txt` |

### Why `||...||`?

- `||` = logical OR—runs the right side if the left side fails.
- An empty or failing value before `||` causes the injected command to run.
- The trailing `||` can help avoid syntax errors if the app concatenates additional content after the parameter.

---

## Payload reference

| Purpose | Payload |
|---------|---------|
| Redirect whoami to file | `||whoami>/var/www/images/output.txt||` (email param) |
| Retrieve output | `filename=output.txt` (in image request) |

---

## References

- [OS command injection](https://portswigger.net/web-security/os-command-injection)
- [Blind OS command injection](https://portswigger.net/web-security/os-command-injection/blind)
