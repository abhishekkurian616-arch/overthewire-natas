# Natas 4 → Level 5

## Level Task
Get the password for Natas 5. The page says access is only granted to visitors coming "from" the Natas 5 page.

## My Understanding
The server is checking the `Referer` HTTP header to decide whether to show the password — it expects requests to look like they came from `natas5`'s page. Since this header is client-controlled, it can be spoofed with a plain HTTP request.

## Solution
```bash
curl -u natas4:[CURRENT-LEVEL_PASSWORD] -e "http://natas5.natas.labs.overthewire.org/" http://natas4.natas.labs.overthewire.org
```

## Command Breakdown
- `curl` — command-line tool used to send an HTTP request.
- `-u natas4:[CURRENT-LEVEL_PASSWORD]` — supplies HTTP Basic Auth credentials for the natas4 account (the password obtained from the previous level).
- `-e "http://natas5.natas.labs.overthewire.org/"` — sets the `Referer` header to the natas5 page, satisfying the server's check.
- `http://natas4.natas.labs.overthewire.org` — the target URL being requested.

## Key Takeaways
- The `Referer` header is entirely client-supplied and cannot be trusted for access control.
- `curl` is a fast way to craft custom HTTP headers without relying on the browser.