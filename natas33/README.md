# Natas 33 → Level 34

## Level Task
Find the Natas 34 password. This level is based on PHP's `phar` (PHP Archive) format.

## My Understanding
The application doesn't reveal the password directly — instead, it validates uploaded files by checking their signature against a hardcoded value in the source code. Testing a random file upload shows that uploaded files are stored at a path outside the normal web root, but a known, predictable location. Knowing this, we can craft a malicious file that, when processed through the application's "executor" logic, runs arbitrary code — specifically by building it as a `.phar` archive (which can contain PHP metadata designed to pass the signature check) and then accessing it via the `phar://` stream wrapper, which causes PHP to parse and execute the archive's embedded code.

## Solution
No single fixed command — the overall process:
1. Upload a random test file via the application to observe that uploads are stored at a known server path (outside web root).
2. Upload the actual malicious payload file to that same identified path.
3. Create a `.phar` archive using a separate PHP script, crafted to satisfy the application's signature verification while embedding a malicious payload.
4. Trigger the application's "executor" function against the uploaded file's path, prefixed with the `phar://` stream wrapper, so PHP deserializes/executes the embedded malicious code when the archive is accessed.

## Command Breakdown
- N/A — no single terminal command; solved via a sequence of crafted uploads and a custom phar-generation PHP script, exploiting the `phar://` wrapper's deserialization behavior.

## Key Takeaways
- PHP's `phar://` stream wrapper can trigger object deserialization (and therefore any related PHP Object Injection gadgets) on files that aren't explicitly `.phar` extensions, making file-type checks based on extension alone insufficient.
- Signature checks on uploaded files only protect against tampering if the signing/verification process itself can't be bypassed by constructing a file that independently satisfies the check.
- PHAR deserialization attacks are a well-known and powerful class of PHP vulnerabilities, worth understanding deeply for real-world PHP security work.