# Natas 2 → Level 3

## Level Task
Find the password for Natas 3, which isn't directly linked on the page.

## My Understanding
The page references a `pixel.png` image. Following the implied directory structure suggests there's an open `/files` directory that may be browsable, potentially exposing more than just the image.

## Solution
No terminal commands were needed. Navigating to the `/files` directory exposed a directory listing, and opening `users.txt` inside it revealed the password.

## Command Breakdown
- N/A — solved by browsing directly to `/files` and then to `users.txt` in the browser.

## Key Takeaways
- Referenced asset paths can reveal the existence of entire directories.
- Open directory listings are a common and easy source of information disclosure.