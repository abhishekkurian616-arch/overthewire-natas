# Natas 11 → Level 12

## Level Task
Find the Natas 12 password. The site stores display preferences (like `showpassword` and `bgcolor`) in a cookie called `data`.

## My Understanding
The `data` cookie value is XOR-encrypted. We know the plaintext format is JSON: `{'showpassword':'no', 'bgcolor':'#ffffff'}`. Since we have both the cookie's encoded value and its known plaintext, we can recover the XOR key (or equivalently the ciphertext bytes), then use that same ciphertext to XOR-encrypt a *modified* plaintext (`showpassword` set to `yes`) to forge a valid cookie.

## Solution
No terminal commands were needed — this was done with manual/scripted XOR arithmetic against the decoded cookie value, then re-encoding the forged result and setting it as the `data` cookie in the browser.

## Command Breakdown
- N/A — the process was: decode cookie → XOR against known plaintext to get the ciphertext/key stream → XOR that ciphertext against a new plaintext with `showpassword` set to `yes` → re-encode and set as the forged cookie.

## Key Takeaways
- XOR encryption with a known or reused keystream is trivially broken once any plaintext/ciphertext pair is known.
- Client-side cookies that control security-sensitive flags (`showpassword`) should never be trusted, encrypted or not.