# Tag placement by language

*Languages: **English** · [Русский](index.ru.md) — Parent: [repository index](../index.md)*

Per-language rules for where the `@tag:<slug>` token goes **in code**: in a comment in that
language's syntax, immediately above the package, file, class-equivalent or function it marks —
a language without a page here follows the same idea. These pages are the prose reference, and a
new language is described here first, then condensed into its rule file in [`rules/`](../rules/index.md).

- [`java.md`](java.md) — tags in Java (`//`, `/* */`, Javadoc; `package-info.java`).
- [`python.md`](python.md) — tags in Python (`#` comments and docstrings; `__init__.py`).
- [`golang.md`](golang.md) — tags in Go (`//` doc comments; `doc.go`).
- [`index.ru.md`](index.ru.md) — this index in Russian; every language page has a `.ru.md` twin as well.
- Related: the tag format and the four granularities a tag can mark are in [`README.md`](../README.md); documentation tagging is in [`INSTRUCTIONS.md`](../INSTRUCTIONS.md).
