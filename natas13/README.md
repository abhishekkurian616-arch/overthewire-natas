# Natas 13 → Level 14

## Level Task
Find the Natas 14 password. The upload feature from the previous level now has an added check.

## My Understanding
This level additionally verifies that the uploaded file's image header/magic bytes actually identify it as an image, unlike the last level which only checked the filename. A payload file can still be prepared with a valid image header prepended, followed by executable PHP code, to pass this check while still functioning as a web shell.

## Solution
No terminal commands were needed directly — a file was crafted with a valid image header followed by a PHP payload, uploaded through the form, and then accessed via the generated link to execute commands and retrieve the password.

## Command Breakdown
- N/A — solved via a crafted "polyglot" file (valid image header + PHP code) uploaded and then triggered by visiting its URL.

## Key Takeaways
- Checking image headers (magic bytes) is better than checking filenames, but still insufficient on its own — a file can be a valid image *and* contain executable code.
- Defense needs to combine multiple checks (content-type validation, file storage outside the web root, disabling script execution in upload directories, etc.).