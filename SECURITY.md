# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use **GitHub private vulnerability reporting** on the affected repository (Security tab → "Report a vulnerability"),
for example [BotLens](https://github.com/botlens/botlens/security/advisories/new).

We aim to acknowledge reports within 3 days and to fix confirmed issues as quickly as possible.

## What counts

- A way into the dashboard without the password, or around its login lockout.
- A web page that can read the dashboard or change projects from another site (CSRF, DNS rebinding).
- Log lines, project names or SSH addresses that make BotLens run commands, on your computer or on a server.
- A report or the database exposing IP addresses or other data BotLens says it doesn't keep.
- Input that makes BotLens hang or use excessive memory.

See the [BotLens security notes](https://github.com/botlens/botlens/blob/main/SECURITY.md) for what BotLens does and doesn't promise.
