# Natas 22 → Level 23

## Level Task
Find the Natas 23 password, accessible via a hidden endpoint called `revelio` that's supposed to be admin-only.

## My Understanding
Requesting `index.php?revelio` triggers a server-side check for an admin session. If that check fails, the server issues a redirect (HTTP 302) to the root page — but critically, the PHP script doesn't call `exit()` or `die()` after sending the redirect header. This means the rest of the script keeps executing and still generates the password in the HTTP response body, even though the browser would normally follow the redirect and never show that body.

## Solution
```bash
curl -u natas22:[CURRENT-LEVEL_PASSWORD] "http://natas22.natas.labs.overthewire.org/index.php?revelio"
```

## Command Breakdown
- `curl` — sends an HTTP request without automatically following redirects by default.
- `-u natas22:[CURRENT-LEVEL_PASSWORD]` — supplies HTTP Basic Auth credentials.
- `"http://natas22.../index.php?revelio"` — the hidden endpoint; because `curl` doesn't follow the 302 redirect unless told to, it prints the raw response body (which still contains the password due to the missing `exit()`).

## Key Takeaways
- Sending a redirect header does not stop PHP script execution — you must explicitly call `exit()`/`die()` afterward.
- Tools like `curl` let you inspect the *actual* server response rather than the browser's post-redirect behavior, exposing bugs that are invisible in a normal browser flow.