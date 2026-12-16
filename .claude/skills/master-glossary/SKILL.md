---
name: master-glossary
description: Create or extend a master glossary (map of content) for an area, or batch-write notes for every unchecked term in one of its sections. Use for the master and batch commands.
---

# Master glossary and batch

Read `CLAUDE.md` first. Master files are the "Overview" page of a BookStack book (CLAUDE.md §4).

## `master: [field]`
1. File: `Topics/<Area>/<Field>.md` (usually `<Field>` = `<Area>`). Check it does not exist; if it does, extend instead.
2. Frontmatter: template keys, `tags: [moc, <field>, glossary]`, `version: 1.0.0`.
3. Body, in this order:
   - `# <Field>`, core line, one paragraph explaining this is a map of content.
   - **Naming conventions** used in the file (copy CLAUDE.md §5.3 essentials, plus field-specific ones).
   - **Table of contents** with `[[#<n>. Section]]` links.
   - **Overall mindmap** (≤ ~12 first-level nodes).
   - One `##` section per subfield: a short mindmap, then a bullet list `- [[Term]] — one-line explanation`. Mark existing notes with ✅ and time-sensitive lines with ⏳.
   - Final section "Existing notes linked here".
4. Every `[[Term]]` must already follow the naming rules, because it becomes a filename later.
5. Large masters (> ~150 KB) are fine in Obsidian but slow in BookStack: ⚠️ tell the owner and suggest splitting by chapter (CLAUDE.md §4).

## `batch: [master] [section]`
1. List unchecked `[[links]]` in that section (no ✅, no existing file).
2. Tell the owner the count. If more than 10, ask whether to split across several PRs (default: ≤ 10 notes per PR).
3. For each term run `topic-note` steps 4–8.
4. Mark each written term ✅ in the master; bump the master's PATCH version once per batch.
5. One PR per batch: `claude/batch-<area>-<section-slug>`, commit per note is optional, changelog lists every note with version.
6. PR description includes a source self-evaluation table: one row per note (sources A/B/C, ⚠️ count, verdict).
