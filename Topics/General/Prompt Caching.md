---
title: Prompt Caching
aliases: [Context Caching, Cache Control, KV Cache Reuse]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, cost-optimization]
related: ["[[Claude]]", "[[Context Window]]", "[[Tokenization]]", "[[Prompt Engineering]]", "[[Context Engineering]]", "[[AI Agent]]", "[[Retrieval-Augmented Generation]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Prompt Caching

> **Core in one line:** Reusing an identical prompt prefix across requests to cut cost and latency.

## In one sentence
- **Simple (a 12-year-old gets it):** If you send the AI the same long text again and again, the provider remembers its "reading work" for a while, so repeat requests are cheaper and faster. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))
- **Precise (expert):** An API feature that stores the processed state of an exact-match prompt prefix (tools, system prompt, messages up to a breakpoint) for a limited time (TTL), so later requests sharing that prefix are billed at a reduced read rate and skip recomputation. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** Reading a long document costs the AI work. If the next question comes with the exact same document at the start, the provider can reuse that work instead of redoing it, which saves money and time. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))
- **Picture it:** A colleague who already read the 50-page manual this morning: a new question costs a minute, not another full read. But if you change page 1, they must reread everything after it.
- **Where you meet it:** Long chats and chats with an uploaded document stay affordable because the history and document are resent every turn and can be reused. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [S3](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- *Everyday sentence:* "Chatting with a big uploaded PDF stays fast because the app caches the document."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** The provider caches the prompt prefix up to a marked breakpoint; a later request with a 100% identical prefix reads it from cache. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))
- **How it works:**
  1. The request is read in a fixed order: `tools` → `system` → `messages`. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))
  2. First request: the prefix is processed normally and written to cache (cache write). ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))
  3. Later request within the TTL with the identical prefix: cache hit, billed at a reduced read rate. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))
  4. Only tokens after the prefix are processed at full price; any change before the breakpoint is a miss (page 1 changed, full reread). ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))
- **Key terms:** **prefix**, **breakpoint** (`cache_control` marker), **TTL** (time to live), **cache write / cache read**.

```mermaid
flowchart TD
  A["Request: tools, then system, then messages"] --> B{"Prefix up to breakpoint seen within TTL?"}
  B -->|yes, cache hit| C["Cached part billed at reduced read rate, faster"]
  B -->|no, cache miss| D["Process normally, write prefix to cache at write rate"]
  C --> E["Only new tokens after prefix processed at full price"]
  D --> E
```

| Field | Role of the topic there | Why it matters |
|---|---|---|
| API cost optimization | Cached reads billed at a fraction of input price ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)) | Large savings for repeated long contexts |
| Chatbots / multi-turn | History is resent each turn ([S3](https://platform.claude.com/docs/en/build-with-claude/context-windows)) | Caching makes long conversations affordable |
| [[AI Agent]]s | Tools + system prompt + growing history every loop | Agents mostly re-read the same prefix |
| Document Q&A | Same manual, many questions | Long-context alternative to [[Retrieval-Augmented Generation]] |

- *Professional sentence:* "We put the 50K-token runbook before the user question so it's cached; input cost per ticket dropped sharply."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** Cache hits require 100% identical prompt segments, including all text and images, up to and including the block marked with `cache_control`. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))
- **Anthropic Claude specifics** ⏳ Dec 2026 ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)):

| Item | Value |
|---|---|
| Cache write | 1.25× base input price (5-min TTL), 2× (1-hour TTL) |
| Cache read | 0.1× base input by default; 0.05× on Opus 5.5 / Sonnet 5.5; 0.025× on Fable/Mythos 5.x |
| Minimum cacheable length | 512 tokens on current 5.x models; older models 1,024 to 4,096 |
| Breakpoints | Up to 4; automatic caching via one top-level `cache_control` field uses one slot |
| TTL | 5 min default, refreshed free on each hit; `"ttl": "1h"` optional |
| Usage fields | `cache_creation_input_tokens`, `cache_read_input_tokens`, `input_tokens` (after last breakpoint) |

- **Invalidators:** changing tool definitions invalidates everything; toggling web search or citations, or the speed setting, invalidates system and messages; tool choice, images, thinking and effort settings invalidate messages. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))
- **Other vendors:** OpenAI caches automatically for supported models, from 1,024 tokens, with cached input discounted up to 95%; reuse also requires the entire prefix to match. ⏳ Dec 2026 ([S2](https://developers.openai.com/api/docs/guides/prompt-caching))
- **Pitfall, before → after:**
  - ❌ `Today is {{date}}. User: {{name}}. <runbook>…50K tokens…</runbook> Question: …` → the date changes the prefix, the cache never hits.
  - ✅ `<runbook>…</runbook>` + fixed instructions first, then `Today is {{date}}. User: {{name}}. Question: …` last.
- **Other meanings:** *caching* (general IT): storing data closer/faster for reuse, e.g. browser, DNS or CDN caching. ⚠️ unsourced

| Related term | How it relates at expert level |
|---|---|
| [[Context Window]] | Cached tokens still occupy the window ([S3](https://platform.claude.com/docs/en/build-with-claude/context-windows)) |
| [[Context Engineering]] | Stable prefixes are a design goal for cacheability |
| [[Tokenization]] | Thresholds and savings are counted in tokens ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)) |
| Response caching | Stores the whole answer; prompt caching only reuses input processing |

## 4. Relation map
```mermaid
graph LR
  A["Prompt Caching"]
  B["Context Window"] -->|long contexts motivate| A
  C["Tokenization"] -->|thresholds counted in| A
  D["Prompt Engineering"] -->|stable content first enables| A
  A -->|part of| E["Context Engineering"]
  A -->|cuts cost of| F["AI Agent loops"]
  A -->|alternative partner to| G["Retrieval-Augmented Generation"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Context Window]] | Prerequisite | What gets cached is part of the window |
| [[Tokenization]] | Prerequisite | Minimum length and pricing are per token |
| [[Prompt Engineering]] | Relative | Order prompts: stable parts first, variable parts last |
| [[Context Engineering]] | Parent idea | Caching is one context cost lever |
| [[AI Agent]] | Main beneficiary | Every loop resends tools, system, history |
| [[Retrieval-Augmented Generation]] | Alternative / partner | Small static corpus: cache it; large/changing: RAG |
| [[Claude]] | Example | Anthropic API with `cache_control` |

## 5. Tools & ways to work with it
- **Key question to ask:** "What part of my prompt is identical across requests, and is it at the very start?"
- **Practical methods & tools:** put stable content first; keep tools and system prompt fixed; check `cache_creation_input_tokens` / `cache_read_input_tokens` in the API `usage` response; use the 1-hour TTL for infrequent but repeated use. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching))
- **Go deeper:** Anthropic prompt caching docs ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)); OpenAI prompt caching guide ([S2](https://developers.openai.com/api/docs/guides/prompt-caching)).

## 6. Memorize the core
- **Memory hook:** "**Same start, cheap restart.**" Picture a bookmark: the model resumes from the bookmark only if every page before it is unchanged.
- **Don't confuse with:** *prompt caching* (reuses processing of input, answer is still freshly generated) vs *response caching* (storing and replaying the whole answer); *caching* vs *[[Fine-Tuning]]* (no learning happens).

## 7. Self-check
<details>
<summary>Q1 (Level 1): Why does putting a timestamp at the top of the system prompt ruin caching?</summary>

Caching requires an exact-match prefix. A changing timestamp at the start makes every request's prefix different, so nothing after it can be reused.
</details>

<details>
<summary>Q2 (Level 2): When does a 5-minute cache write at 1.25× pay off on Claude?</summary>

Once the prefix is read again within the TTL: one cache read at 0.1× plus the write at 1.25× already costs less than two full-price reads (2×).
</details>

<details>
<summary>Q3 (Level 3): You add one new tool to an agent mid-session. What happens to the cache?</summary>

Tool definitions sit at the very start of the hierarchy, so changing them invalidates the cached tools, system and messages; the next request is a full cache write.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | Anthropic | A | Mechanism, pricing, minimums, breakpoints, TTL, invalidators, usage fields | 2026-12-16 |
| S2 | [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) | OpenAI | A | Automatic caching, 1,024 minimum, up to 95% discount | 2026-12-16 |
| S3 | [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows) | Anthropic | A | History resent each turn | 2026-12-16 |

**Read further:** S1 has worked examples and the full invalidation table; S2 for a second vendor's approach.

**Source check:** sufficient; unsourced ⚠️ claims: general IT caching meaning (non-critical).

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
