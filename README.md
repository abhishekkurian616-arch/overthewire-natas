# OverTheWire: Natas — Write-ups

Personal write-ups documenting how I solved each level of the [OverTheWire Natas](https://overthewire.org/wargames/natas/) wargame, a series of web-security challenges covering common vulnerability classes (information disclosure, injection, broken auth, insecure deserialization, cryptographic weaknesses, and more).

Each level has its own folder containing a `README.md` with:
- The level's task
- My understanding of what the challenge was actually testing
- The exact commands/scripts I used to solve it
- A line-by-line explanation of those commands
- Key takeaways / lessons learned

## Quick Links

| Level | Topic | Link |
|---|---|---|
| Natas 0 → 1 | Info disclosure via HTML comments | [natas0/README.md](natas0/README.md) |
| Natas 1 → 2 | Bypassing disabled right-click | [natas1/README.md](natas1/README.md) |
| Natas 2 → 3 | Open directory listing | [natas2/README.md](natas2/README.md) |
| Natas 3 → 4 | `robots.txt` disclosure | [natas3/README.md](natas3/README.md) |
| Natas 4 → 5 | `Referer` header spoofing | [natas4/README.md](natas4/README.md) |
| Natas 5 → 6 | Cookie tampering (auth bypass) | [natas5/README.md](natas5/README.md) |
| Natas 6 → 7 | Exposed server-side include | [natas6/README.md](natas6/README.md) |
| Natas 7 → 8 | Local File Inclusion (LFI) | [natas7/README.md](natas7/README.md) |
| Natas 8 → 9 | Reversible encoding scheme | [natas8/README.md](natas8/README.md) |
| Natas 9 → 10 | OS command injection | [natas9/README.md](natas9/README.md) |
| Natas 10 → 11 | Command injection w/ character filtering bypass | [natas10/README.md](natas10/README.md) |
| Natas 11 → 12 | XOR cookie forgery | [natas11/README.md](natas11/README.md) |
| Natas 12 → 13 | Unrestricted file upload (RCE) | [natas12/README.md](natas12/README.md) |
| Natas 13 → 14 | File upload bypass via image header | [natas13/README.md](natas13/README.md) |
| Natas 14 → 15 | SQL injection (auth bypass) | [natas14/README.md](natas14/README.md) |
| Natas 15 → 16 | Blind SQL injection (boolean-based) | [natas15/README.md](natas15/README.md) |
| Natas 16 → 17 | Command injection via `$()` substitution | [natas16/README.md](natas16/README.md) |
| Natas 17 → 18 | Blind SQL injection (time-based) | [natas17/README.md](natas17/README.md) |
| Natas 18 → 19 | Session ID brute-forcing | [natas18/README.md](natas18/README.md) |
| Natas 19 → 20 | Session ID brute-forcing w/ known encoding | [natas19/README.md](natas19/README.md) |
| Natas 20 → 21 | Session file injection | [natas20/README.md](natas20/README.md) |
| Natas 21 → 22 | Cross-page session/cookie hijacking | [natas21/README.md](natas21/README.md) |
| Natas 22 → 23 | Missing `exit()` after redirect | [natas22/README.md](natas22/README.md) |
| Natas 23 → 24 | PHP type juggling | [natas23/README.md](natas23/README.md) |
| Natas 24 → 25 | `strcmp()` array bypass | [natas24/README.md](natas24/README.md) |
| Natas 25 → 26 | Path traversal + log poisoning (LFI to RCE) | [natas25/README.md](natas25/README.md) |
| Natas 26 → 27 | PHP object injection (magic methods) | [natas26/README.md](natas26/README.md) |
| Natas 27 → 28 | Username truncation / account collision | [natas27/README.md](natas27/README.md) |
| Natas 28 → 29 | AES-ECB block splicing + SQL injection | [natas28/README.md](natas28/README.md) |
| Natas 29 → 30 | Perl command injection w/ wildcard filter bypass | [natas29/README.md](natas29/README.md) |
| Natas 30 → 31 | Perl type confusion (array vs. scalar) | [natas30/README.md](natas30/README.md) |
| Natas 31 → 32 | Perl file upload abuse | [natas31/README.md](natas31/README.md) |
| Natas 32 → 33 | Discovering & executing a server-side binary | [natas32/README.md](natas32/README.md) |
| Natas 33 → 34 | PHAR deserialization | [natas33/README.md](natas33/README.md) |

## Key Skills Covered

- **Web reconnaissance** — reading page source, HTML comments, `robots.txt`, directory listings
- **HTTP fundamentals** — headers (`Referer`, `User-Agent`), cookies, redirects, Basic Auth
- **Injection attacks** — OS command injection, SQL injection (classic, blind boolean-based, blind time-based), log poisoning
- **Authentication & session weaknesses** — predictable/brute-forceable session IDs, cookie tampering, session fixation/hijacking
- **Language-specific quirks** — PHP type juggling, `strcmp()` misuse, Perl scalar/array confusion
- **File upload vulnerabilities** — MIME/extension bypass, image-header bypass, unrestricted upload leading to RCE
- **Deserialization attacks** — PHP object injection via magic methods, PHAR deserialization
- **Cryptography pitfalls** — XOR key reuse, AES-ECB block-splicing attacks
- **Practical tooling** — `curl`, Python (`requests`), Burp Suite, browser DevTools

## How to Use This Repo

1. Each level's folder (`natasN/`) corresponds to the level you start at, and its `README.md` documents how to get the password for level `N+1`.
2. Folders are meant to be read independently — you don't need to go in order, though the difficulty generally increases as the level number goes up.
3. Any scripts shown inline in a level's README are meant to be copied into a local `.py` (or equivalent) file and run against that level's live instance at `natasN.natas.labs.overthewire.org`.
4. Passwords are never stored in plaintext in this repo. You'll see two placeholders used throughout:
   - `[CURRENT-LEVEL_PASSWORD]` — the password for the level you're currently solving (already in your possession).
   - `[NEXT-LEVEL_PASSWORD]` — the password the level's solution reveals, intentionally omitted.
5. If you're following along, you'll need to play the actual game at [overthewire.org/wargames/natas](https://overthewire.org/wargames/natas/) to obtain your own real credentials at each step.

## Disclaimer

This repository is for **educational purposes only**, documenting my personal progress through the OverTheWire Natas wargame — a legal, intentionally vulnerable environment built specifically for learning web application security.

None of the techniques described here should be used against any system you do not own or do not have explicit, written authorization to test. Unauthorized access to computer systems is illegal in most jurisdictions. The author assumes no responsibility for misuse of the information contained in this repository.

Actual level passwords have been redacted and replaced with placeholders; this repo contains no secrets.