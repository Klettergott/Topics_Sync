---
name: versioned-pr
description: Bump note and repo versions, update CHANGELOG.md, run checks, commit and open a pull request. Use at the end of every task that changes files in this repo.
---

# Versioned PR

Read `CLAUDE.md` §7 and §8 first.

## 1. Branch
- `git fetch origin main` and branch from it: `claude/<type>-<short-topic>` (or the branch the session assigns).
- One coherent task per branch.
- **Changelog drift check** (CLAUDE.md §7.3 rule 6): list recently merged PRs and confirm each has a release in `CHANGELOG.md`; backfill any gap in this PR.
  ```bash
  gh api 'repos/<owner>/<repo>/pulls?state=closed&per_page=20' --jq '.[] | select(.merged_at) | "#\(.number) \(.title)"'
  grep -n '^## \[\|^PR: #' CHANGELOG.md
  ```

## 2. Versions
For each changed note:
- Decide MAJOR / MINOR / PATCH per CLAUDE.md §7.1; set `version` and `updated`.
- Review-only changes do not bump.
For the ruleset: bump `ruleset_version` per §7.4 if `CLAUDE.md` or a skill changed.

## 3. Changelog
Under `## [Unreleased]` in `CHANGELOG.md`, add one line per change in the right group:

```markdown
### Added
- `Topics/Networking/OSPF.md` 1.0.0 — new note.
### Changed
- `Topics/Networking/Networking.md` 1.0.0 → 1.0.1 — marked OSPF ✅.
### Ruleset
- 1.0.0 → 1.1.0 — added source list for Security (§10).
```

Then turn `[Unreleased]` into `## [X.Y.Z] - YYYY-MM-DD` (repo bump per §7.2). Follow every rule in CLAUDE.md §7.3 (changelog discipline) and leave a fresh empty `## [Unreleased]` above it.

## 4. Checks (all must pass, or the PR says which failed and why)
- `CHANGELOG.md` changed in this PR (`git diff --name-only origin/main | grep -q CHANGELOG.md`), with a release heading and one line per changed file.
- `bookstack-markdown` pre-commit checklist for every changed `.md` under `Topics/`.
- **Link check (CLAUDE.md §10.1):** extract every `https://` link from changed notes and request each one, e.g.
  ```bash
  grep -ohE 'https://[^) ]+' <changed files> | sort -u | while read u; do
    printf '%s %s\n' "$(curl -s -o /dev/null -L -w '%{http_code}' "$u")" "$u"; done
  ```
  Every link must return 200 (or a redirect to 200). If this environment's network blocks a host, open it with a web-fetch tool instead and note "checked via fetch". Replace or remove any dead or login-only link before opening the PR, and report the count as "Links OK n/n".
- No file outside the task scope changed (`git diff --stat`).
- No secrets: `git diff | grep -iE "token|secret|password"` reviewed.
- Once `sync.py` exists (planned): `python sync.py --dry-run` against the branch shows the expected pages/tags.

## 5. Commit
- Conventional style: `note(<area>): add <Topic> 1.0.0`, `fix(<area>): …`, `docs: …`, `sync: …`, `rules: …`, `chore: release X.Y.Z`.
- Rule/skill changes in a separate `rules:` commit.
- End each message with the session's attribution lines if the environment requires them.

## 6. Pull request
- Push with `git push -u origin <branch>`; open the PR against `main` with `gh api repos/<owner>/<repo>/pulls`.
- Title: same style as the main commit.
- Body sections:
  1. **Summary** — 1–3 lines.
  2. **Files and versions** — table: file, old → new version, change type.
  3. **Source self-evaluation** — table from `source-research` §6.
  4. **Unresolved links** — `[[links]]` without notes.
  5. **Ruleset changes** — applied (adaptive) and proposed (locked).
  6. **Open questions** — numbered, at most three.
- After the PR number is known, add `PR: #<n>` under the release heading and push.
- Add the owner as assignee and reviewer (best effort). Never merge it yourself.

## 7. After merge
- Optional: tag `vX.Y.Z` on `main` when the owner asks.
- The owner pulls `main` and runs `sync.py` (planned) to update BookStack.
