# Natas 32 → Level 33

## Level Task
Find the Natas 33 password. Unlike previous levels, the password isn't readable directly from a file — instead, there's an executable file somewhere in the web root that needs to be located and run.

## My Understanding
This level is similar in spirit to the previous ones (exploiting the same kind of upload/path manipulation), but the actual goal/payoff differs: instead of reading a password file directly, we need to find and execute a specific program that, when run, outputs the password.

## Solution
No fixed terminal command from the client side — using the established exploitation technique (via Burp Suite) to browse the server filesystem, the following shell commands were effectively run server-side:
```bash
ls
ls -l
./getpassword
```

## Command Breakdown
- `ls` — lists files in the current directory to discover what's present.
- `ls -l` — lists files with detailed permissions, used to identify which file has the executable bit set.
- `./getpassword` — runs the discovered executable file directly, which outputs the Natas 33 password.

## Key Takeaways
- Finding and running an unexpected executable on a compromised/accessible filesystem is a natural next step once arbitrary command execution is established.
- Checking file permissions (`ls -l`) is an easy way to spot executables that stand out from regular data files.
- Burp Suite remains a convenient tool for repeatedly issuing arbitrary commands once an RCE primitive is confirmed.