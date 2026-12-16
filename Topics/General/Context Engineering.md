---
title: Context Engineering
aliases: [Context Management, Context Curation, Agent Context Design]
area: General
parent: "[[General]]"
tags: [topic, ai, prompting, agents]
related: ["[[Prompt Engineering]]", "[[Context Window]]", "[[AI Agent]]", "[[Retrieval-Augmented Generation]]", "[[Prompt Caching]]", "[[Prompt Injection]]", "[[Prompt Chaining]]", "[[Model Context Protocol]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Context Engineering

> **Core in one line:** Curating everything the model sees, not just the wording of the prompt.

## 1. Definition
- **Simple:** Deciding which information goes onto the AI's "desk" at each moment, so it has what it needs and isn't distracted by clutter.
- **Precise:** The practice of selecting, structuring and maintaining the full set of tokens in a model's [[Context Window]] across a task (system prompt, tool definitions, retrieved data, message history, memory), aiming for the smallest high-signal context that yields the desired behavior; popularized for [[AI Agent]]s in 2025.
- **Other meanings:** none common.

## 2. In a sentence
- *Everyday:* "Instead of pasting the whole wiki, I gave it just the two relevant pages and it worked better."
- *Professional:* "Our agent clears old tool outputs, keeps a NOTES.md for progress, and delegates log analysis to a sub-agent, which is all context engineering."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| AI agents | Managing context over long, multi-step runs | Without it, agents degrade or run out of context |
| Chat apps | Projects, memory features, file attachments | Decide what is re-inserted every message |
| Coding assistants | Which files, docs, rules files (CLAUDE.md) load | Accuracy and cost per request |
| Security | Separating trusted from untrusted context | Defense against [[Prompt Injection]] |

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

## 5. How it works
Key ideas from Anthropic's "Effective context engineering for AI agents" (Sep 2025):
- **Context rot:** recall accuracy drops as token count grows, so context is a finite "attention budget".
- **Right altitude for system prompts:** between brittle if-else rules and vague platitudes. Start minimal, add rules for observed failures.
- **Lean tools:** few, clear, non-overlapping tools.
- **Canonical examples** instead of every edge case.
- **Just-in-time retrieval:** keep references (paths, URLs, queries) and load content via tools when needed.
- **Long-horizon techniques:** compaction (summarize and restart), structured note-taking (memory files), sub-agents (clean context, return a short summary).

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

## 6. Tools & ways to work with it
- **Mental model / analogy:** A surgeon's instrument tray: the nurse lays out only what this step of the operation needs, not the whole supply room.
- **Key question to ask:** "What's the smallest set of high-signal tokens that lets the model do the next step well?"
- **Practical methods & tools:** Rules files (CLAUDE.md, AGENTS.md), project knowledge in chat apps, memory features, MCP servers, compaction in agent SDKs, start a fresh chat with a summary when long.
- **Go deeper:** Anthropic Engineering "Effective context engineering for AI agents" (2025); Anthropic "Building effective agents" (2024); agent SDK docs on memory and compaction.

## 7. Memorize the core
- **Memory hook:** "**Prompt engineering writes the letter; context engineering packs the briefcase.**"
- **Don't confuse with:** *context engineering* (what goes in the window over time) vs *[[Prompt Engineering]]* (how one instruction is worded) vs *[[Fine-Tuning]]* (changing the model itself).

## 8. Self-check
<details>
<summary>Q1: What is "context rot"?</summary>

The drop in a model's ability to accurately recall and use information as the number of tokens in its context grows.
</details>

<details>
<summary>Q2: Your agent gets slower and sloppier after 2 hours of troubleshooting. Name three context engineering fixes.</summary>

Compact/summarize the history; clear old tool outputs; keep a notes file with findings; delegate log digging to a sub-agent; load files just in time instead of all at once.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
