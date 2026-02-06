---
title: "NoSQL Injection: Operator Injection to Bypass Authentication (MongoDB)"
date: 2026-02-06 09:16:00 +0700
categories: [BSCP, NoSQL Injection]
tags: [portswigger, web-security-academy, lab, nosql-injection, mongodb, authentication]
toc: true
---

**Source:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/nosql-injection)  
**Level:** Apprentice  
**Status:** Not solved

---

## Summary

| Field | Value |
|-------|-------|
| **Vulnerability** | NoSQL injection using MongoDB operators in the login form |
| **Database** | MongoDB |
| **Objective** | Log in as the administrator user |
| **Credentials (your account)** | `wiener:peter` |

The login functionality uses MongoDB. Username and password are passed directly into the query without sanitization, allowing injection of MongoDB operators such as `$ne` and `$regex` to bypass authentication.

---

## Solution Walkthrough

### Step 1: Log in and intercept the login request

1. In Burp's browser, log in with `wiener:peter`.
2. In **Proxy > HTTP history**, find the `POST /login` request.
3. Right-click → **Send to Repeater**.

### Step 2: Test MongoDB operator injection on username

1. Change the `username` parameter from `wiener` to:

   ```json
   {"$ne":""}
   ```

2. Send the request. If you are logged in, the application accepts MongoDB operators.

**Alternative test with `$regex`:**

```json
{"$regex":"wien.*"}
```

This matches usernames starting with `wien` (e.g. wiener). If login succeeds, operator injection is confirmed.

### Step 3: Understand the query behavior

1. Set `username` to `{"$ne":""}`.
2. Set `password` to `{"$ne":""}`.
3. Send the request.

If the response indicates **unexpected behavior** (e.g. multiple users matched or an error), the query is returning more than one user. This happens because both `username != ""` and `password != ""` match many documents.

### Step 4: Bypass authentication as admin

To log in as administrator, narrow the username with a regex that matches only admin:

1. Set `username` to:

   ```json
   {"$regex":"admin.*"}
   ```

2. Set `password` to:

   ```json
   {"$ne":""}
   ```

3. Send the request. The query matches the admin user (username matches `admin.*`, password matches any non-empty string).
4. Right-click the response → **Show response in browser**, copy the URL.
5. Paste the URL into Burp's browser to complete the login as administrator.
6. Lab solved.

---

## Key Concepts

### MongoDB operators used

| Operator | Meaning | Example |
|----------|---------|---------|
| `$ne` | Not equal | `{"$ne":""}` → match documents where the field is not empty |
| `$regex` | Regular expression | `{"$regex":"admin.*"}` → match usernames starting with `admin` |

### Expected backend query

The login likely builds a query like:

```javascript
db.users.findOne({
  username: req.body.username,
  password: req.body.password
});
```

With normal input: `username: "wiener"`, `password: "peter"`.

With injection:

- `username: {"$ne":""}` → "username is not empty"
- `password: {"$ne":""}` → "password is not empty"

Both conditions are true for many users, so the first matched document (often admin) may be returned.

### Why `$regex` works for admin

`{"$regex":"admin.*"}` matches usernames like `admin`, `administrator`, etc. Combined with `password: {"$ne":""}`, the query returns the admin user without knowing the actual password.

---

## Payload reference

| Purpose | Username | Password |
|---------|----------|----------|
| Test operator injection | `{"$ne":""}` | (any) |
| Test `$regex` | `{"$regex":"wien.*"}` | (any) |
| Login as admin | `{"$regex":"admin.*"}` | `{"$ne":""}` |

**Note:** Some applications expect JSON. If the request sends form data, you may need to ensure the parameter value is parsed as JSON (e.g. by sending the raw JSON body or using the correct Content-Type).

---

## References

- [NoSQL injection](https://portswigger.net/web-security/nosql-injection)
- [Exploiting NoSQL operator injection to bypass authentication (lab)](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-extract-data)
