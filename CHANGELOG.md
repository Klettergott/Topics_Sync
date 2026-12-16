# Changelog

All notable changes to this repository are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions: [Semantic Versioning](https://semver.org/).
Note versions live in each note's frontmatter; the ruleset version lives in `CLAUDE.md`. See `CLAUDE.md` §7.

## [Unreleased]

## [1.1.0] - 2026-12-16
PR: #4

Migration of the General area to template 2.0. IT Infrastructure and the Networking master follow in the next PR.

### Changed
- `Topics/General/AI Agent.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Chain of Thought.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Claude.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Context Engineering.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Context Window.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Few-Shot Prompting.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Fine-Tuning.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Hallucination.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Large Language Model.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Prompt Caching.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Prompt Chaining.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Prompt Engineering.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Prompt Injection.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Retrieval-Augmented Generation.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)
- `Topics/General/Tokenization.md` — → 1.0.0 — migrated to template 2.0 (one-sentence definitions, three levels, inline source links, Sources table)

### Fixed
- `Topics/General/Prompt Engineering.md` 1.0.0 — role-prompting tip corrected: Anthropic's docs say a single role sentence makes a difference (old note said roles add little).
- `Topics/General/Claude.md` 1.0.0 — removed milestones and claims that could not be verified (Claude 2 date, constitution date, Mythos Preview, "sampling parameters no longer accepted"); Fable/Mythos "same model" claim marked ⚠️.

## [1.0.0] - 2026-12-16
PR: #3

Major release: the note template changes, so existing notes need migration (planned as the next PR).

### Changed
- `templates/topic-note.md` — template 2.0: "In one sentence" section keeps the Simple (age 12) and Precise (expert) one-sentence definitions on top; three explanation levels (Beginner picture, Intermediate mechanism, Expert precise view) replace "Definition", "In a sentence", "Area of involvement" and "How it works"; self-check gets one question per level; sections renumbered 1–9 ("My notes" is 9 again).
- `README.md` — layout updated (`Topics/` and `Meta/` now exist; levels explained).

### Fixed
- `CHANGELOG.md` — added `PR: #n` lines to releases 0.1.0 and 0.2.0 (new rule §7.3.5).

### Ruleset
- 1.0.0 → 2.0.0 — new locked rule §5.2 "Three-level explanations" plus the one-sentence Simple/Precise definitions on top (owner requests); §5.1 lists the new section order; naming/input/existing/style rules renumbered to §5.3–§5.6.
- 2.0.0 — new locked rule §7.3 "Changelog discipline" (owner request): no PR without a changelog entry, one line per file, release on PR, `PR: #n` link, drift check at the start of every task, released entries are not rewritten.
- 2.0.0 — new §6.1 "Rendering defaults": Mermaid stays as code blocks (viewer hack optional), `<details>` kept; both switchable later in `config.yml`.
- 2.0.0 — skills updated: `topic-note` (three levels, v2 → 2.0 migration map), `versioned-pr` (drift check, changelog check, PR link), `bookstack-markdown` (level checklist), `vault-maintenance` (quiz climbs the levels), section references fixed in `master-glossary`.
- 2.0.0 — §2 layout: `Meta/` added, `Topics/` no longer planned.

## [0.2.0] - 2026-12-16
PR: #2

### Added
- Imported existing notes unchanged (byte-for-byte, pre-repo template, no `version` field yet): 15 notes in `Topics/General/`, 21 notes in `Topics/IT Infrastructure/`, master `Topics/Networking/Networking.md`.
- `Meta/Topic Absorber Prompt v2.md` — the original prompt the notes were written with.

## [0.1.0] - 2026-12-16
PR: #1

### Added
- `CLAUDE.md` — ruleset for Claude in this repo (purpose, layout, BookStack mapping, note rules, BookStack-compatible Markdown, versioning, PR workflow, self-updating ruleset, source tiers and self-evaluation, commands).
- `templates/topic-note.md` — note template based on Topic Absorber v2, with new `version` and `updated` fields and a new "9. Sources" section ("My notes" moves to 10).
- Skills in `.claude/skills/`: `topic-note`, `master-glossary`, `bookstack-markdown`, `source-research`, `versioned-pr`, `ruleset-evolution`, `vault-maintenance`.
- `CHANGELOG.md` (this file).

- Locked rule §10.1 (owner request): every factual claim is cited inline with `([S<n>](url))` to a publicly accessible source; Sources table with IDs, publisher and "Read further"; link check before every PR.

### Changed
- `README.md` — describes the repo, workflow and planned work.

### Ruleset
- 1.0.0 — initial ruleset, including owner rule §10.1 on cited, accessible sources (added before first release).
