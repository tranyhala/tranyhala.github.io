---
title: "OS Command Injection: Simple Case (Execute whoami)"
date: 2026-02-06 09:18:00 +0700
categories: [BSCP, OS Command Injection]
tags: [portswigger, web-security-academy, lab, os-command-injection]
toc: true
---

**Source:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/os-command-injection)  
**Level:** Apprentice  
**Status:** Not solved

---

## Summary

| Field | Value |
|-------|-------|
| **Vulnerability** | OS command injection in the product stock checker |
| **Attack surface** | User-supplied product ID and store ID |
| **Objective** | Execute the `whoami` command to determine the current user |
| **Methodology** | Blind discovery: Burp Active Scan → manual exploitation |

The application passes product and store IDs into a shell command and returns the raw output. An attacker can break out of the intended command and execute arbitrary OS commands by injecting shell metacharacters.

---

## Solution Walkthrough

### Phase 1: Discovery (Burp Active Scan)

**Objective:** Detect OS command injection without prior knowledge.

1. Open Burp Suite and configure the browser to use it as a proxy.
2. Navigate to the lab and use the **product stock checker** (submit product ID and store ID).
3. In **Proxy > HTTP history**, identify the request that sends product/store parameters (e.g. POST or GET with `productId`, `storeId`, or similar).
4. Right-click the request → **Scan** (or send to **Scanner**).
5. In **Dashboard** or **Target > Site map**, launch an **Active scan** for the URL/parameters.
6. Wait for the scan to complete. Burp Scanner reports findings under **Dashboard > Issue activity**.
7. Review the OS command injection finding(s)—note the vulnerable parameter(s) and proceed to manual exploitation.

### Phase 2: Manual exploitation

**Objective:** Execute `whoami` to reveal the current user and complete the lab.

1. Intercept the stock checker request in Burp Proxy (or use Repeater).
2. Identify which parameter(s) are passed to the shell command—commonly `productId`, `storeId`, or similar.
3. Inject a command separator followed by `whoami`. Try these payloads in either parameter:

   **Semicolon (Linux/Unix):**

   ```
   1; whoami
   ```

   **Pipe:**

   ```
   1 | whoami
   ```

   **Ampersand (background in Linux):**

   ```
   1 & whoami
   ```

   **Newline:**

   ```
   1
   whoami
   ```

   **Command substitution:**

   ```
   $(whoami)
   ```

   or

   ```
   `whoami`
   ```

4. Send the modified request. The output of `whoami` should appear in the response.
5. Lab solved when the current username is displayed.

---

## Key Concepts

### Shell metacharacters

| Character | Purpose |
|-----------|---------|
| `;` | Command separator—runs next command after the first |
| `|` | Pipe—passes output of first command to second |
| `&` | Background (Linux)—runs second command in background |
| `||` | OR—runs second command only if first fails |
| `&&` | AND—runs second command only if first succeeds |
| `$()` | Command substitution (bash) |
| `` ` `` | Command substitution (backticks) |
| `\n` | Newline—starts new command |

### Why it works

The application likely constructs a command such as:

```bash
stockreport.pl 1 2
```

With injection `1; whoami`:

```bash
stockreport.pl 1; whoami 2
```

The shell interprets `;` as a separator and executes both commands.

---

## Payload reference

| Purpose | Payload |
|---------|---------|
| Execute whoami | `1; whoami` |
| Execute whoami (pipe) | `1 | whoami` |
| Execute whoami (newline) | `1%0awhoami` |
| Command substitution | `$(whoami)` or `` `whoami` `` |

---

## References

- [OS command injection](https://portswigger.net/web-security/os-command-injection)
- [OS command injection cheat sheet](https://portswigger.net/web-security/os-command-injection/cheat-sheet)
