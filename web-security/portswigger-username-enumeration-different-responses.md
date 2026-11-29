# PortSwigger Web Security Academy: Username Enumeration via Different Responses

**1 Apprentice-level lab** · November 2026

**Category:** Authentication
**Tools:** Burp Suite (Intruder — Sniper)

## Goal
Identify a valid username, brute-force its password, and log in.

## Walkthrough
1. Captured `POST /login` → **Send to Intruder** (Sniper).
2. **Phase 1 — username:** marked `username` as the payload position, loaded the Candidate usernames list (101 entries), **Start attack**.
3. Sorted by **Length** → `auction` returned **3354** while every other response returned 3352. The outlier is the valid username (`Invalid username` vs `Incorrect password`).
4. **Phase 2 — password:** fixed `username=auction`, marked `password` as the payload, loaded the Candidate passwords list, **Start attack**.
5. Found the response with **Status 302** (successful login) → that is the password.
6. Logged in as `auction`. Lab solved.

## Root Cause
The server returns different responses for valid vs invalid usernames, allowing an attacker to map which accounts exist before attacking passwords.

## Remediation
- Return a generic, identical error for both cases ("Invalid username or password").
- Keep response time uniform to block timing-based enumeration.
- Apply rate limiting, account lockout, and MFA to harden against brute force.

## Key Takeaway
A tiny difference in a response (length, wording, status code) is enough to separate existing from non-existing accounts.
