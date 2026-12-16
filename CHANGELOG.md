# Changelog

All notable changes to this repository are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions: [Semantic Versioning](https://semver.org/).
Note versions live in each note's frontmatter; the ruleset version lives in `CLAUDE.md`. See `CLAUDE.md` §7.

## [Unreleased]

## [0.2.0] - 2026-12-16

### Added
- Imported existing notes unchanged (byte-for-byte, pre-repo template, no `version` field yet): 15 notes in `Topics/General/`, 21 notes in `Topics/IT Infrastructure/`, master `Topics/Networking/Networking.md`.
- `Meta/Topic Absorber Prompt v2.md` — the original prompt the notes were written with.

## [0.1.0] - 2026-12-16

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
