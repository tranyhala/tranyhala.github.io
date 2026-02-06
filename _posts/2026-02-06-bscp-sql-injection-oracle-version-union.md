---
title: "SQL Injection (Oracle): Querying DB Type & Version with a UNION Attack"
date: 2026-02-06 09:10:00 +0700
categories: [BSCP, SQL Injection]
tags: [portswigger, web-security-academy, lab, sql-injection, oracle, union]
toc: true
---

**Source:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/sql-injection)  
**Level:** Practitioner  
**Status:** Not solved

---

## Summary

| Field | Value |
|-------|-------|
| **Vulnerability** | SQL injection in the product category filter |
| **Technique** | UNION attack |
| **Target** | Oracle database |
| **Objective** | Display the database version string |
| **Methodology** | Blind discovery: Burp Active Scan → manual exploitation |

This lab follows a blind discovery workflow: detect the vulnerability with Burp Active Scan, then exploit manually with a UNION attack. Oracle requires every `SELECT` to include a `FROM` clause—use the `dual` table for dummy selects.

---

## Solution Walkthrough

### Phase 1: Discovery (Burp Active Scan)

**Objective:** Detect SQL injection without prior knowledge.

1. Open Burp Suite and configure the browser to use it as a proxy.
2. Navigate to the lab and browse through the application (especially the product category filter—this triggers requests with injectable parameters).
3. In **Proxy > HTTP history**, identify requests that include the category parameter (e.g. `GET /filter?category=Gifts`).
4. Right-click the request → **Scan** (or send to **Scanner**).
5. In **Dashboard** or **Target > Site map**, launch an **Active scan** for the URL/parameter.
6. Wait for the scan to complete. Burp Scanner will report findings under **Dashboard > Issue activity**.
7. Review the SQL injection finding(s)—note the vulnerable parameter and proceed to manual exploitation.

### Phase 2: Manual Exploitation (UNION Attack)

**Objective:** Display the database version string to complete the lab.

1. Intercept the category filter request in Burp Proxy.
2. **Determine the number of columns and which columns contain text:**
   - Probe column count (e.g. `ORDER BY 1`, `ORDER BY 2`, …) until an error occurs, or use `UNION SELECT NULL,NULL,...` and increment until the query succeeds.
   - Once you know the count, identify which columns accept text by replacing `NULL` with strings like `'abc'`.
   - Verify that the query returns **two columns, both of which contain text**, using this payload in the `category` parameter:

   ```
   '+UNION+SELECT+'abc','def'+FROM+dual--
   ```

   If `abc` and `def` appear in the response, both columns accept text and you can proceed.

3. Retrieve the database version:

   ```
   '+UNION+SELECT+BANNER,+NULL+FROM+v$version--
   ```

4. The version string appears in the response—lab solved.

---

## Key Concepts

### Oracle-specific notes

- **`FROM dual`**: Oracle's dummy table. Required when a `SELECT` does not query a real table.
- **`v$version`**: Oracle system view containing database version information.
- **`BANNER`**: Column in `v$version` that holds the version string.

### UNION attack requirements

1. Number of columns in injected query must match the original query.
2. Data types must be compatible (use `NULL` or `'abc'` for type probing).
3. Target database must support UNION (Oracle, MySQL, PostgreSQL, etc.).

---

## Payload reference

| Purpose | Payload |
|---------|---------|
| Find columns (Oracle) | `'+UNION+SELECT+'abc','def'+FROM+dual--` |
| Get version (Oracle) | `'+UNION+SELECT+BANNER,+NULL+FROM+v$version--` |

---

## References

- [SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
- [Examining the database](https://portswigger.net/web-security/sql-injection/examining-the-database)
- [UNION attacks](https://portswigger.net/web-security/sql-injection/union-attacks)
