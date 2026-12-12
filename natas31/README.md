# Natas 31 → Level 32

## Level Task
Find the Natas 32 password. The level involves a file upload feature built in Perl.

## My Understanding
The source code uses `$cgi->upload('file')` to handle file uploads, but this function call doesn't verify that the submitted value is actually a legitimate uploaded file object — it has no protection against a crafted request that supplies something else entirely in that field's place. By inspecting the real POST request in Burp Suite (which shows both the uploaded file's multipart data and the submit button's field), we can modify the request's target URL to point at the server location containing the next level's password, then replace the file field's value with a specially crafted object referencing `ARGV` (effectively redirecting what the "file" parameter resolves to) placed ahead of the actual uploaded file data, tricking the backend into reading and returning the target file's contents instead of a real upload.

## Solution
No fixed terminal command — solved via Burp Suite by intercepting the upload POST request, changing the destination URL to the next-level password file's server path, and modifying the multipart body's file field to reference `ARGV` ahead of the actual file content before resending.

## Command Breakdown
- N/A — solved via manual request tampering in Burp Suite (modified target URL + crafted multipart body field).

## Key Takeaways
- File upload handling functions must validate that the uploaded value is genuinely a file object, not an arbitrary value that happens to occupy the same request field.
- Inspecting raw multipart/form-data requests closely (via a proxy tool like Burp) often reveals exploitable assumptions in how a backend processes form fields.
- Perl's handling of special filehandle-like values (such as `ARGV`) can be abused when input validation is missing.