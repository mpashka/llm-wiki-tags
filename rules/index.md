# Rule files to install

*Languages: **English** · [Русский](index.ru.md) — Parent: [repository index](../index.md)*

Ready-made rule files — the **canonical wording** of the convention: `README.md` describes it,
these files state it as rules. An installing agent copies them into the target repository as
`.claude/rules/llm-wiki-tags/`; the procedure is [`INSTRUCTIONS.md`](../INSTRUCTIONS.md), step 1.

- [`wiki.md`](wiki.md) — always loaded: the `index.md` tree, read before you act, update as you go.
- [`docs-layout.md`](docs-layout.md) — always loaded: the `docs/` tree — external, specification, implementation, testing, requests.
- [`tags.md`](tags.md) — always loaded: tag format, hierarchy, the `docs/tags.md` registry, search commands.
- [`glossary.md`](glossary.md) — always loaded: the `docs/terms.md` glossary — search by meaning before naming, one definition per term, synonyms point to the main term.
- [`code-tags-java.md`](code-tags-java.md) — loaded per language, `paths: ["**/*.java"]`; copy a per-language file only if the repository uses that language.
- [`code-tags-python.md`](code-tags-python.md) — loaded per language, `paths: ["**/*.py"]`.
- [`code-tags-golang.md`](code-tags-golang.md) — loaded per language, `paths: ["**/*.go"]`.
- [`index.ru.md`](index.ru.md) — this index in Russian; every rule file likewise has a `.ru.md` twin, and one language is installed, dropping `.ru` from the file name.
- Related: [`languages/`](../languages/index.md) — the same tag placement in prose, and the pattern for a language with no `code-tags-*.md` file.
