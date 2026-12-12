# Natas 10 → Level 11

## Level Task
Find the Natas 11 password. The search feature is similar to the previous level, but command-separator characters are now filtered.

## My Understanding
Characters like `;`, `|`, and `&` are blacklisted, preventing the simple command-chaining trick from the last level. However, characters like `.` and `*` are still allowed, and `grep` itself supports `.* ` as a wildcard pattern meaning "match any characters." This can be abused to make `grep` output the contents of an arbitrary second file.

## Solution
`.* /etc/natas_webpass/natas11`

## Command Breakdown
- `.*` — a regex wildcard pattern passed as the search term; it matches any line, effectively telling `grep` to treat every line as a match.
- `/etc/natas_webpass/natas11` — supplied as an additional "filename" argument to the underlying `grep` command, causing it to also read and dump that file's contents alongside the normal search target.

## Key Takeaways
- Blacklisting specific characters (`;`, `|`, `&`) doesn't stop injection if other metacharacters are still permitted.
- Input validation should use an allow-list of expected input, not a deny-list of "dangerous" characters.