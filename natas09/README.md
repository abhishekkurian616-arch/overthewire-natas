# Natas 9 → Level 10

## Level Task
Find the Natas 10 password. The page runs a search feature backed by `grep`.

## My Understanding
The source code passes a user-supplied `$key` value directly into a `grep` shell command. If that value isn't sanitized, it may be possible to break out of the intended `grep` argument and inject additional shell commands.

## Solution
```bash
# Step 1: baseline test
needle

# Step 2: command injection test
; ls -la #
```

## Command Breakdown
- `needle` — a normal search term submitted first to see the expected/default behavior of the search feature.
- `; ls -la #` — the `;` ends the original `grep` command, `ls -la` lists the current directory's contents with permissions, and `#` comments out anything the application appends afterward so the injected command runs cleanly.

## Key Takeaways
- Never pass user input directly into a shell command without sanitization — this is classic OS command injection.
- Testing with a harmless command (`ls -la`) first is a safe way to confirm injection works before running something more targeted.