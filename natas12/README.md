# Natas 12 → Level 13

## Level Task
Find the Natas 13 password. The page allows image uploads.

## My Understanding
The upload feature doesn't validate file *content* — it appears to accept files based only on their extension or form field, not their actual MIME type. This means a PHP file containing a web shell payload can be uploaded and then executed by the server.

## Solution
No terminal commands were needed directly — a `.php` file containing a web shell payload was uploaded through the multipart form (with a `.jpg`-style filename used by the app to generate the access link), then the resulting URL was visited to execute commands, including reading the password file.

## Command Breakdown
- N/A — solved via a crafted file upload (PHP payload disguised with an image-style filename) followed by browsing to the generated link to trigger execution.

## Key Takeaways
- Validating uploads by filename/extension alone is insufficient — file content (MIME type, magic bytes) must also be checked.
- Unrestricted file upload leading to code execution is one of the most dangerous web vulnerability classes.