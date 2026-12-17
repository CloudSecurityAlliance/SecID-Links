# AGENTS.md

Guidance for AI agents and contributors working in this repository.

- **Read [README.md](README.md) first.** It defines the layout, the file formats and the rules.
- **Never hand-edit a list.** Lists are written by generators that read the provider's own source. Fix the generator and run it again.
- **Identifiers and links only.** Each source has `<source>.csv`, `<source>.rules.json`, or both, and nothing else. Never add titles, descriptions, extracted text, or metadata such as dates, statuses or counts.
- **Keep the provider's exact form.** No lowercasing, stripping or reformatting of identifiers.
- **Lists are CSV** (`id,link`, header row, RFC 4180, sorted by `id` in plain code point order, `\n` line endings, final newline, quoting only where required). Every row states its `link`: `rule:<name>` (a named rule in `<source>.rules.json`), a direct `https://` link, or empty, meaning the link has not been found yet. Empty is a gap to fill, never a default.
- **Lists only grow.** Do not remove or mark an identifier the provider has withdrawn, retired or let expire.
- **The layout mirrors SecID's registry** (`<type>/<tld>/<domain>/<source>`). Check the namespace in [SecID](https://github.com/CloudSecurityAlliance/SecID) before adding a source.
- Agent-authored commits end with `AI-Agent: <Name>`; agent PR bodies and comments start with `*Agent: <Name> (SecID governing agent)*`.
- Every change goes issue, then PR, then merge, with an independent review before merging.
