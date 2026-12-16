---
name: source-research
description: Gather facts for a topic note from tiered sources and evaluate whether the sources are sufficient. Use before writing or updating any note, and when the owner asks whether the research is good enough.
---

# Source research and self-evaluation

Read `CLAUDE.md` §10 first.

## 1. Plan (before searching)
- List the 3–6 claims the note depends on most: definition, how it works, key numbers/versions, common confusions.
- For each, name the ideal tier-A source type (RFC, IEEE/ISO standard, official vendor docs, original paper, man page, kernel docs).

## 2. Search
- Start with official/primary sources; use `allowed_domains` when the authority is known (e.g. `rfc-editor.org`, `learn.microsoft.com`, `docs.aws.amazon.com`, `kernel.org`, `ietf.org`).
- Use tier-C (Wikipedia, blogs, forums) only to orient and to find primary sources.
- Time-sensitive facts (versions, limits, prices, product names, market state): always search now, even if known from training. Mark them ⏳ with month/year.
- Never cite a source you did not open in this task. Never invent titles, URLs, numbers or quotes.

## 3. Tiers

| Tier | Examples | Can stand alone for a claim? |
|---|---|---|
| A | RFCs, IEEE/ISO/NIST standards, official vendor docs, original papers, man pages | Yes |
| B | Textbooks, university courses, established publishers, vendor engineering blogs, well-known reference sites | Yes, for non-critical claims |
| C | Wikipedia, Stack Overflow, personal blogs, forums, videos, AI-generated summaries | No — needs an A/B confirmation |

## 4. Conflicts
- If A/B sources disagree: state both views, mark ⚠️, cite both.
- If only C sources exist for a claim: keep the claim only if it is non-critical, mark ⚠️, and list it as a gap.

## 5. Self-evaluation (every note)
Fill the "Sources" section of the note, then write this block in the PR description (one row per note in batches):

| Note | A | B | C | ⚠️ claims | ⏳ facts | Gaps | Verdict |
|---|---|---|---|---|---|---|---|
| OSPF | 2 | 1 | 1 | 0 | 1 | none | sufficient |

Verdicts:
- **sufficient** — ≥ 2 sources, ≥ 1 A/B, every critical claim backed by A/B.
- **needs more sources** — say which kind (e.g. "vendor docs for Cisco syntax", "a paper for the original algorithm").
- **blocked** — search unavailable or source paywalled; say what is missing.

## 6. Efficiency check (end of task)
Answer briefly in the retro (`ruleset-evolution`):
- Did a source type repeatedly fail or cost too much (paywall, blocked host, slow)?
- Is there a better authoritative source list for this area? If yes, propose adding it to the area list below (adaptive rule).
- Would a connector or tool (e.g. a standards database, PDF access) help? Propose it to the owner; do not assume it.

## 7. Preferred sources per area (adaptive, extend over time)
| Area | Tier A starting points |
|---|---|
| Networking | rfc-editor.org, IEEE 802 standards, vendor docs (Cisco, Juniper, Microsoft Learn) |
| IT Infrastructure | Microsoft Learn, VMware/Broadcom docs, Red Hat docs, kernel.org |
| Security | NIST (CSRC), MITRE ATT&CK, OWASP, CISA, vendor advisories |
| Programming | Official language docs and specs, PEPs, MDN |
| Cloud | AWS, Azure, Google Cloud official docs |
| Data | Official database docs, original papers |
| Operating Systems | man pages, kernel.org, Microsoft Learn, Apple developer docs |
| Hardware | Vendor datasheets, JEDEC, PCI-SIG, USB-IF |
| General | Original papers, official product docs (e.g. docs.anthropic.com) |
