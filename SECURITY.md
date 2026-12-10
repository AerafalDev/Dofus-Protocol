# Security policy

This repository holds protocol definitions, not a program: it has no service to attack and no release to install. A
security issue here is rare, but it can happen, and it is handled privately.

## What to report privately

- **Leaked private data.** A file, an example, an issue or a commit that contains a login ticket, a token, a key, a
  password, a network capture, or anything that identifies a real account or player.
- **A definition that endangers its users.** A message, a field or a type URL described in a way that would make a
  program built on it send credentials or account data where it should not, or trust what it should not.
- **The repository itself.** A workflow, a template or a setting that lets someone other than the maintainer change
  the published files.

## How to report

**Do not report it in a public issue, pull request or comment.**

Report it through GitHub: on the repository's [Security](https://github.com/AerafalDev/Dofus-Protocol/security) tab,
choose *Report a vulnerability*. Only the maintainer sees the report, and you can discuss the fix there. Say what the
issue is, where it is (file, commit or link), and whether you want to be credited, and under which name.

Never attach a real capture or ticket to the report: describe its structure instead.

## Out of scope

- **Ankama's game, client, servers and protections.** Report those to Ankama, not here.
- **Wrong names or structures** that endanger nobody: open a public issue (see [CONTRIBUTING.md](CONTRIBUTING.md)).
- **What a program built on these definitions does.** Report it to that program's authors.

## What happens next

The repository is maintained by one person in their free time. You can expect an acknowledgment within a week, the
leaked data removed (from the history too, when it is private data) or the definition fixed, and the credit you asked
for.
