# PortSwigger Web Security Academy: Broken Brute-Force Protection, IP Block

**1 Practitioner-level lab** · December 2026

**Category:** Authentication
**Tools:** Burp Suite (Intruder — Pitchfork, Repeater)

## Goal
Brute-force the victim `carlos`'s password, log in, and reach their account page — despite an IP-based brute-force protection that blocks the client after repeated failed logins.

## Walkthrough
1. Logged in as `wiener:peter` to capture a `POST /login` request:

   ```
   username=carlos&password=§candidate§
   ```

2. **Mapped the protection in Repeater.** Sent failed logins for `carlos` one by one. After **3 consecutive failures** the response changed to:

   > *"You have made too many incorrect login attempts. Please try again in 1 minute."*

   So the block is triggered by **3 consecutive failed attempts** and lasts ~1 minute.

3. **Found what resets the counter.** A **successful login** resets the failed-attempt counter. I have valid credentials of my own (`wiener:peter`), so a successful `wiener` login can be used to reset the counter mid-attack.

4. **Built a Pitchfork attack** (Burp Intruder) with **two payload positions**, so both the username and the password change together on each request:

   ```
   username=§1§&password=§2§
   ```

   - **Payload set 1 (username):** `carlos`, `wiener`, `carlos`, `wiener`, …
   - **Payload set 2 (password):** `<candidate>`, `peter`, `<candidate>`, `peter`, …

   The two lists are **aligned row-for-row**, so every even request is a genuine `wiener:peter` success that resets the counter, and `carlos` never accumulates 3 consecutive failures.

   | username | password | result |
   |---|---|---|
   | carlos | 123456 | failed attempt |
   | wiener | peter | success → counter reset |
   | carlos | password | failed attempt |
   | wiener | peter | success → counter reset |
   | … | … | … |

5. **Ran the attack from an unblocked state** (the attack must start while not blocked, or the `wiener` resets are rejected too). Sorted the results by **Status code**: failed logins returned **200**, while the one correct `carlos` row and every `wiener` reset returned **302** (redirect after a successful login).

6. The single **`carlos` row with a `302`** revealed the password. Logged in as `carlos` and opened **My account**. Lab solved.

## Root Cause
The brute-force protection counts only **consecutive** failed logins per IP and resets that counter on **any** successful login. An attacker who holds any valid account can interleave successful logins with guesses, so the consecutive-failure threshold is never reached and the protection is effectively bypassed.

## Remediation
- Do not reset the failed-attempt counter on an unrelated successful login; track failures per **target username**, not only by consecutive-attempt streaks.
- Apply rate limiting and lockouts that cannot be cleared by the attacker's own successful logins (e.g. per-account counters with time-based decay).
- Add protections that raise the cost of automation: CAPTCHA after N failures, exponential back-off, and alerting.
- Monitor for alternating success/failure patterns from a single source — a strong signal of this exact bypass.

## Key Takeaway
IP- and streak-based brute-force protection breaks when a **successful login resets the counter**. Holding any valid account lets an attacker weave logins between guesses and defeat the lockout entirely.
