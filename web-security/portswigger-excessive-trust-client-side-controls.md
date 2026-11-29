# PortSwigger Web Security Academy: Excessive Trust in Client-Side Controls

**1 Apprentice-level lab** · November 2026

**Category:** Business Logic
**Tools:** Burp Suite (Intercept)

## Goal
Buy the "Lightweight l33t Leather Jacket" ($1337) with only $100 of store credit.

## Walkthrough
1. Logged in as `wiener:peter`.
2. Burp → **Intercept on**.
3. In the store, clicked **Add to cart** on the jacket.
4. Captured the `POST /cart` request:

   ```
   productId=1&redir=PRODUCT&quantity=1&price=133700
   ```

   The `price` field (in cents) is submitted straight from the browser.
5. Changed it to `price=1` → **Forward**.
6. **Intercept off** → **Cart** → **Place order**. Lab solved.

## Root Cause
The price is computed on the client and submitted to the server, which trusts it instead of recomputing the value from the catalog on the server side.

## Remediation
- Never trust business-critical values (price, quantity, discount) coming from the client.
- Compute the price server-side against a trusted source (database); ignore any price supplied in the request.

## Key Takeaway
*Never trust the client.* Any value that drives a business decision must be validated server-side.
