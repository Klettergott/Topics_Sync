---
name: vault-maintenance
description: Quizzes and vault-wide upkeep. Use for the test me, review, index and missing commands.
---

# Vault maintenance

Read `CLAUDE.md` first.

## `test me`
1. Use the note discussed last (ask if unclear).
2. Ask 3–5 questions, one at a time, climbing the levels: start at Level 1, move to Level 2 and 3 only after a good answer. Do not show answers first.
3. After each answer: correct / partly / wrong, plus a 1–2 line explanation pointing to the note section. End by naming the highest level the owner handled well.
4. No file changes.

## `review`
1. Scope: all notes, or the area the owner names. Prefer notes with `next_review` ≤ today.
2. Mixed quiz, 1–2 questions per note, owner answers first.
3. Score each note: good / shaky / failed.
4. Update frontmatter (no `version` bump):
   - good → `review_interval` to the next step (1 → 3 → 7 → 14 → 30, stays 30), `status: review` (or `mastered` after a good at 30).
   - shaky → keep the interval, `status: learning`.
   - failed → interval back to 1, `status: learning`.
   - `last_reviewed` = today, `next_review` = today + interval.
5. Commit via `versioned-pr` as `chore(review): <date> <area>` (repo PATCH bump). Never touch `confidence`; that is the owner's.

## `index`
1. Create/update `Topics/Topics Index.md` (frontmatter `tags: [moc, index]`).
2. Table: Note (wikilink) | Area | Core line | Status | Version | Next review — sorted by area, then title.
3. One `mindmap` of areas → master files → up to ~3 key notes each (≤ ~12 nodes; split per area if larger).
4. PATCH or MINOR bump on the index, via `versioned-pr`.

## `missing`
1. Collect every `[[link]]` in `Topics/` (strip `|label` and `#heading`).
2. Subtract existing filenames.
3. Group by the area of the file that links it; sort by how many files link it (most first).
4. Reply as a list; no file changes unless the owner asks to save it.
