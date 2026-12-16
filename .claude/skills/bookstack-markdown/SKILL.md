---
name: bookstack-markdown
description: Rules and a pre-commit checklist for Markdown that must render in both Obsidian and BookStack. Use whenever writing or checking a note, master file, cheatsheet or other Markdown in this repo.
---

# BookStack-compatible Markdown

The conversion table lives in `CLAUDE.md` §6. This skill is the working checklist.

## Facts this skill relies on (re-check ⏳ when BookStack updates)
- BookStack's Markdown editor is CommonMark plus tables and task lists. ⏳ Dec 2026 — <https://www.bookstackapp.com/docs/user/markdown-editor>
- Defaults for Mermaid and `<details>` are in CLAUDE.md §6.1.
- BookStack does not render Mermaid natively; a community "Mermaid viewer" hack renders ` ```mermaid ` blocks on page view, not in exports. ⏳ Dec 2026 — <https://www.bookstackapp.com/hacks/mermaid-viewer>
- BookStack has callouts (`info`, `success`, `warning`, `danger`) stored as `<p class="callout …">`.
- ⚠️ Unverified: `<details>/<summary>` in Markdown-editor pages survive BookStack's HTML handling. Verify on the owner's instance before relying on it; fallback is a "Self-check" list with answers in a `> [!tip]` callout below each question.

## Writing rules
1. **Frontmatter**: only template keys, valid YAML, lists in `[a, b]` form, wikilinks in quotes (`"[[X]]"`).
2. **One H1** = title, directly after frontmatter. Sections `##`, subsections `###`, nothing deeper than `####`, no skipped levels.
3. **Blank line** before and after every heading, list, table, code block, callout and `<details>` block. Inside `<details>`: blank line after `</summary>`, so Markdown in the answer renders.
4. **Citations**: `([S1](https://…))` after every factual claim (CLAUDE.md §10.1); plain Markdown links, no footnotes.
5. **Links**: `[[Exact Filename]]` or `[[Exact Filename|Label]]`; inside table cells write `[[Exact Filename\|Label]]`. External links as `[text](https://…)`, never bare URLs in prose.
6. **Callouts**: Obsidian syntax only (`> [!info]`, `> [!tip]`, `> [!warning]`, `> [!danger]`), one paragraph each, no nesting.
7. **Tables**: header row + separator, same column count per row, no multi-line cells, no `|` except escaped.
8. **Code**: always fenced with a language; inline code for commands, filenames, keys.
9. **Mermaid**: follow the Diagram rules below.
10. **No raw HTML** except `<details>`, `<summary>`. No inline styles, no scripts, no iframes.
11. **Characters**: Unicode emoji ✅ ⚠️ ⏳ allowed; no smart-quote filenames; UTF-8, LF line endings, file ends with one newline.

## Diagram rules
- Relation overview → `mindmap` (default for section 4); `graph LR` when edges need labels.
- Process / cause→effect → `flowchart TD`. Hierarchy → `mindmap` or `graph TD`. Time → `timeline`. Compare 2–4 items → Markdown table.
- Label edges: `-->|requires|`, `-->|opposite of|`, `-->|leads to|`.
- Max ~12 nodes; split if larger.
- In `graph`/`flowchart`: quote all labels `A["Working memory (short-term)"]`; highlight the centre `style A fill:#f9d77e,stroke:#333`.
- In `mindmap`: root as `root(("Topic"))`; no parentheses/brackets in plain labels, or wrap in quotes.
- Validate before committing: `npx -y @mermaid-js/mermaid-cli -i <file> -o /tmp/out.svg` per diagram when available; otherwise re-read the syntax against these rules and say "not machine-validated" in the PR.

## Pre-commit checklist (run per changed file)
- [ ] Frontmatter parses (`python3 -c "import yaml,sys; …"` or equivalent) and has every template key.
- [ ] `title` == filename without `.md` == H1 text.
- [ ] Filename passes the naming rules (CLAUDE.md §5.3).
- [ ] Every `[[link]]` resolves to a file in `Topics/` or is an intended future note (list the unresolved ones in the PR).
- [ ] Mermaid blocks validated.
- [ ] Tables have consistent column counts.
- [ ] `<details>` blocks are closed and have the blank line.
- [ ] Every factual claim has an inline `([S<n>](url))` citation; every Sources row is cited; citation URLs match the table.
- [ ] Every source link returns a page without login or paywall (see `versioned-pr` link check).
- [ ] "In one sentence" (Simple + Precise) and sections 1–9 present in template order; Level 1, 2 and 3 each filled (CLAUDE.md §5.2); three self-check questions.
- [ ] Sources section present with tiers and "Read further" (notes only).
