# Topics_Sync

A versioned collection of Markdown topic notes ("Topic Absorber" notes) on technical subjects, readable in **Obsidian** and importable into **BookStack**.

## How it works
1. The owner drops a topic; Claude writes or updates a note in `Topics/<Area>/` following `templates/topic-note.md`.
2. Every change arrives as a pull request with note versions and a `CHANGELOG.md` entry.
3. After merging, the owner pulls `main` and runs `sync.py` (planned) to update BookStack: `Topics` shelf → one book per area → pages per note, with tags from the frontmatter.

## Every note explains its topic three times
1. **Beginner** — a mental picture and an everyday link, no prior knowledge needed.
2. **Intermediate** — how it works, still tied to the picture.
3. **Expert** — the precise view: internals, standards, limits and related terms.

Every factual claim links to a public source listed at the end of the note.

## Layout
| Path | Content |
|---|---|
| `CLAUDE.md` | Rules for Claude (versioned) |
| `.claude/skills/` | Step-by-step procedures Claude follows |
| `templates/topic-note.md` | Note template |
| `CHANGELOG.md` | History of notes, tools and ruleset |
| `Topics/` | Notes, one folder per area |
| `Meta/` | Reference material (original Topic Absorber prompt); not synced |
| `docs/` | Markdown layout + syntax cheatsheets (planned) |
| `config.yml`, `sync.py` | BookStack sync (planned) |

## Commands
See `CLAUDE.md` §11: `<topic>`, `deeper`, `simpler`, `connect: A + B`, `update`, `master:`, `batch:`, `test me`, `review`, `index`, `missing`, `rules`.
