# PortSwigger Web Security Academy: Brute-Forcing a Stay-Logged-In Cookie

**1 Practitioner-level lab** · December 2026

**Category:** Authentication
**Tools:** Burp Suite (Intruder with payload processing, Decoder, Repeater)

## Goal
Gain access to the victim `carlos`'s **My account** page by brute-forcing the vulnerable "stay logged in" cookie — without ever using the login form.

## Walkthrough
1. Logged in as `wiener:peter` with **"Stay logged in"** selected, which set a `stay-logged-in` cookie.
2. **Decoded the cookie** (Burp Decoder → Base64):

   ```
   d2llbmVyOj...  ->  wiener:51dc30ddc473d43a6011e9ebba6ca770
   ```

   The 32-character hex string is `md5("peter")`, so the cookie structure is:

   ```
   base64( username + ":" + md5(password) )
   ```

3. Sent the `GET /my-account` request to **Burp Intruder** and prepared the attack:
   - Changed the request line to `GET /my-account?id=carlos`.
   - Removed the `session` cookie, leaving only `Cookie: stay-logged-in=§...§` as the single **Sniper** payload position.
   - **Payload set:** the candidate password list.
   - **Payload processing rules (order matters):**
     1. **Hash → MD5**
     2. **Add prefix → `carlos:`**
     3. **Encode → Base64-encode**
   - **Unchecked** "URL-encode these characters" so the Base64 `+ / =` characters were sent intact.

   Each payload therefore became `base64("carlos:" + md5(candidate))` automatically.

4. Ran the attack and sorted by **Length**. 99 requests returned **302** (redirect to `/login`, length 194) — the cookie was rejected. **One** request returned **200** with a full account page (length 3471): the valid cookie.
5. The standout payload decoded to `carlos:` + `md5("dallas")`, so `carlos`'s password is **`dallas`**.
6. Set that `stay-logged-in` cookie value in the browser, removed the `session` cookie, and loaded `/my-account`. Logged in as `carlos`. Lab solved.

### Note on reading the results
Unlike a login-form brute force (where a **302** redirect marks a *successful* login), here the request is a **GET to a protected page**: a valid cookie returns the page (**200**), while an invalid one redirects to login (**302**). The signal is always the response that **differs from the rest**, regardless of which status code that is.

## Root Cause
The persistent-login cookie is a predictable, offline-forgeable token built from public and guessable material: the username plus an **unsalted MD5 hash** of the password. Anyone who learns the scheme can generate a valid cookie for any password guess and test it without rate limiting on the login form.

## Remediation
- Do not derive "remember me" tokens from the password. Use a **long, random, unpredictable** token stored server-side and mapped to the session.
- If a value must be hashed, use a **salted, slow password hash** (bcrypt/scrypt/Argon2), never raw MD5.
- Bind the token to additional context (device, rotation on use) and expire it.
- Apply rate limiting and anomaly detection to authenticated endpoints, not only to the login form.

## Key Takeaway
A "stay logged in" cookie is a credential. When it is a reversible, guessable function of the password (`base64(user:md5(pass))`), it can be brute-forced entirely offline and replayed — bypassing every protection built around the login form.
