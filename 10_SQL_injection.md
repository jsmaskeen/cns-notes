\clearpage
# SQL/Code Injection

## Attack

Suppose a web server runs:

`eval('2+3');`

Here, `2+3` is user input and is unsanitized.

The attacker can pass input like: `2+3'); os.system('rm -rf /') #`

The server may effectively evaluate: `eval('2+3'); os.system('rm -rf /');`

If this is interpreted as code, arbitrary command execution can happen.

SQL injection example:

Original query:

> SELECT username FROM users WHERE username = '`alice`' AND password = '`password123`'

If the query returns `> 0` rows, login is successful.

Attacker username input: `alice' OR 1=1 --`

Injected query:

> SELECT username FROM users WHERE username = '`alice' OR 1=1 --`' AND password = '`garbage`

## Defense

- Escape potentially harmful input.
- Escape carefully so attacker cannot escape the escape.
- But escaping alone is fragile if SQL is still built from raw string concatenation.
- Use parameterized SQL.

### Parameterized SQL

- SQL interpreter parses/compiles query template first.
- User input is then bound as data.
- So bound input is not treated as SQL code.
- This prevents SQL injection for bound parameters.

- Biggest issue with parameterized SQL is compatibility/portability across database engines and drivers.
- SQL is a generic language, but parameter binding APIs and behavior can differ across DB engines.
- So migration between engines may still require query/driver changes.

