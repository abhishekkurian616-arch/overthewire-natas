# Natas 21 → Level 22

## Level Task
Find the Natas 22 password. There are two co-located pages under the same domain: `natas21` and `natas21-experimenter`.

## My Understanding
By default, these two pages don't share session cookies in the browser, as confirmed in DevTools. However, since they're on the same domain, a cookie set via one path can potentially be reused on the other if we forge it manually. The `natas21-experimenter` page allows injecting an arbitrary key-value pair (e.g., `admin=1`) into its session, and that same forged cookie can then be passed to `natas21` to gain admin access there too.

## Solution
No terminal commands were needed for the final exploit (a Python script attempt didn't work). The challenge was solved using Burp Suite: a forged cookie containing `admin=1` was created via the `natas21-experimenter` page, then manually applied to requests against the `natas21` page, which revealed the password on refresh.

## Command Breakdown
- N/A — solved by manually forging and replaying a cookie between two paths on the same domain using Burp Suite.

## Key Takeaways
- Cookies scoped to a domain (not just a specific path) can potentially be shared/reused across different applications or pages on that same domain.
- Session/privilege data (like `admin=1`) should never be stored in a forgeable client-side cookie.
- Burp Suite is extremely useful for manually crafting and replaying HTTP requests when a scripted approach runs into friction.