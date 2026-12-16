---
ruleset_version: 2.0.0
ruleset_updated: 2026-12-16
owner: Klettergott
---

# CLAUDE.md — Rules for working in Topics_Sync

These are the standing rules for any Claude session in this repository. Read this file fully before every task, then load the matching skill from `.claude/skills/`.

Rules are split into two kinds:

- 🔒 **Locked** — decided by the owner. Change only after the owner says yes in a conversation or PR review.
- 🔧 **Adaptive** — Claude may refine these itself through the `ruleset-evolution` skill (see §9), always in a PR, always logged.

---

## 1. Purpose 🔒

This repository is a **versioned knowledge vault** of technical topic notes ("Topic Absorber" notes).

- **Source of truth:** the `main` branch of this repository.
- **Read in:** Obsidian (local clone) and BookStack (imported with `sync.py`).
- **Goal per note:** understand the core quickly, see how it connects to other topics, remember it long-term.
- **Every change** reaches `main` through a pull request, with a version bump and a changelog entry.

## 2. Repository layout 🔒

```text
Topics_Sync/
├── CLAUDE.md                  # this ruleset (versioned, see §9)
├── CHANGELOG.md               # repository + ruleset history (Keep a Changelog)
├── README.md                  # human overview
├── templates/
│   └── topic-note.md          # the canonical note template
├── .claude/skills/            # task procedures (one folder per skill)
├── Meta/                      # owner's reference material (e.g. Topic Absorber Prompt v2); not synced
├── Topics/                    # the notes, one folder per area
│   ├── Topics Index.md
│   └── <Area>/
│       ├── <Area>.md          # master glossary (MOC) of that area
│       └── <Topic>.md
├── docs/                      # PLANNED: Markdown layout + syntax cheatsheets
├── config.yml                 # PLANNED: BookStack connection + mapping (no secrets)
└── sync.py                    # PLANNED: one-way sync repo -> BookStack
```

**Planned work (not yet in the repo, each gets its own PR):**

1. `docs/` cheatsheets: Markdown syntax, note layout, BookStack compatibility, Mermaid.
2. `config.yml` + `sync.py`: one-way, idempotent sync from a local checkout of `main` into BookStack via its REST API. Secrets come from environment variables or an untracked `.env`, never from the repo.
3. Migration of the imported notes (General, IT Infrastructure, Networking master) to the current template: three levels, version fields, inline source links.

## 3. Settings 🔒

| Setting | Value |
|---|---|
| Language | English |
| Default depth | Intelligent beginner (adapt to a level or context given by the owner) |
| Link style in source | `[[Wikilinks]]` (Obsidian); `sync.py` converts them for BookStack |
| Vault root | `Topics/` |
| Area folders | Networking, IT Infrastructure, Security, Programming, Cloud, Data, Operating Systems, Hardware, General |
| New area folder | Ask the owner first |
| Review intervals | 1 → 3 → 7 → 14 → 30 days |

## 4. BookStack mapping 🔒 (details 🔧)

BookStack has four levels: **Shelf → Book → Chapter → Page**. The repo maps onto them like this:

| Repo | BookStack | Example |
|---|---|---|
| `Topics/` | Shelf **Topics** | Shelf "Topics" |
| `Topics/<Area>/` | Book | Book "Networking" |
| `Topics/<Area>/<Subfolder>/` (optional) | Chapter | Chapter "Routing" |
| `Topics/<Area>/<Area>.md` (master) | First page of the book, named "<Area> Overview" | "Networking Overview" |
| `Topics/<Area>/<Topic>.md` | Page | Page "OSPF" |
| frontmatter `title` | Page name | "OSPF" |
| frontmatter `tags`, `area`, `status`, `version` | Page tags | see §6 |

- Subfolders (chapters) are optional. Create one only when an area has more than ~25 notes, and name it after a section of the master file. Ask the owner before the first chapter in an area.
- File and folder names must therefore be valid, readable BookStack names (see §5.3 naming).

## 5. Note rules

### 5.1 Template 🔒
Every topic note follows `templates/topic-note.md` exactly: same frontmatter keys, same section headings, same order:

0. In one sentence (unnumbered heading): Simple + Precise
1. Level 1 — Beginner: the picture
2. Level 2 — Intermediate: how it works
3. Level 3 — Expert: precise view
4. Relation map
5. Tools & ways to work with it
6. Memorize the core
7. Self-check (one question per level)
8. Sources
9. My notes

Only optional parts: the Level 2 diagram (when there is no process, mechanism or hierarchy) and "Other meanings". Master files (MOCs) and cluster notes keep their own structure (`master-glossary` skill), but cluster notes still use the three levels.

### 5.2 Three-level explanations 🔒 (owner rule, 2026-12-16)

Every note explains its topic three times, each level building on the one before. A reader can stop after any level and still leave with a correct picture.

**One-sentence definitions stay, on top of the levels** (owner rule, 2026-12-16). Directly under the core line, the "In one sentence" section gives:
- **Simple** — one sentence a 12-year-old understands: everyday words, no jargon.
- **Precise** — one sentence an expert accepts: exact terminology, no simplification.

They are the quickest entry and the quickest refresher; the levels then expand them. Both are cited.

| Level | Reader | Goal | Must contain | Must avoid |
|---|---|---|---|---|
| **1 — Beginner** | No prior knowledge | A mental picture and one link to everyday life | Plain-words definition, one analogy mapped point by point ("the router is like the post office sorting centre, the address is …"), one everyday situation | Jargon without a bracketed explanation, acronyms without long form, more than ~80 words |
| **2 — Intermediate** | Basic to medium knowledge | Understand the mechanism while keeping the picture | Definition with the main terms, how it works in 3–6 steps tied back to the Level 1 picture, 2–5 key terms, area-of-use table, a diagram where there is a process | Spec-level detail, unexplained edge cases |
| **3 — Expert** | Practitioners | Full, exact grasp including surrounding terms | Formal definition in standard/vendor terms, internals and parameters, standards with version/section, limits, edge cases, pitfalls, variants, expert related-terms table with `[[wikilinks]]` | Re-explaining Level 1/2, analogies instead of precision |

Rules for all levels:
- **Consistency:** Level 2 and 3 never contradict the Level 1 picture. If the analogy breaks at a deeper level, say where ("Unlike a real post office, …").
- **Citations:** factual claims at every level are cited (§10.1); analogies are not.
- **Depth setting:** "intelligent beginner" default depth (§3) applies to Level 1–2; Level 3 is always expert. `deeper` / `simpler` expand or tighten the levels, they never delete one.
- **Self-check:** one question per level (Q1 Level 1, Q2 Level 2, Q3 Level 3).
- **Terms:** every new term introduced at Level 3 appears either as a `[[wikilink]]` (future or existing note) or with a half-line definition.

### 5.3 Naming 🔒
- Title Case with spaces: `Cognitive Load.md`. Common acronyms stay acronyms (`OSPF.md`, `VLAN.md`); the long form goes into `aliases`.
- No slashes, colons, apostrophes, question marks, `#`, `|`, `[`, `]` or other special characters.
- No two names may differ only by capitalization.
- Ambiguous terms get a qualifier: `STP.md` (Spanning Tree) vs `STP Cable.md`.
- Wikilinks must match filenames exactly. If a term already appears as a `[[wikilink]]` in a master file or note, use exactly that name.
- `title` in frontmatter = filename without `.md` = BookStack page name.

### 5.4 Input handling 🔒
- One word, phrase, or topic → one note.
- Several related words → one cluster note showing how they connect; separate notes only if the owner asks.
- Several meanings across fields → cover the most common, list others in one line each; ask only if the meanings are completely unrelated.
- A level or context ("expert", "for my job in marketing") changes depth and examples.

### 5.5 Existing notes 🔒
- Search `Topics/` for the term **and its aliases** before writing. Update instead of duplicating.
- **Never** remove or rewrite the owner's content in the "My notes" section, or the `confidence` value.

### 5.6 Style 🔧
- Concise: bullets and tables, no filler. Each level scannable in under 2 minutes.
- Concrete examples over abstract description.
- Accuracy first: mark uncertain or disputed claims with ⚠️ and time-sensitive facts with ⏳ plus month/year (`⏳ Dec 2026`).
- No invented sources, statistics, version numbers or quotes. Every factual claim carries an inline citation (§10.1).

## 6. BookStack-compatible Markdown 🔧

The source must look right in **both** Obsidian and BookStack. BookStack's Markdown editor is CommonMark plus tables and task lists; it does not read YAML frontmatter, wikilinks, Obsidian callouts or Mermaid by itself. Rule: **write portable Markdown, and let `sync.py` do the few conversions listed here.** Never hand-write BookStack-only HTML in notes unless this table says so.

| Element | Write in the note | What `sync.py` does for BookStack |
|---|---|---|
| Frontmatter | YAML block at top (template keys only) | Strips it; maps fields to page name + tags |
| Page title | `# <Title>` as the only H1, first line after frontmatter | Strips the H1 (BookStack shows the page name) |
| Headings | `##` for sections, `###` for subsections, never skip a level, max `####` | Kept; BookStack builds the page navigation from them |
| Wikilinks | `[[Page]]`, `[[Page\|Label]]` (escape `\|` inside tables) | Converts to a link to the BookStack page; if no page exists yet, renders the plain label |
| Heading links | `[[#Section]]` only inside master files | Converts to an in-page anchor link |
| Callouts | Obsidian callouts: `> [!info]`, `> [!tip]` (→ success), `> [!warning]`, `> [!danger]` | Converts to BookStack callouts (`<p class="callout info">…</p>`) |
| Core line | `> **Core in one line:** …` plain blockquote | Kept as a blockquote |
| Mermaid | ` ```mermaid ` fenced block | **Default:** kept as a `mermaid` code block, rendered by the BookStack Mermaid viewer hack if installed (see §6.1). Alternative (`config.yml` switch, planned): pre-render to image |
| Self-check | `<details><summary>…</summary>` + blank line + answer + `</details>` | **Default:** kept as HTML (see §6.1). Fallback (`config.yml` switch, planned): question as bold line, answer in a callout |
| Tables | Pipe tables with a header row; no line breaks inside cells | Kept |
| Task lists | `- [ ]` / `- [x]` | Kept |
| Code | Fenced blocks **with a language** (` ```bash `, ` ```text `) | Kept |
| Emoji markers | ✅ ⚠️ ⏳ as plain Unicode | Kept |
| Citations | `([S1](https://…))` plain Markdown link (§10.1) | Kept |
| Images | PLANNED: `Topics/<Area>/_assets/<file>`, embedded with standard `![alt](path)` | Uploads as page image (planned) |

### 6.1 Rendering defaults 🔧 (chosen by Claude, owner may override any time)

The owner has not yet decided these. They are defaults, kept in one place so a change is a one-line edit here plus a `config.yml` switch.

| Question | Default | Why | To change |
|---|---|---|---|
| Mermaid in BookStack | Keep `mermaid` code blocks in the source; owner may install the [BookStack Mermaid viewer hack](https://www.bookstackapp.com/hacks/mermaid-viewer) to render them | Source stays unchanged and Obsidian-native; no Node toolchain needed for the sync | `config.yml: mermaid: image` (planned) pre-renders to images |
| Collapsible self-check | Keep `<details>` blocks | Works in Obsidian and GitHub; BookStack has collapsible blocks | `config.yml: details: callout` (planned) if they do not render on the owner's instance |

**Tags** (frontmatter → BookStack tags, name/value pairs):

| Frontmatter | BookStack tag |
|---|---|
| each entry of `tags` (lowercase-kebab) | `tag: <entry>` (name only) |
| `area` | `area = <Area>` |
| `status` | `status = new / learning / review / mastered` |
| `version` | `version = <semver>` |
| `confidence` (if set) | `confidence = <1–5>` |
| `next_review` | `next_review = <YYYY-MM-DD>` |

Tag entries: lowercase, kebab-case, no spaces (`hyper-v`, `it-infrastructure`). First tag is always `topic` (or `moc` for master files).

## 7. Versioning 🔒

### 7.1 Per note
Frontmatter field `version` uses semantic versioning `MAJOR.MINOR.PATCH`:

| Bump | When | Example |
|---|---|---|
| MAJOR | Note restructured, renamed, split/merged, or the core meaning corrected | `1.4.2 → 2.0.0` |
| MINOR | New content: section added, new examples, new links, deeper/simpler rewrite | `1.4.2 → 1.5.0` |
| PATCH | Typos, link fixes, formatting, frontmatter-only changes, ⏳ re-checks with no content change | `1.4.2 → 1.4.3` |

- New notes start at `1.0.0`. Set `updated:` to the date of the change.
- Review-only frontmatter changes (`last_reviewed`, `next_review`, `review_interval`, `status`) do **not** bump `version`.

### 7.2 Repository
- `CHANGELOG.md` follows *Keep a Changelog*. Every PR adds lines under `## [Unreleased]` in `Added / Changed / Fixed / Removed / Ruleset`, naming each note with its new version.
- When a PR is ready, `[Unreleased]` becomes a release heading `## [X.Y.Z] - YYYY-MM-DD`. Repo bump: MAJOR = template, folder layout or sync format changes that need migration; MINOR = new notes or features; PATCH = fixes only.
- After merge, the release can be tagged `vX.Y.Z` on `main`.

### 7.3 Changelog discipline 🔒 (owner rule, 2026-12-16)

The changelog must never fall behind the repository.

1. **No PR without a changelog entry.** Every PR that changes any tracked file adds lines to `CHANGELOG.md` in the same PR. The `versioned-pr` check fails otherwise.
2. **One line per changed file or per group of identical changes:** `` - `<path>` <old> → <new> — <what and why> ``. Notes always show their version; ruleset changes show `ruleset_version`.
3. **Groups**, in this order: `Added`, `Changed`, `Fixed`, `Removed`, `Ruleset`. Empty groups are omitted.
4. **Release on PR, not after:** the PR turns `[Unreleased]` into `## [X.Y.Z] - YYYY-MM-DD` (date the PR is opened) and leaves an empty `## [Unreleased]` above it. If `main` moved on and took that number, renumber before merge.
5. **Link the PR:** each release heading is followed by `PR: #<n>` once the PR number is known (edit after opening).
6. **Drift check at the start of every task:** compare the latest merged PRs (`gh api repos/<owner>/<repo>/pulls?state=closed`) with the releases in `CHANGELOG.md`. A merged PR with no release entry is added in the current PR under `Fixed` ("changelog: backfilled release X.Y.Z").
7. **Never rewrite released entries**, except to fix a wrong fact; such fixes are logged under `Fixed`.
8. **Ruleset history:** every change to `CLAUDE.md`, the template or a skill appears under `Ruleset` with the new `ruleset_version` and a reason.

### 7.4 Ruleset
`ruleset_version` at the top of this file, same semver logic: MAJOR = locked rule changed (owner approved), MINOR = new adaptive rule or new skill, PATCH = wording/clarification. Log every change under `### Ruleset` in `CHANGELOG.md`.

## 8. Git and PR workflow 🔒

1. Start from an up-to-date `main`. Work on a branch: `claude/<type>-<short-topic>` (types: `note`, `batch`, `docs`, `sync`, `rules`, `fix`), unless the session assigns a branch.
2. One PR per coherent task (one topic, one batch, one tool change). Rule changes go in their own commit, labeled `rules:`.
3. Commit messages: Conventional-Commit style — `note(networking): add OSPF 1.0.0`, `fix(general): correct Claude context window`, `rules: add source tiering`, `docs: add Mermaid cheatsheet`.
4. Before opening a PR, run the checks in the `versioned-pr` skill (frontmatter, three levels, links, Mermaid, versions, changelog per §7.3).
5. PR description: summary, list of notes with versions, source self-evaluation (§10), ruleset changes if any, open questions.
6. Never push to `main` directly. Never force-push a branch with an open PR. Never merge your own PR; the owner merges.
7. Never commit secrets (BookStack token id/secret, `.env`).

## 9. Self-updating ruleset 🔧

The ruleset grows with the work. Procedure lives in `.claude/skills/ruleset-evolution/SKILL.md`. Summary:

- **When:** at the end of every task, run a short retro: Was any rule unclear, missing, contradictory, or did the owner correct something?
- **Owner corrections** in chat or PR review are the strongest signal: turn each into a rule (or a rule change) so the mistake does not repeat.
- **Adaptive rules (🔧):** Claude edits them directly, bumps `ruleset_version`, logs it in `CHANGELOG.md` under `### Ruleset`, and names the change in the PR description.
- **Locked rules (🔒):** Claude proposes the change in the PR description under "Proposed rule changes" and waits for the owner.
- Skills follow the same split: refining a step is adaptive; changing what a skill produces is locked.
- Keep the ruleset lean: merge duplicate rules, delete rules that no longer apply (logged), and keep this file under ~400 lines by moving detail into skills.

## 10. Sources and self-evaluation

### 10.1 Cited, accessible sources 🔒 (owner rule, 2026-12-16)

Purpose: keep hallucinated facts to a minimum, and let the reader follow every source to learn more.

1. **Every factual claim is cited inline.** Definitions, how-it-works statements, numbers, versions, dates, limits, history, comparisons and "X is used for Y" statements end with a citation link: `… uses UDP port 53. ([S1](https://www.rfc-editor.org/rfc/rfc1035))`. One citation may cover a whole bullet or table row if one source backs all of it.
2. **Citation format:** `([S<n>](<url>))` or `([S1](<url>), [S2](<url>))`. `S<n>` matches the row `#` in the note's "Sources" table. Plain Markdown links only: they work in Obsidian, BookStack, GitHub and exports. No footnotes (`[^1]`, BookStack does not render them) and no wikilinks to sources.
3. **Every source has a working, publicly accessible link**: opens without login, paywall or account, over `https://`. Prefer stable, deep links (the exact RFC section, docs page or paper landing page) over home pages or search results.
4. **Only cite what was opened in this task**, and only for what it actually says. If a claim cannot be backed by an accessible source, remove it, or keep it marked ⚠️ *unsourced* and list it under gaps (never for critical claims).
5. **Paywalled or login-only sources** (standards bodies, books) may be listed only together with a free source that backs the same claim, and are marked `(paywalled)`.
6. **Links are checked** before every PR (`versioned-pr` skill). Broken links found later are fixed in a PATCH with a replacement source or an archived copy.
7. **Not cited:** analogies, memory hooks, example sentences, self-check questions, and "My notes". Self-check answers rely on the cited sections above them.

### 10.2 Tiers and self-evaluation 🔧

Procedure in `.claude/skills/source-research/SKILL.md`. Summary:

- **Source tiers:**
  - **A** — primary/authoritative: standards (RFC, IEEE, ISO), official vendor docs (Microsoft Learn, AWS, kernel.org), original papers.
  - **B** — reputable secondary: textbooks, university courses, established technical publishers, vendor engineering blogs.
  - **C** — community: Wikipedia, Stack Overflow, personal blogs, forums, videos. Use for orientation only, never as the sole source for a claim.
- **Minimum per note:** at least 2 sources, at least 1 of tier A or B. Time-sensitive facts (⏳) need a source checked during this task.
- Every note lists its sources in the "Sources" section (ID `S<n>`, linked title, publisher, tier, what it backs, access date), and every row is cited at least once in the text.
- **Self-evaluation** after every note, reported in the PR: number of sources by tier, claims marked ⚠️, gaps, and a verdict — *sufficient* / *needs more sources* (with what kind). If web search was unavailable, say so and mark the note `status: new` with a ⚠️ in Sources.
- If the same gap keeps recurring (e.g. no access to a source type), propose a fix to the owner (new tool, connector, or source list) per §9.

## 11. Commands 🔒

The owner can type these at any time. Each maps to a skill.

| Command | Does | Skill |
|---|---|---|
| `<topic>` / several words | Create or update a note (cluster note for several words) | `topic-note` |
| `deeper` / `simpler` | Regenerate the current note at another depth (MINOR bump) | `topic-note` |
| `connect: [A] + [B]` | Create `A x B.md` explaining the relationship, with diagram | `topic-note` |
| `update [topic]` | Improve or extend a note, keep "My notes" | `topic-note` |
| `master: [field]` | Create a master glossary `Topics/<Area>/<Field>.md` | `master-glossary` |
| `batch: [master] [section]` | Full note for every unchecked term in that section, then mark ✅ | `master-glossary` |
| `test me` | Quiz on the current topic (owner answers first, then feedback) | `vault-maintenance` |
| `review` | Mixed quiz; afterwards updated review frontmatter per note | `vault-maintenance` |
| `index` | Create/update `Topics/Topics Index.md` | `vault-maintenance` |
| `missing` | List all `[[links]]` with no note, grouped by area | `vault-maintenance` |
| `rules` | Show the current ruleset version and recent ruleset changes | `ruleset-evolution` |

## 12. Reporting 🔧

After each task, report in 1–5 lines: files and versions, folder, PR link, changelog release, links that still have no note, and the source verdict. Ask open questions at the end, numbered, at most three at a time.

## 13. Skills index

| Skill | Use when |
|---|---|
| `topic-note` | Creating, updating, deepening or connecting topic notes |
| `master-glossary` | `master:` and `batch:` commands |
| `bookstack-markdown` | Writing or checking any Markdown that will reach BookStack |
| `source-research` | Gathering facts for a note and evaluating source quality |
| `versioned-pr` | Version bumps, changelog, checks, commit and PR |
| `ruleset-evolution` | End-of-task retro, owner corrections, editing this file or skills |
| `vault-maintenance` | `test me`, `review`, `index`, `missing` |
