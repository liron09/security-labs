---
title: Password reset broken logic
platform: PortSwigger Web Security Academy
category: Authentication
difficulty: Practitioner
date: 2026-11-29
status: solved
tags: [web-security, authentication, password-reset, business-logic, idor, burp]
---

# Password reset broken logic

## Summary
The password-reset flow trusted the `username` field in the request body to
decide whose password to change, instead of binding the reset token to a user
server-side. Changing `username` to `carlos` reset his password using the
attacker's own valid token.

## Goal
Reset Carlos's password and log into his account.
Test account: `wiener:peter`.

## Walkthrough
1. Requested a password reset for `wiener` and opened the link from the Email client.
2. Entered a new password and intercepted the `POST /forgot-password` request in Burp.
3. Original request body:
   ```http
   POST /forgot-password?temp-forgot-password-token=<TOKEN> HTTP/2
   Host: <lab>.web-security-academy.net
   Content-Type: application/x-www-form-urlencoded

   temp-forgot-password-token=<TOKEN>&username=wiener&new-password-1=kiki&new-password-2=kiki
   ```
4. Sent to Repeater and changed `username=wiener` → `username=carlos`
   (kept the token unchanged).
5. Response returned `302 Found` → `Location: /` = success.
6. Logged in as `carlos:kiki` → Lab solved.

## Root Cause
- The reset token was **not bound** to a user server-side (no server-side binding).
- Target identity was taken from attacker-controlled input (`username` in the body) → **IDOR** on the reset mechanism.
- The token was valid but meaningless: in some versions it can even be removed entirely.

## Remediation
- Bind each reset token to a specific account server-side, and derive the user
  identity **from the token only** — not from a separate request field.
- Make the token single-use, short-lived, and high-entropy.
- Invalidate the token immediately after use and never accept a `username` field as input.

## Takeaways
- Golden rule: **never trust the client** — even in "internal" flows like reset.
- For any mechanism that identifies a user, check where the identity comes from: token? session? or free input?
- Red flag to test: an identity field (`username`/`id`/`email`) sent alongside an authenticated request.
