---
title: Context Engineering
aliases: [Context Management, Context Curation, Agent Context Design]
area: General
parent: "[[General]]"
tags: [topic, ai, prompting, agents]
related: ["[[Prompt Engineering]]", "[[Context Window]]", "[[AI Agent]]", "[[Retrieval-Augmented Generation]]", "[[Prompt Caching]]", "[[Prompt Injection]]", "[[Prompt Chaining]]", "[[Model Context Protocol]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Context Engineering

> **Core in one line:** Curating everything the model sees, not just the wording of the prompt.

## In one sentence
- **Simple (a 12-year-old gets it):** Deciding which information goes onto the AI's "desk" at each moment, so it has what it needs and isn't distracted by clutter. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
- **Precise (expert):** The set of strategies for curating and maintaining the optimal set of tokens in a model's [[Context Window]] during inference (system prompt, tools, external data, message history), aiming for the smallest high-signal context that yields the desired behaviour. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** An AI can only work with what it is shown right now, and too much at once makes it worse. Context engineering means choosing, step by step, exactly what to show it. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), [S2](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- **Picture it:** A surgeon's instrument tray. The nurse lays out only what this step of the operation needs, not the whole supply room; after the step, used instruments are cleared away.
- **Where you meet it:** Giving a chatbot the two relevant pages instead of the whole wiki, or a project's saved instructions that the assistant reads at the start of each session. ([S3](https://code.claude.com/docs/en/memory))
- *Everyday sentence:* "Instead of pasting the whole wiki, I gave it just the two relevant pages and it worked better."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** The natural progression of [[Prompt Engineering]]: instead of only wording instructions, you manage the whole token set the model sees across a multi-step task. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
- **How it works:**
  1. Treat context as a finite "attention budget": recall drops as tokens pile up (context rot), so the tray must stay small. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
  2. Write the system prompt at the "right altitude": specific enough to guide, flexible enough to give heuristics, not brittle rule lists. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
  3. Offer a minimal set of clear, non-overlapping tools and a few diverse, canonical examples. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
  4. Load data just in time: keep paths, URLs or queries and fetch content with tools when needed. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
  5. On long tasks, clear old tool results, compact, keep notes outside the window, or hand subtasks to sub-agents. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
- **Key terms:** **context rot**, **compaction** (summarize and restart), **just-in-time retrieval**, **sub-agent** (clean window, returns a short summary), [[Context Window]].

```mermaid
flowchart TD
  A["Agent loop step"] --> B{"Context getting full or noisy?"}
  B -->|no| C["Continue: load needed data just in time via tools"]
  B -->|yes| D["Choose technique"]
  D --> E["Compaction: summarize history, start fresh window"]
  D --> F["Clear old tool results"]
  D --> G["Write progress to notes file, read back later"]
  D --> H["Delegate subtask to sub-agent, receive short summary"]
  C --> A
  E --> A
  F --> A
  G --> A
  H --> A
```

| Field | Role of the topic there | Why it matters |
|---|---|---|
| AI agents | Managing context over long, multi-step runs ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)) | Without it, agents degrade or run out of context |
| Coding assistants | Rules files such as CLAUDE.md or AGENTS.md load at session start ([S3](https://code.claude.com/docs/en/memory)) | Persistent instructions without repeating them |
| Chat apps | Projects, memory features, file attachments | Decide what is re-inserted every message |
| Security | Segregating and marking external content ([S4](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)) | Defense against [[Prompt Injection]] |

- *Professional sentence:* "Our agent clears old tool outputs, keeps a NOTES.md for progress, and delegates log analysis to a sub-agent, which is all context engineering."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** "the set of strategies for curating and maintaining the optimal set of tokens (information) during LLM inference"; guiding principle: find the smallest possible set of high-signal tokens that maximizes the likelihood of the desired outcome. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
- **Mechanics in detail:**
  - *Hybrid loading:* Claude Code drops CLAUDE.md into context up front and uses glob/grep to retrieve files just in time. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
  - *Tool result clearing* is the lightest, safest form of compaction. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
  - *Structured note-taking:* the agent persists notes outside the window and pulls them back later. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
  - *Sub-agents* work in clean windows and return a condensed summary. ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
- **Limits, edge cases, pitfalls:** context rot affects all models, some more gently ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)); every token in the window counts, including tool definitions and thinking ([S2](https://platform.claude.com/docs/en/build-with-claude/context-windows)); untrusted content in context can carry injected instructions, so mark and segregate it ([S4](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)).
- **Other meanings:** none common.

| Related term | How it relates at expert level |
|---|---|
| [[Prompt Engineering]] | Subset: wording one instruction; context engineering manages all tokens over time ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)) |
| [[Context Window]] | The finite resource being managed ([S2](https://platform.claude.com/docs/en/build-with-claude/context-windows)) |
| [[Retrieval-Augmented Generation]] | One way to load relevant data just in time |
| [[Prompt Caching]] | Rewards a stable context prefix |
| [[AI Agent]] | Main use case: long-horizon loops ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)) |
| [[Prompt Injection]] | Risk introduced by untrusted context ([S4](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)) |

## 4. Relation map
```mermaid
graph LR
  A["Context Engineering"]
  B["Prompt Engineering"] -->|is a subset of| A
  C["Context Window"] -->|finite resource managed by| A
  A -->|uses| D["Retrieval-Augmented Generation"]
  A -->|uses| E["Prompt Caching"]
  A -->|uses| F["Model Context Protocol tools"]
  A -->|essential for| G["AI Agent"]
  A -->|guards against| H["Prompt Injection"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Prompt Engineering]] | Prerequisite / subset | Wording of instructions; context engineering covers all inputs |
| [[Context Window]] | Prerequisite | The limited space being managed |
| [[AI Agent]] | Main use case | Agents accumulate context every loop |
| [[Retrieval-Augmented Generation]] | Technique | Pull in relevant data on demand |
| [[Prompt Caching]] | Technique | Keep stable context cheap |
| [[Prompt Chaining]] | Relative | Each step gets only its own context |
| [[Model Context Protocol]] | Relative | Standard way to expose tools/data to the model |
| [[Prompt Injection]] | Risk | Untrusted context must be marked and limited |

## 5. Tools & ways to work with it
- **Key question to ask:** "What's the smallest set of high-signal tokens that lets the model do the next step well?" ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
- **Practical methods & tools:** rules files (CLAUDE.md, AGENTS.md) and auto memory in Claude Code ([S3](https://code.claude.com/docs/en/memory)); compaction, tool-result clearing, notes files and sub-agents ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)); start a fresh chat with a summary when long.
- **Go deeper:** "Effective context engineering for AI agents" ([S1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)); Anthropic's context windows docs ([S2](https://platform.claude.com/docs/en/build-with-claude/context-windows)).

## 6. Memorize the core
- **Memory hook:** "**Prompt engineering writes the letter; context engineering packs the briefcase.**"
- **Don't confuse with:** *context engineering* (what goes in the window over time) vs *[[Prompt Engineering]]* (how one instruction is worded) vs *[[Fine-Tuning]]* (changing the model itself).

## 7. Self-check
<details>
<summary>Q1 (Level 1): What is "context rot"?</summary>

The drop in a model's ability to accurately recall and use information as the number of tokens in its context grows.
</details>

<details>
<summary>Q2 (Level 2): Your agent gets slower and sloppier after 2 hours of troubleshooting. Name three context engineering fixes.</summary>

Compact/summarize the history; clear old tool outputs; keep a notes file with findings; delegate log digging to a sub-agent; load files just in time instead of all at once.
</details>

<details>
<summary>Q3 (Level 3): Why does Claude Code load CLAUDE.md up front but fetch source files with grep and glob?</summary>

It is a hybrid strategy: small, always-relevant instructions go in up front, while large, task-specific data is retrieved just in time to keep the context small and high-signal.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Anthropic Engineering (Sep 2025) | A | Definition, context rot, altitude, tools, examples, just-in-time, compaction, notes, sub-agents | 2026-12-16 |
| S2 | [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows) | Anthropic | A | What counts toward the window | 2026-12-16 |
| S3 | [How Claude remembers your project](https://code.claude.com/docs/en/memory) | Anthropic (Claude Code docs) | A | CLAUDE.md, AGENTS.md, auto memory | 2026-12-16 |
| S4 | [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) | OWASP Gen AI Security Project | A | Segregating external content | 2026-12-16 |

**Read further:** S1 is the core reading; S3 shows the ideas in a real tool.

**Source check:** sufficient; unsourced ⚠️ claims: none. Single-publisher concentration (Anthropic) noted; the concept is young and mostly documented by vendors.

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
