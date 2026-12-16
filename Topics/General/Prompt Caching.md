---
title: Prompt Caching
aliases: [Context Caching, Cache Control, KV Cache Reuse]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, cost-optimization]
related: ["[[Claude]]", "[[Context Window]]", "[[Tokenization]]", "[[Prompt Engineering]]", "[[Context Engineering]]", "[[AI Agent]]", "[[Retrieval-Augmented Generation]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Prompt Caching

> **Core in one line:** Reusing an identical prompt prefix across requests to cut cost and latency.

## 1. Definition
- **Simple:** If you send the AI the same long text again and again, the provider remembers its "reading work" for a while, so repeat requests are cheaper and faster.
- **Precise:** An API feature that stores the model's processed state for an exact-match prompt prefix (tools, system prompt, documents, earlier messages) for a limited time (TTL), so later requests sharing that prefix are billed at a reduced rate and skip recomputation.
- **Other meanings:**
  - *Caching* (general IT): storing data closer/faster for reuse, e.g. browser, DNS or CDN caching. Same principle, different layer.

## 2. In a sentence
- *Everyday:* "Chatting with a big uploaded PDF stays fast because the app caches the document."
- *Professional:* "We put the 50K-token runbook before the user question so it's cached; input cost per ticket dropped sharply."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| API cost optimization | Cached reads billed at a fraction of input price | Large savings for repeated long contexts |
| Chatbots / multi-turn | History is resent each turn | Caching makes long conversations affordable |
| [[AI Agent]]s | Tools + system prompt + growing history every loop | Agents are mostly re-reading the same prefix |
| Document Q&A | Same manual, many questions | Long-context alternative to [[Retrieval-Augmented Generation]] |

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

## 5. How it works
The cache matches an **exact prefix**. Change anything early in the prompt, and everything after it is a miss.

```mermaid
flowchart TD
  A["Request: tools, then system, then messages"] --> B{"Prefix up to breakpoint seen in last TTL?"}
  B -->|yes, cache hit| C["Cached part billed at reduced read rate, faster"]
  B -->|no, cache miss| D["Process normally, write prefix to cache at write rate"]
  C --> E["Only new tokens after prefix processed at full price"]
  D --> E
```

**Anthropic Claude specifics** ⏳ 12/2026 (verify in docs):
| Item | Value |
|---|---|
| Cache write | 1.25× base input price (5-min TTL), 2× (1-hour TTL) |
| Cache read | 0.1× base input by default; 0.05× on Opus 5.5 / Sonnet 5.5; 0.025× on Fable/Mythos 5.x |
| Minimum cacheable length | 512 tokens on current 5.x models (older models 1,024 to 4,096) |
| Breakpoints | Up to 4 `cache_control` markers, or automatic caching via one top-level field |
| Order | `tools` → `system` → `messages` |
| Invalidators | Any text change before the breakpoint, tool definition changes, toggling some features, changing thinking/effort settings |

Other vendors (e.g. OpenAI) cache long prefixes automatically with their own discounts ⏳ 12/2026.

**Prompt design rule, before → after**
- ❌ `Today is {{date}}. User: {{name}}. <runbook>…50K tokens…</runbook> Question: …` → date changes the prefix, cache never hits.
- ✅ `<runbook>…</runbook>` + fixed instructions first, then `Today is {{date}}. User: {{name}}. Question: …` last.

## 6. Tools & ways to work with it
- **Mental model / analogy:** A colleague who already read the 50-page manual this morning: asking a new question costs a minute, not another full read. Change page 1, and they must reread everything after it.
- **Key question to ask:** "What part of my prompt is identical across requests, and is it at the very start?"
- **Practical methods & tools:** Put stable content first; keep tools and system prompt fixed; check `cache_creation_input_tokens` / `cache_read_input_tokens` in the API `usage` response; use 1-hour TTL for infrequent but repeated use.
- **Go deeper:** Anthropic prompt caching docs (platform.claude.com); OpenAI prompt caching guide; Claude pricing page.

## 7. Memorize the core
- **Memory hook:** "**Same start, cheap restart.**" Picture a bookmark: the model resumes from the bookmark only if every page before it is unchanged.
- **Don't confuse with:** *prompt caching* (reuses processing of input, answer is still freshly generated) vs *response caching* (storing and replaying the whole answer); *caching* vs *[[Fine-Tuning]]* (no learning happens).

## 8. Self-check
<details>
<summary>Q1: Why does putting a timestamp at the top of the system prompt ruin caching?</summary>

Caching requires an exact-match prefix. A changing timestamp at the start makes every request's prefix different, so nothing after it can be reused.
</details>

<details>
<summary>Q2: When does a 5-minute cache write at 1.25× pay off on Claude?</summary>

Once the prefix is read again within the TTL: one cache read at 0.1× plus the write at 1.25× already costs less than two full-price reads (2×).
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
