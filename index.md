# llm-wiki-tags index

Agent-facing index of this repository: llm-wiki-tags is the same **llm-wiki** by Andrej Karpathy,
plus **tags**. The repo ships the convention and does not apply it to itself — why that is, and the
rules for editing here, are in [`AGENTS.md`](AGENTS.md).

- [`README.md`](README.md) — what llm-wiki-tags is: the tag format, search commands, the `index.md` rules, the docs layout; a human starts here.
- [`README.ru.md`](README.ru.md) — the same description in Russian.
- [`INSTRUCTIONS.md`](INSTRUCTIONS.md) — the install procedure; the page an agent asked to "install <url>" is pointed at.
- [`INSTRUCTIONS.ru.md`](INSTRUCTIONS.ru.md) — the same procedure in Russian ("поставь <url>").
- [`AGENTS.md`](AGENTS.md) — for an agent editing this repository: what each file is for, what has to stay mirrored, what not to dogfood.
- [`CLAUDE.md`](CLAUDE.md) — Claude Code's entry point; it only points at `AGENTS.md`.
- [`RELEASE-NOTES.md`](RELEASE-NOTES.md) — what changed in each version of the convention.
- [`RELEASE-NOTES.ru.md`](RELEASE-NOTES.ru.md) — the same in Russian.
- [`LICENSE`](LICENSE) — public-domain dedication (The Unlicense).
- [`rules/`](rules/index.md) — the rule files an installing agent copies into a target repository as `.claude/rules/llm-wiki-tags/`; the canonical wording of the convention.
- [`languages/`](languages/index.md) — per-language rules for placing `@tag:` tokens in code (Java, Python, Go), in prose.
