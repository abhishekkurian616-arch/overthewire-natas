# Natas 14 → Level 15

## Level Task
Log in through a username/password form to reveal the Natas 15 password.

## My Understanding
This is a classic SQL injection scenario — the login form likely builds a SQL query by directly concatenating the submitted username into a query string. Supplying a payload that always evaluates to true can bypass the password check entirely.

## Solution
`" OR 1=1 --`

## Command Breakdown
- `"` — closes the quoted string the application wrapped around the username value in its SQL query.
- `OR 1=1` — a condition that is always true, making the overall `WHERE` clause match every row regardless of the actual credentials.
- `-- ` — SQL comment syntax that comments out the rest of the original query (such as the password check), preventing a syntax error.

## Key Takeaways
- Never build SQL queries via direct string concatenation of user input — use parameterized queries/prepared statements instead.
- `' OR 1=1 --` is one of the most fundamental SQL injection payloads and a good first thing to try against login forms.