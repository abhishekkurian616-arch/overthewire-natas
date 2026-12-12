# Natas 29 → Level 30

## Level Task
Find the Natas 30 password. The backend is written in Perl, and the UI lets you browse different Perl scripts.

## My Understanding
The page likely takes a `file` parameter to decide which script/page to display, and this is passed into a backend command (possibly via a pipe to a shell utility like `cat`). The source logic filters out the literal string `natas` from the `file` parameter to prevent accessing other levels' password files — but wildcard characters (like `?`) in a shell glob pattern can match individual characters, letting us spell "natas" as something like `n?tas` to bypass a literal string match while the shell still expands it to the real filename.

## Solution
`|cat+/etc/n?tas_webpass/n?tas30%00`

## Command Breakdown
- `|` — pipes into the underlying `cat` command that the backend script executes when processing the `file` parameter.
- `cat` — the command being invoked to read a file's contents.
- `+` — URL-encoded space, separating the `cat` command from its argument as required for the GET request.
- `/etc/n?tas_webpass/n?tas30` — the target password file path, with `?` as a single-character wildcard in place of the letter `a` in "natas", so the literal string "natas" never appears in the submitted parameter (bypassing the filter) while the shell glob still resolves it to the correct file at execution time.
- `%00` — a URL-encoded null byte, historically used to truncate the string as far as certain string-matching/length checks are concerned, further helping bypass validation logic.

## Key Takeaways
- Filtering based on a literal substring match (like blocking the word "natas") can be bypassed using shell wildcard characters that don't match the filter but still resolve correctly when interpreted by the shell.
- Piping user-controlled input into shell commands (even indirectly) is a recurring and dangerous pattern across multiple languages/backends (PHP, Perl, etc.).
- Burp Suite is well suited for crafting and sending precisely-encoded raw HTTP requests like this.