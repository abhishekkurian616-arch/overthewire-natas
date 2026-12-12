# Natas 8 → Level 9

## Level Task
Submit the correct key through the UI to reveal the Natas 9 password.

## My Understanding
The source code contains a hardcoded value representing the *encoded* form of the correct key. The encoding process is: base64-encode the key, reverse the resulting string, then convert that reversed string to hex. Since the encoding steps are known and reversible, the original key can be recovered by undoing each step in the opposite order.

## Solution
```bash
python3 -c 'import base64; print(base64.b64decode(bytes.fromhex("3d3d516343746d4d6d6c315669563362")[::-1]).decode())'
```

## Command Breakdown
- `python3 -c '...'` — runs an inline Python one-liner from the command line.
- `import base64` — loads the module needed for base64 decoding.
- `bytes.fromhex("3d3d...")` — converts the hardcoded hex string back into raw bytes.
- `[::-1]` — reverses the byte sequence (undoing the original reversal step).
- `base64.b64decode(...)` — decodes the now-correctly-ordered base64 data back to the original key bytes.
- `.decode()` — converts the decoded bytes into a readable string.
- `print(...)` — outputs the recovered key to the terminal.

## Key Takeaways
- "Security by obfuscation" (reversible encoding chains) is not real security — any known, deterministic transformation can be undone.
- Reading source code to identify exactly how a value was derived lets you reverse-engineer it step by step.