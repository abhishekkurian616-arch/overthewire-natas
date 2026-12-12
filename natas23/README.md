# Natas 23 → Level 24

## Level Task
Enter a password that satisfies specific criteria to reveal the Natas 24 password: it must contain `iloveyou` somewhere, and represent a number greater than 10.

## My Understanding
This exploits PHP's loose/implicit type coercion rules. When PHP compares a string to a number, it tries to interpret the leading numeric portion of the string as a number for the comparison, largely ignoring the rest of the string. This means a string like `iloveyou10a` (or similar) can simultaneously contain the required substring and still be coerced into a number greater than 10 for the numeric check.

## Solution
`iloveyou11`

## Command Breakdown
- `iloveyou11` — submitted as the password value in the form; it contains the literal substring `iloveyou`, and when PHP applies implicit type coercion for the numeric comparison, the leading digits (`11`) are extracted and compared as a number greater than 10, satisfying both checks simultaneously.

## Key Takeaways
- PHP's loose comparison (`==`) and type coercion between strings and numbers can produce unexpected, exploitable results.
- Always use strict comparisons (`===`) and explicit type checks when validating user input in PHP.