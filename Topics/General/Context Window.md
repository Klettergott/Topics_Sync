---
title: Context Window
aliases: [Context Length, Context Size, Context Limit, Token Limit]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models]
related: ["[[Large Language Model]]", "[[Tokenization]]", "[[Context Engineering]]", "[[Prompt Engineering]]", "[[Prompt Caching]]", "[[Retrieval-Augmented Generation]]", "[[AI Agent]]", "[[Hallucination]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Context Window

> **Core in one line:** The maximum tokens an LLM can see at once: input plus output.

## In one sentence
- **Simple (a 12-year-old gets it):** The AI's short-term memory: how much text it can look at in one go; anything outside it, the AI simply can't see. ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- **Precise (expert):** The maximum number of [[Tokenization|tokens]] a [[Large Language Model]] can reference in one request, covering system prompt, messages, tool definitions and results, documents, thinking and the generated output. ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** Each time you send a message, the AI looks at a limited amount of text: the instructions, the chat so far, any files, and the answer it is writing. That limited space is the context window. ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- **Picture it:** A desk. The model can only work with the papers lying on the desk right now. A bigger desk holds more, but a cluttered desk makes it slower and sloppier. Its training data is a filing cabinet it cannot open during your chat.
- **Where you meet it:** In a very long chat, the assistant starts to lose details from the beginning. ([S2](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
- *Everyday sentence:* "After two hours of chatting, it forgot what I said at the start; the conversation had outgrown the context window."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** All the text the model can reference when generating a response, including the response itself; it acts as the model's working memory and is separate from its training data. ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- **How it works:**
  1. Each request carries the whole relevant history: earlier turns are part of the next turn's input (everything goes back on the desk). ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))
  2. System prompt, messages, tool definitions, tool results, images and documents all count. ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))
  3. The output, including thinking, counts too, so input + output must fit. ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))
  4. If the input alone is too big, the API rejects the request ("prompt is too long"). ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- **Key terms:** **tokens** ([[Tokenization]]), **max_tokens** (output cap), **context rot** (recall drops as the window fills), **compaction** (summarize and continue in a fresh window).

```mermaid
flowchart TD
  A["System prompt and tools"] --> W["Context window"]
  B["Conversation history"] --> W
  C["Documents and tool results"] --> W
  D["New user message"] --> W
  W --> E["Model generates thinking and answer"]
  E --> F{"Window full?"}
  F -->|no| G["Next turn: resend everything plus new message"]
  F -->|yes| H["Trim, summarize or compact, or start new chat"]
```

| Field | Role of the topic there | Why it matters |
|---|---|---|
| Chat use | Limits how long a conversation stays coherent | Start a new chat with a summary when it gets long |
| Document analysis | Decides if a manual or contract fits in one request | Otherwise use chunking or [[Retrieval-Augmented Generation]] |
| Coding agents | Holds code, tool output, history | Long sessions need compaction or sub-agents ([S2](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)) |
| Cost | Tokens in the window are billed per request ([S3](https://platform.claude.com/docs/en/build-with-claude/token-counting)) | Large contexts are expensive without [[Prompt Caching]] |

- *Professional sentence:* "The 1M-token context fits the whole repo, but we still retrieve only relevant files because accuracy drops on very long inputs."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** The token capacity of a single model call, shared by input (system, messages, tools) and output (including extended thinking). ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- **Sizes:** several current Claude models have a 1M-token window, others 200k; a single request can generate up to 128k output tokens. ⏳ Dec 2026 ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- **Overflow behaviour:** on Claude 4.5 and newer, input + `max_tokens` may exceed the window; generation then stops with `stop_reason: "model_context_window_exceeded"`. ⏳ Dec 2026 ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- **Thinking blocks:** thinking tokens are part of `max_tokens` and billed as output; whether earlier thinking stays in context depends on the model generation. ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- **Limits, edge cases, pitfalls:**
  - *Context rot:* recall accuracy degrades as token count grows, across all models. ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows), [S2](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
  - *Lost in the middle:* performance drops when the relevant information sits in the middle of a long input, even for long-context models. ([S4](https://arxiv.org/abs/2307.03172))
  - Long documents first, question last can improve quality by up to 30% on complex multi-document inputs. ([S5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- **Other meanings:** *context window* (UI): a context menu or pop-up; unrelated. ⚠️ unsourced

| Related term | How it relates at expert level |
|---|---|
| [[Context Engineering]] | Curating the smallest high-signal token set for the window ([S2](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)) |
| [[Prompt Caching]] | Reuses a stable prefix of the window to cut cost and latency |
| [[Retrieval-Augmented Generation]] | Loads only relevant chunks into the window |
| [[Tokenization]] | Unit in which the window is measured |
| [[AI Agent]] | Long tool loops fill the window; compaction and sub-agents manage it ([S2](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)) |

## 4. Relation map
```mermaid
mindmap
  root(("Context Window"))
    Prerequisites
      Tokenization
      Large Language Model
    Contents
      System prompt
      Chat history
      Documents
      Tool results
      Output and thinking
    Problems
      Context rot
      Lost in the middle
      Cost and latency
    Solutions
      Context Engineering
      Retrieval-Augmented Generation
      Prompt Caching
      Compaction
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Tokenization]] | Prerequisite | Window size is counted in tokens |
| [[Large Language Model]] | Prerequisite | Each model has a fixed maximum window |
| [[Prompt Engineering]] | Relative | Where things sit in the window affects quality (long docs first) |
| [[Context Engineering]] | Next step | Deciding what deserves space in the window |
| [[Retrieval-Augmented Generation]] | Next step | Pulls in only relevant chunks instead of everything |
| [[Prompt Caching]] | Next step | Makes repeatedly sent long contexts cheaper |
| [[Hallucination]] | Relative | Missing or buried info in the window invites guessing |
| [[AI Agent]] | Relative | Agents fill the window fast with tool results |

## 5. Tools & ways to work with it
- **Key question to ask:** "What is the smallest set of information the model needs on the desk right now?" ([S2](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
- **Practical methods & tools:** put long documents first and the question last, wrap documents in XML tags, ask for relevant quotes first ([S5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)); summarize long chats into a fresh one (compaction) and use sub-agents or just-in-time retrieval ([S2](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)); count tokens before sending ([S3](https://platform.claude.com/docs/en/build-with-claude/token-counting)).
- **Go deeper:** Anthropic's context windows docs ([S1](https://platform.claude.com/docs/en/build-with-claude/context-windows)), "Effective context engineering for AI agents" ([S2](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)), "Lost in the Middle" ([S4](https://arxiv.org/abs/2307.03172)).

## 6. Memorize the core
- **Memory hook:** "**Desk, not filing cabinet**": the window is the desk (visible now); training data is the filing cabinet the model can't open during your chat.
- **Don't confuse with:** *context window* (input + output capacity) vs *max output tokens* (only the answer part); *context window* vs *memory features* in apps (saved notes re-inserted into the window).

## 7. Self-check
<details>
<summary>Q1 (Level 1): Which things take up space in the context window?</summary>

System prompt, tool definitions, conversation history, attached documents, tool results, thinking and the generated answer.
</details>

<details>
<summary>Q2 (Level 2): Your 300-page PDF fits into a 1M window, but answers miss details. What do you try?</summary>

Put the document first and the question last, ask for relevant quotes before the answer, split the task per chapter, or retrieve only relevant sections (RAG) to reduce noise.
</details>

<details>
<summary>Q3 (Level 3): Where in a long prompt is a key fact most likely to be overlooked, and why does that matter for agent design?</summary>

In the middle ("lost in the middle"); together with context rot it argues for compaction, sub-agents and retrieving only what the current step needs.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows) | Anthropic | A | Definition, what counts, sizes, overflow, thinking, context rot | 2026-12-16 |
| S2 | [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Anthropic Engineering | A | Context rot, compaction, sub-agents, minimal high-signal context | 2026-12-16 |
| S3 | [Token counting](https://platform.claude.com/docs/en/build-with-claude/token-counting) | Anthropic | A | Token-based billing, counting before sending | 2026-12-16 |
| S4 | [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) | Liu et al. (arXiv / TACL 2023) | A | Middle-position performance drop | 2026-12-16 |
| S5 | [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Anthropic | A | Long-context prompting tips, up to 30% gain | 2026-12-16 |

**Read further:** S1 for the mechanics, S2 for managing context in agents, S4 for the research behind position effects.

**Source check:** sufficient; unsourced ⚠️ claims: UI "context window" meaning (non-critical).

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
