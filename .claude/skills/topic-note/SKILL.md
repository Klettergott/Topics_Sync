---
name: topic-note
description: Create, update, deepen, simplify or connect a topic note in Topics/. Use when the owner drops a term, topic or several related words, or types deeper, simpler, connect, or update.
---

# Topic note

Read `CLAUDE.md` first. This skill produces or changes notes in `Topics/<Area>/`, following `templates/topic-note.md`.

## Inputs
- One term / phrase → one note.
- Several related words → one cluster note (name it after the umbrella concept, e.g. `Routing Protocols.md`) unless the owner asks for separate notes.
- `deeper` / `simpler` → the note discussed last.
- `connect: [A] + [B]` → `A x B.md` in the area of A (ask if A and B are in different areas and it is unclear).
- `update [topic]` → existing note.

## Steps

1. **Find existing notes.** `grep -ril` the term and likely aliases in `Topics/` (filenames, `title`, `aliases`). If found, switch to *update mode*.
2. **Reuse exact names.** `grep -rn "\[\[<term>"` in `Topics/`. If a master file or note links it, the filename is exactly that link text.
3. **Pick the area** from CLAUDE.md §3. Ask before creating a new area.
4. **Research** with the `source-research` skill. Collect at least 2 accessible sources (≥1 tier A/B) before writing claims, and cite each claim inline as you write it.
5. **Write** from `templates/topic-note.md`:
   - Fill every placeholder; delete section 5 if there is no process/mechanism.
   - Section 4 always has a diagram (`mindmap` by default, `graph LR` when edges need labels).
   - Follow the `bookstack-markdown` skill for every element.
   - New note: `version: 1.0.0`, `created` = `updated` = `last_reviewed` = today, `next_review` = tomorrow, `review_interval: 1`, `status: new`, `confidence:` empty.
6. **Update mode:**
   - Keep "My notes" (section 10) and `confidence` byte-for-byte.
   - Keep review fields unless the task is a review.
   - Bump `version` per CLAUDE.md §7.1 and set `updated`.
   - Add citations to any uncited factual claims you touch; a note migrated from the old template gets citations for all its claims (MINOR bump).
   - If the old note uses the pre-repo template (no `version`, no Sources section), migrate it: add the missing keys and section, renumber "My notes" to 10, start at `1.0.0` if it had no version, and say "migrated" in the changelog.
7. **Sync master file.** If `Topics/<Area>/<Area>.md` (or another master) lists the term, mark it ✅ there (PATCH bump on the master).
8. **Verify** with the checklist in `bookstack-markdown` (frontmatter, headings, links, Mermaid, tables, details).
9. **Hand over** to `versioned-pr` (changelog, commit, PR), then `ruleset-evolution` (retro).
10. **Report** per CLAUDE.md §12.

## Quality bar
- Core line ≤ 15 words. Simple definition a 12-year-old understands.
- Examples concrete (real commands, real products, real numbers with sources).
- Every factual claim cited inline with a public link (CLAUDE.md §10.1); no citation, no claim.
- Every claim that might be outdated: ⏳ with month/year. Every disputed claim: ⚠️.
- Diagrams ≤ ~12 nodes.
