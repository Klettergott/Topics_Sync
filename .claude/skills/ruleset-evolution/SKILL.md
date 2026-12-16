---
name: ruleset-evolution
description: Keep CLAUDE.md and the skills up to date. Use at the end of every task (retro), whenever the owner corrects Claude, when a rule is unclear or contradictory, and for the rules command.
---

# Ruleset evolution

The ruleset is `CLAUDE.md` plus every `.claude/skills/*/SKILL.md`. Rules marked 🔒 belong to the owner; rules marked 🔧 Claude may refine.

## 1. Triggers
- **End of every task** — always run the retro (step 2), even if it finds nothing.
- **Owner correction** in chat or PR review ("don't do X", "always Y", a review comment that changes a note's format).
- **Friction** — a rule was ambiguous, two rules conflicted, a step was repeated by hand that a skill should describe, or a check failed for a reason the rules did not foresee.
- **External change** — BookStack, Obsidian or Mermaid behaviour changed (⏳ facts in `bookstack-markdown`).

## 2. Retro (5 questions, answer in 1 line each, in the PR description)
1. Did the owner correct anything? → which rule would have prevented it?
2. Was any rule unclear, missing or contradictory?
3. Did I repeat a manual procedure that belongs in a skill?
4. Source efficiency (from `source-research` §6): any recurring gap?
5. Is any rule obsolete or duplicated?

If all answers are "no", write "Retro: no rule changes." and stop.

## 3. Changing a rule
1. Classify: does it touch a 🔒 rule or what a skill produces? → **locked**. Otherwise → **adaptive**.
2. **Adaptive:** edit the file directly, in a separate commit `rules: <what changed>`.
3. **Locked:** do not edit. Add to the PR under "Proposed rule changes": current rule, proposed rule, reason, example. Apply only after the owner agrees, in a later commit or PR.
4. Bump `ruleset_version` in `CLAUDE.md` (MAJOR locked change, MINOR new rule/skill, PATCH wording) and `ruleset_updated`.
5. Log under `### Ruleset` in `CHANGELOG.md`: `- 1.0.0 → 1.1.0 — <rule> (<reason>)`.
6. If an existing note now violates the new rule, do **not** mass-edit in the same PR; list the affected notes and propose a migration PR.

## 4. Hygiene
- One rule, one place: details belong in skills, `CLAUDE.md` keeps the summary and links to the skill.
- Keep `CLAUDE.md` under ~400 lines.
- New skill: folder `.claude/skills/<kebab-name>/SKILL.md` with `name` and a `description` that says when to use it; add it to CLAUDE.md §13.
- Removing a rule is a change too: log it.

## 5. `rules` command
Reply with: current `ruleset_version`, date, the last 5 `### Ruleset` changelog lines, and any pending proposed changes from open PRs.
