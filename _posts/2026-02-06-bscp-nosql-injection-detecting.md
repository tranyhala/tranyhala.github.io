---
title: "NoSQL Injection: Detecting Injection in a Category Filter (MongoDB)"
date: 2026-02-06 09:14:00 +0700
categories: [BSCP, NoSQL Injection]
tags: [portswigger, web-security-academy, lab, nosql-injection, mongodb]
toc: true
---

**Source:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/nosql-injection)  
**Level:** Apprentice  
**Status:** Not solved

---

## Summary

| Field | Value |
|-------|-------|
| **Vulnerability** | NoSQL injection in the product category filter |
| **Database** | MongoDB |
| **Objective** | Display unreleased products by injecting a boolean condition that always evaluates to true |

The product category filter uses MongoDB. User input is passed into a query without proper sanitization, allowing injection of JavaScript/JSON operators to manipulate the query logic.

---

## Solution Walkthrough

### Step 1: Intercept the category filter request

1. Access the lab in Burp's browser and click on a product category filter (e.g. Gifts).
2. In **Proxy > HTTP history**, find the category filter request (e.g. `GET /filter?category=Gifts`).
3. Right-click → **Send to Repeater**.

### Step 2: Detect syntax vulnerability

1. Submit a single quote `'` in the `category` parameter.
2. Observe a **JavaScript syntax error** in the response. This suggests user input is not sanitized and may be interpreted as code.

### Step 3: Confirm injection with valid syntax

1. Submit a payload that preserves valid syntax:

   ```
   Gifts'+'
   ```

2. URL-encode the payload (highlight it and press **Ctrl-U** in Burp).
3. If no syntax error occurs, server-side injection is likely.

### Step 4: Test boolean conditions

**False condition (no products):**

```
Gifts' && 0 && 'x
```

URL-encode and send. No products should be returned.

**True condition (products shown):**

```
Gifts' && 1 && 'x
```

URL-encode and send. Products in the Gifts category are retrieved.

### Step 5: Bypass the filter with always-true condition

Inject a condition that always evaluates to true so the query returns all products (including unreleased):

```
Gifts'||1||'
```

URL-encode and send the request.

### Step 6: Verify and solve

1. Right-click the response → **Show response in browser**.
2. Copy the URL and load it in Burp's browser.
3. Confirm the response contains **unreleased products**.
4. Lab solved.

---

## Key Concepts

### NoSQL vs SQL injection

| Aspect | SQL | NoSQL (MongoDB) |
|--------|-----|-----------------|
| Query language | SQL | JavaScript/JSON-like |
| Operators | `OR`, `AND`, `--`, `UNION` | `$or`, `$and`, `$gt`, `||`, `&&` |
| Injection style | String concatenation, comments | Operator injection, JSON |

### Why `'||1||'` works

The backend may build a query like:

```javascript
db.products.find({ category: "Gifts" })
```

With injection `Gifts'||1||'`:

```javascript
db.products.find({ category: "Gifts" || 1 || "" })
```

`1` is truthy, so the expression evaluates to `true` (or to a truthy value). Depending on how it's used, the effective filter becomes always-true, returning all documents including unreleased products.

### Boolean-blind technique

- `&& 0` → false → query matches nothing (or narrows results)
- `&& 1` → true → query matches as normal
- `|| 1` → always true → query matches everything (bypass)

---

## Payload reference

| Purpose | Payload |
|---------|---------|
| Syntax probe | `'` or `Gifts'+'` |
| False (no products) | `Gifts' && 0 && 'x` |
| True (products shown) | `Gifts' && 1 && 'x` |
| Bypass filter (all products) | `Gifts'||1||'` |

**Note:** URL-encode payloads before sending (e.g. `'` → `%27`, space → `+` or `%20`).

---

## References

- [NoSQL injection](https://portswigger.net/web-security/nosql-injection)
- [Detecting NoSQL injection (lab)](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection)
