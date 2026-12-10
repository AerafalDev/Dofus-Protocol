# Contributing

Thanks for helping. This repository holds generated files: a pull request is read, and the change it proposes goes
into the generator, which then rewrites every build's files. So a contribution is mostly evidence; the maintainers
fold it in.

## What helps

- **A name** for a placeholder (`field_7`, `Unnamed_ldt`, `RESULT_VALUE_3`, `oneof_0`), or a better name for one
  that is wrong.
- **A structural error**: a wrong type, a missing field, a message that does not decode the bytes it should.
- **A type URL** that `type-urls.json` misses or maps wrongly.

## How to propose a name

Open an issue with the **Name proposal** template, or a pull request that edits the `.proto` of the newest build. Give:

1. The build and the full name of the item (`3.8.2.5`, `GameMessage.field_7`).
2. The name you propose, following the conventions below.
3. Why: what the value is in the game. The strongest evidence is what the client shows or does with it (a label, a
   screen, a rule), a value the server sends in a known situation, or the same item named in an older build.

A guess is welcome too, marked as one; it stays open until someone confirms it.

## Conventions

- Files: `lower_snake_case.proto`, one per area of the game.
- Messages and enums: `PascalCase`. Client-to-server messages end in `Request`, server answers to a request in
  `Response`, unrequested server messages in `Event`, as the existing names do.
- Fields and oneofs: `lower_snake_case`; repeated fields in the plural; ids end in `_id`.
- Enum values: `UPPER_SNAKE_CASE`, prefixed by the enum's name (`GAME_TYPE_EPIC`).
- Never change a field number, a type or a type URL to make a name fit: those come from the client.

## What is not accepted

- Ankama's files: client binaries, assets, decompiled code.
- Anything taken from a real account: captures with tickets, tokens, account or character data.

## Conduct

Everyone follows the [code of conduct](CODE_OF_CONDUCT.md). Leaked private data and security issues are reported
privately, as [SECURITY.md](SECURITY.md) explains, never in a public issue.

## License

By contributing, you agree that your contribution is published under the [MIT License](LICENSE).
