# Natas 3 → Level 4

## Level Task
Find the password for Natas 4. The page states it has protection against search engine crawlers.

## My Understanding
"Protection against search bots" is a strong hint that a `robots.txt` file exists. `robots.txt` tells crawlers which paths *not* to index — which often ironically reveals the existence of sensitive/hidden paths to a human reader.

## Solution
No terminal commands were needed. Navigating to `/robots.txt` listed a disallowed path, and visiting that secret folder directly revealed the password.

## Command Breakdown
- N/A — solved by browsing to `robots.txt` and then the disclosed folder.

## Key Takeaways
- `robots.txt` is meant to guide search engines but often discloses "hidden" paths to anyone who reads it.
- Never rely on an undisclosed path as a security control ("security through obscurity").