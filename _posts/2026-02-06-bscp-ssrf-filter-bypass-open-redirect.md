---
title: "SSRF: Bypass a Local-Only Filter Using an Open Redirect"
date: 2026-02-06 09:22:00 +0700
categories: [BSCP, SSRF]
tags: [portswigger, web-security-academy, lab, ssrf, open-redirect]
toc: true
---

**Source:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/ssrf)  
**Level:** Practitioner  
**Status:** Not solved

---

## Summary

| Field | Value |
|-------|-------|
| **Vulnerability** | SSRF in the stock check feature |
| **Restriction** | `stockApi` is limited to the local application (same host) |
| **Bypass** | Open redirect on the local application (`next product` feature) |
| **Objective** | Access `http://192.168.0.12:8080/admin` and delete user `carlos` |
| **Methodology** | Manual testing in Burp Repeater (discover redirect → chain SSRF) |

The stock checker fetches data from an internal system. Direct SSRF to arbitrary hosts is blocked, so the exploit chains an **open redirect** on the local app to reach an internal admin service.

---

## Solution Walkthrough

### Phase 1: Identify the SSRF sink (stock checker)

1. Visit any product page and click **Check stock**.
2. Intercept the request in Burp and send it to **Repeater**.
3. Locate the `stockApi` parameter (this is the server-side fetch target).
4. Tamper with `stockApi` to point to a different host and observe it is blocked (the app only allows local URLs).

### Phase 2: Find an open redirect on the local application

1. Click **Next product**.
2. Intercept the request/response and observe the `path` parameter is reflected into a `Location` header.
3. Confirm open redirection by setting `path` to an absolute URL and seeing the redirect target change.

Example redirect gadget:

```
/product/nextProduct?path=http://example.com/
```

### Phase 3: Chain the open redirect into the SSRF

Feed the redirect gadget into `stockApi` so the server-side fetch:

1) Requests a **local** URL (allowed), which  
2) Responds with a redirect to the **internal admin** host, which  
3) The stock checker follows.

Use this as `stockApi`:

```
/product/nextProduct?path=http://192.168.0.12:8080/admin
```

Send the modified stock check request and verify the response contains the admin interface HTML.

### Phase 4: Delete `carlos`

Amend the redirect target to hit the delete endpoint:

```
/product/nextProduct?path=http://192.168.0.12:8080/admin/delete?username=carlos
```

Send again. The stock checker follows the redirect and triggers the delete action. The lab is solved when `carlos` is deleted.

---

## Key Concepts

### SSRF allowlist bypass via redirect

Even if an SSRF sink only allows local URLs, it can be bypassed by requesting an allowlisted endpoint that issues a redirect to a forbidden internal host (if redirects are followed server-side).

### Open redirect

An open redirect occurs when user-controlled input is placed into the `Location` header without validation, allowing redirects to arbitrary external/internal URLs.

---

## Payload reference

| Goal | Value |
|------|-------|
| View admin | `stockApi=/product/nextProduct?path=http://192.168.0.12:8080/admin` |
| Delete carlos | `stockApi=/product/nextProduct?path=http://192.168.0.12:8080/admin/delete?username=carlos` |

---

## References

- [SSRF](https://portswigger.net/web-security/ssrf)
- [SSRF with filter bypass via open redirection (lab)](https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection)
