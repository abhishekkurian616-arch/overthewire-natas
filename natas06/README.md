# Natas 6 → Level 7

## Level Task
Submit the correct secret key through a form to reveal the Natas 7 password.

## My Understanding
The page's source code shows that the submitted value is compared against a secret stored in a server-side include file (`includes/secret.inc`). If that include file is itself reachable over HTTP, the "secret" isn't actually secret.

## Solution
No terminal commands were needed. The file `includes/secret.inc` was requested directly in the browser, which revealed the secret key in plaintext. That key was then submitted through the form's input field.

## Command Breakdown
- N/A — solved by directly browsing to the leaked include file and resubmitting its value through the UI.

## Key Takeaways
- Server-side "include" files are not automatically protected — if they sit in a web-accessible path, they can be fetched directly.
- Never store secrets in files that live inside the public web root.