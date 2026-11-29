# PortSwigger Web Security Academy: Authentication Bypass via Information Disclosure

**1 Practitioner-level lab** · November 2026

**Category:** Information Disclosure
**Tools:** Burp Suite (Repeater, Match and Replace), HTTP TRACE method

## Goal
Reach the admin panel and delete `carlos`.

## Walkthrough
1. Visited `/admin` → *"Admin interface only available to local users."* Access is decided by IP.
2. Sent **`TRACE /admin`** in Repeater. The response (`Content-Type: message/http`) reflected the request back and revealed a header injected by the front-end proxy:

   ```
   X-Custom-IP-Authorization: 79.177.135.209
   ```

3. **Proxy → Match and Replace** → new rule:
   - **Type:** `Request header`
   - **Match:** empty
   - **Replace:** `X-Custom-IP-Authorization: 127.0.0.1`
4. Visited `/admin` — the site treated the request as local and opened the panel.
5. Deleted `carlos`. Lab solved.

## Root Cause
The TRACE method was enabled and disclosed an internal header. Access control also relied on a header that the client can forge (`127.0.0.1` = loopback / internal).

## Remediation
- Disable the **TRACE** method (and other debug methods) in production.
- Do not base authentication on forgeable headers; determine the real client IP at the edge, not from a client-supplied header.
- Strip or overwrite internal headers at the internet boundary.

## Key Takeaway
Information disclosure (an internal header name) combined with trust in a forgeable header equals a full authentication bypass.
