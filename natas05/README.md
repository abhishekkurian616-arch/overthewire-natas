# Natas 5 → Level 6

## Level Task
Get the password for Natas 6. The page claims you must be logged in to see it.

## My Understanding
"Logged in" status is tracked with a cookie named `loggedin`, currently set to `0`. If this value is trusted by the server without further verification, simply changing it client-side should grant access.

## Solution
No terminal commands were needed. The `loggedin` cookie was edited from `0` to `1` directly in the browser's DevTools (Application/Storage tab), then the page was refreshed.

## Command Breakdown
- N/A — solved by editing a cookie value in browser DevTools.

## Key Takeaways
- Session/authorization state should never be trusted purely from a client-side cookie value.
- Boolean flags in cookies (`loggedin=0/1`) are an obvious and easy target for tampering.