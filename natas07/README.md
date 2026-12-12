# Natas 7 → Level 8

## Level Task
Find the Natas 8 password. The site has "Home" and "About" links that load different pages.

## My Understanding
The navigation links load different pages via a `page` parameter in the URL. If this parameter is used to directly include a file path without validation, it may be possible to point it at an arbitrary file on the filesystem (Local File Inclusion).

## Solution
No terminal commands were needed. The `page` URL parameter was changed to point at `/etc/natas_webpass/natas8`, and the browser displayed its contents directly.

## Command Breakdown
- N/A — solved by editing the `page` query parameter in the address bar.

## Key Takeaways
- A URL parameter used to select included files is a classic Local File Inclusion (LFI) vector.
- Always validate/whitelist file paths taken from user input before including them server-side.