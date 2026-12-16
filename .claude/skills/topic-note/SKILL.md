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
   - Write "In one sentence" (Simple for a 12-year-old, Precise for an expert) first, then the three levels in order (CLAUDE.md §5.2): Level 1 first, then check that Level 2 and 3 extend its picture without contradicting it.
   - Fill every placeholder; delete the Level 2 diagram line only if there is no process, mechanism or hierarchy.
   - Section 4 always has a diagram (`mindmap` by default, `graph LR` when edges need labels).
   - Follow the `bookstack-markdown` skill for every element.
   - New note: `version: 1.0.0`, `created` = `updated` = `last_reviewed` = today, `next_review` = tomorrow, `review_interval: 1`, `status: new`, `confidence:` empty.
6. **Update mode:**
   - Keep "My notes" (section 9) and `confidence` byte-for-byte.
   - Keep review fields unless the task is a review.
   - Bump `version` per CLAUDE.md §7.1 and set `updated`.
   - Add citations to any uncited factual claims you touch; a note migrated from the old template gets citations for all its claims (MINOR bump).
   - If the note uses an older template, migrate it (next section).

## Migrating a note to the current template
Old v2 sections map like this:

| v2 section | Goes to |
|---|---|
| 1. Definition — Simple | "In one sentence" — Simple (kept as is unless a source contradicts it) |
| 1. Definition — Precise | "In one sentence" — Precise (kept as is unless a source contradicts it) |
| 1. Definition — Other meanings | Level 3 "Other meanings" |
| 2. In a sentence — Everyday / Professional | Level 1 / Level 2 sentences |
| 3. Area of involvement | Level 2 table |
| 4. Relation map | 4. Relation map (unchanged) |
| 5. How it works | Level 2 "How it works" + diagram; technical detail moves to Level 3 |
| 6. Tools — Mental model / analogy | Level 1 "Picture it" |
| 6. Tools — rest | 5. Tools & ways to work with it |
| 7. Memorize the core | 6. Memorize the core |
| 8. Self-check | 7. Self-check (keep Q1/Q2, label by level, add Q3 for Level 3) |
| 9. My notes | 9. My notes, byte-for-byte |

Steps: map existing content, fill the missing parts (Level 1 everyday situation, all of Level 3, Q3, Sources), research and cite every factual claim (old content included; correct anything the sources contradict and log it), add `version: 1.0.0` and `updated`, keep `created` and all review fields. Changelog line: `` `<path>` — → 1.0.0 — migrated to template 2.0 (three levels, sources) ``.
7. **Sync master file.** If `Topics/<Area>/<Area>.md` (or another master) lists the term, mark it ✅ there (PATCH bump on the master).
8. **Verify** with the checklist in `bookstack-markdown` (frontmatter, headings, links, Mermaid, tables, details).
9. **Hand over** to `versioned-pr` (changelog, commit, PR), then `ruleset-evolution` (retro).
10. **Report** per CLAUDE.md §12.

## Quality bar
- Core line ≤ 15 words. Simple sentence: no jargon. Precise sentence: no simplification. Level 1 understandable by a 12-year-old; Level 3 satisfies a practitioner.
- Examples concrete (real commands, real products, real numbers with sources).
- Every factual claim cited inline with a public link (CLAUDE.md §10.1); no citation, no claim.
- Every claim that might be outdated: ⏳ with month/year. Every disputed claim: ⚠️.
- Diagrams ≤ ~12 nodes.
