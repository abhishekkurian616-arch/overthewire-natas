# Natas 24 → Level 25

## Level Task
Find the Natas 25 password. The page compares a submitted password string against a censored/expected value.

## My Understanding
The comparison is done with PHP's `strcmp()` function. `strcmp()` expects two strings, but if one of the inputs is instead an array, PHP throws a warning/error and `strcmp()` can return `0` (interpreted as "equal") depending on PHP version behavior. By changing the URL/form parameter from `passwd` to `passwd[]`, the submitted value becomes an array instead of a string, which can trick the comparison into succeeding.

## Solution
`passwd[]=anything`

## Command Breakdown
- `passwd[]=anything` — submitting the parameter with `[]` appended causes PHP to interpret it as an array rather than a plain string; when this array is passed into `strcmp()` alongside the expected string, the type mismatch causes the comparison to behave incorrectly (returning a value treated as a match), bypassing the password check.

## Key Takeaways
- Type-juggling vulnerabilities aren't limited to `==`/`===` — built-in functions like `strcmp()` can also behave unexpectedly when given unexpected input types.
- Always validate that user-supplied parameters are of the expected type before passing them into comparison functions.