---
title: Context Window
aliases: [Context Length, Context Size, Context Limit, Token Limit]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models]
related: ["[[Large Language Model]]", "[[Tokenization]]", "[[Context Engineering]]", "[[Prompt Engineering]]", "[[Prompt Caching]]", "[[Retrieval-Augmented Generation]]", "[[AI Agent]]", "[[Hallucination]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Context Window

> **Core in one line:** The maximum tokens an LLM can see at once: input plus output.

## 1. Definition
- **Simple:** The AI's short-term memory: how much text it can look at in one go. Anything outside it, the AI simply can't see.
- **Precise:** The maximum number of [[Tokenization|tokens]] a [[Large Language Model]] can attend to in a single request, covering system prompt, conversation history, tool definitions and results, documents, thinking and generated output.
- **Other meanings:**
  - *Context window* (UI): a pop-up or right-click context menu; unrelated.

## 2. In a sentence
- *Everyday:* "After two hours of chatting, it forgot what I said at the start; the conversation had outgrown the context window."
- *Professional:* "The 1M-token context fits the whole repo, but we still retrieve only relevant files because accuracy drops on very long inputs."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Chat use | Limits how long a conversation stays coherent | Start a new chat with a summary when it gets long |
| Document analysis | Decides if a manual or contract fits in one request | Otherwise you need chunking or [[Retrieval-Augmented Generation]] |
| Coding agents | Holds code, tool output, history | Long sessions need compaction or sub-agents |
| Cost | Every token in the window is billed per request | Large contexts are slow and expensive without [[Prompt Caching]] |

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

## 5. How it works
Every request is self-contained: the app resends the whole relevant history each time. The window is shared between what you send and what the model writes.

```mermaid
flowchart TD
  A["System prompt and tools"] --> W["Context window, e.g. 1M tokens"]
  B["Conversation history"] --> W
  C["Documents and tool results"] --> W
  D["New user message"] --> W
  W --> E["Model generates thinking and answer"]
  E --> F{"Window full?"}
  F -->|no| G["Next turn: resend everything plus new message"]
  F -->|yes| H["Trim, summarize or compact, or start new chat"]
```

- **Sizes** ⏳ 12/2026: current Claude models 1M tokens with up to 128K output; other frontier models range from ~128K to 1M+. Check vendor docs.
- **Bigger is not automatically better:** recall accuracy degrades as the window fills ("context rot"); info in the middle of long inputs can be overlooked ⚠️ effect strength varies by model.
- **Output counts too:** `max_tokens` (and thinking) must fit alongside the input.

## 6. Tools & ways to work with it
- **Mental model / analogy:** A desk: you can only work with papers lying on it. A bigger desk helps, but a cluttered desk makes you slower and sloppier.
- **Key question to ask:** "What is the smallest set of information the model needs on the desk right now?"
- **Practical methods & tools:** Put long documents first, question last; summarize long chats into a fresh one; use RAG or file search for big corpora; watch token usage in API responses; let agents compact or use sub-agents.
- **Go deeper:** Vendor model comparison pages, Anthropic's article "Effective context engineering for AI agents" (2025), research on "lost in the middle" effects.

## 7. Memorize the core
- **Memory hook:** "**Desk, not filing cabinet**": the window is the desk (visible now); training data is the filing cabinet the model can't open during your chat.
- **Don't confuse with:** *context window* (input + output capacity) vs *max output tokens* (only the answer part); *context window* vs *memory features* in apps (saved notes re-inserted into the window).

## 8. Self-check
<details>
<summary>Q1: Which things take up space in the context window?</summary>

System prompt, tool definitions, conversation history, attached documents, tool results, thinking and the generated answer.
</details>

<details>
<summary>Q2: Your 300-page PDF fits into a 1M window, but answers miss details. What do you try?</summary>

Put the document first and the question last, ask for relevant quotes before the answer, split the task per chapter, or retrieve only relevant sections (RAG) to reduce noise.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
