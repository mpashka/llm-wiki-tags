# Файлы правил для установки

*Языки: [English](index.md) · **Русский** — Родитель: [индекс репозитория](../index.md)*

Готовые файлы правил — **каноническая формулировка** соглашения: `README.ru.md` его описывает,
а эти файлы задают его как правила. Агент-установщик копирует их в целевой репозиторий как
`.claude/rules/llm-wiki-tags/`; порядок — [`INSTRUCTIONS.ru.md`](../INSTRUCTIONS.ru.md), шаг 1.

- [`wiki.md`](wiki.md) — грузится всегда: дерево `index.md`, «сначала читай», «обновляй по ходу».
- [`docs-layout.md`](docs-layout.md) — грузится всегда: дерево `docs/` — external, specification, implementation, testing, requests.
- [`tags.md`](tags.md) — грузится всегда: формат тэга, иерархия, реестр `docs/tags.md`, команды поиска.
- [`glossary.md`](glossary.md) — грузится всегда: словарь `docs/terms.md` — поиск по смыслу до того, как назвать, одно определение на термин, синонимы ведут к основному.
- [`code-tags-java.md`](code-tags-java.md) — грузится по языку, `paths: ["**/*.java"]`; файл по языку копируется, только если этот язык в репозитории есть.
- [`code-tags-python.md`](code-tags-python.md) — грузится по языку, `paths: ["**/*.py"]`.
- [`code-tags-golang.md`](code-tags-golang.md) — грузится по языку, `paths: ["**/*.go"]`.
- [`index.ru.md`](index.ru.md) — этот индекс по-русски; у каждого файла правил так же есть близнец `.ru.md`, и ставится один язык, с удалением `.ru` из имени файла.
- Рядом: [`languages/`](../languages/index.ru.md) — та же простановка тэгов прозой и образец для языка, у которого файла `code-tags-*.md` нет.
