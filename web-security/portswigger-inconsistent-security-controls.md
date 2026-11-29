# PortSwigger Web Security Academy: Inconsistent Security Controls

**1 Practitioner-level lab** · November 2026

**Category:** Business Logic
**Tools:** Browser, email client

## Goal
Delete user `carlos` through the admin panel.

## Walkthrough
1. Opened the **email client** to get a temporary address (`...@exploit-server.net`).
2. Registered with that address (registering with `@dontwannacry.com` is blocked).
3. Confirmed registration via the link in the received email.
4. Logged in with the new account.
5. **My account** → changed email to `hacker@dontwannacry.com`.
6. The **Admin panel** appeared → deleted `carlos`. Lab solved.

## Root Cause
Admin access is decided by the account's email domain. Registration blocks the privileged `@dontwannacry.com` domain, but the change-email function does not apply the same check — the same restriction is enforced inconsistently across two features.

## Remediation
- Enforce the same security check everywhere the sensitive value can change (registration *and* email update).
- Do not base privilege on an attribute the user can set for themselves.

## Key Takeaway
A control in one place is worthless if it is missing in another path that reaches the same outcome.
