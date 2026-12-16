---
name: source-research
description: Gather facts for a topic note from tiered sources and evaluate whether the sources are sufficient. Use before writing or updating any note, and when the owner asks whether the research is good enough.
---

# Source research and self-evaluation

Read `CLAUDE.md` §10 first. §10.1 (cited, accessible sources) is a locked owner rule: no factual claim without an inline link to a public source.

## 1. Plan (before searching)
- List the 3–6 claims the note depends on most: definition, how it works, key numbers/versions, common confusions.
- For each, name the ideal tier-A source type (RFC, IEEE/ISO standard, official vendor docs, original paper, man page, kernel docs).

## 2. Search
- Start with official/primary sources; use `allowed_domains` when the authority is known (e.g. `rfc-editor.org`, `learn.microsoft.com`, `docs.aws.amazon.com`, `kernel.org`, `ietf.org`).
- Use tier-C (Wikipedia, blogs, forums) only to orient and to find primary sources.
- Time-sensitive facts (versions, limits, prices, product names, market state): always search now, even if known from training. Mark them ⏳ with month/year.
- Never cite a source you did not open in this task. Never invent titles, URLs, numbers or quotes.
- Record for each opened source: exact page title, publisher, final URL (after redirects), access date, and which claims it backs. Copy the URL from the browser/fetch result, never type it from memory.
- Accessibility: the page must open without login, paywall or cookie wall. If it does not, find a free source for the same claim; a paywalled source may only be listed next to a free one, marked `(paywalled)`.
- Prefer deep, stable links: RFC section anchors (`https://www.rfc-editor.org/rfc/rfc2328#section-10`), versioned docs pages, DOI or arXiv landing pages.

## 3. Tiers

| Tier | Examples | Can stand alone for a claim? |
|---|---|---|
| A | RFCs, IEEE/ISO/NIST standards, official vendor docs, original papers, man pages | Yes |
| B | Textbooks, university courses, established publishers, vendor engineering blogs, well-known reference sites | Yes, for non-critical claims |
| C | Wikipedia, Stack Overflow, personal blogs, forums, videos, AI-generated summaries | No — needs an A/B confirmation |

## 4. Citing in the note
- After writing each factual bullet, sentence or table row, append `([S<n>](<url>))` with the source(s) that back it (CLAUDE.md §10.1). The URL in the citation and in the Sources table must be identical.
- Number sources `S1, S2, …` in order of first citation.
- Every Sources row must be cited at least once; drop unused rows.
- Fill "Read further" with the 1–3 most useful sources for a learner.
- A claim with no accessible source: delete it, or (non-critical only) mark `⚠️ unsourced` and list it under gaps.

## 5. Conflicts
- If A/B sources disagree: state both views, mark ⚠️, cite both.
- If only C sources exist for a claim: keep the claim only if it is non-critical, mark ⚠️, and list it as a gap.

## 6. Self-evaluation (every note)
Fill the "Sources" section of the note, then write this block in the PR description (one row per note in batches):

| Note | A | B | C | Uncited claims | ⚠️ claims | ⏳ facts | Links OK | Gaps | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| OSPF | 2 | 1 | 1 | 0 | 0 | 1 | 4/4 | none | sufficient |

Verdicts:
- **sufficient** — ≥ 2 sources, ≥ 1 A/B, every factual claim cited, every critical claim backed by A/B, all links reachable.
- **needs more sources** — say which kind (e.g. "vendor docs for Cisco syntax", "a paper for the original algorithm").
- **blocked** — search unavailable or source paywalled; say what is missing.

## 7. Efficiency check (end of task)
Answer briefly in the retro (`ruleset-evolution`):
- How many claims had to be dropped or marked ⚠️ for lack of an accessible source?
- Did a source type repeatedly fail or cost too much (paywall, blocked host, slow)?
- Is there a better authoritative source list for this area? If yes, propose adding it to the area list below (adaptive rule).
- Would a connector or tool (e.g. a standards database, PDF access) help? Propose it to the owner; do not assume it.

## 8. Preferred sources per area (adaptive, extend over time)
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
