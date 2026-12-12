# Natas 25 → Level 26

## Level Task
Find the Natas 26 password. The page displays a quote and lets you switch its display language.

## My Understanding
Each language option corresponds to a file containing the same quote in a different language, selected via a `lang` parameter. Direct directory traversal (`../`) appears to be blocked. However, we know our own session ID and that a corresponding log file exists for it (likely containing our own request data, including headers). By pointing the `lang` parameter at our own log file and injecting a PHP payload into the `User-Agent` header, we may be able to get our injected payload interpreted as PHP when the log file is "included" as the language file — provided we can get the path traversal to work. Since direct traversal to the log's real location fails (the code expects the lang file at a specific path), we iteratively add more `../` segments and resubmit until the path actually resolves to where the log file lives, at which point the injected PHP in the User-Agent executes.

## Solution
No single fixed command — the exploitation was iterative, performed with Burp Suite and Burp's browser:
1. Submit a request with `lang` pointed at the session log file's expected relative path.
2. Inject a PHP payload (e.g., a `system()` call reading the password file) into the `User-Agent` header of the same request.
3. Resubmit, incrementally adding an extra `../` to the `lang` path each time, until the response shows both the injected payload executing (password appears) and an error indicating the file wasn't found at the originally expected location — confirming the correct number of traversal levels.

## Command Breakdown
- N/A — no single terminal command; solved through iterative manual/Burp-assisted requests varying the `lang` path depth and `User-Agent` payload.

## Key Takeaways
- Log Poisoning: if an attacker-controlled value (like `User-Agent`) ends up written into a log file, and that log file can later be included/executed as code, this becomes a powerful RCE primitive.
- Partial or incomplete path traversal protections can often be bypassed by varying the number of `../` segments until the real path is reached.
- Combining two separate weaknesses (log file inclusion + unsanitized header logging) is a common pattern in more advanced web exploitation.