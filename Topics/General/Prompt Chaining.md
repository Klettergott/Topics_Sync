---
title: Prompt Chaining
aliases: [Chained Prompts, Prompt Pipeline, Multi-Step Prompting, LLM Workflow]
area: General
parent: "[[General]]"
tags: [topic, ai, prompting, workflows]
related: ["[[Prompt Engineering]]", "[[Chain of Thought]]", "[[Few-Shot Prompting]]", "[[AI Agent]]", "[[Context Engineering]]", "[[Hallucination]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Prompt Chaining

> **Core in one line:** Split a big task into steps, each prompt's output feeding the next.

## 1. Definition
- **Simple:** Instead of asking the AI to do a big job in one go, you give it one small job at a time and pass each result to the next step.
- **Precise:** A workflow pattern in which a complex task is decomposed into a fixed sequence of [[Large Language Model]] calls, where each call has a focused prompt and receives the previous call's output as input, optionally with programmatic checks (gates) between steps.
- **Other meanings:** none common.

## 2. In a sentence
- *Everyday:* "First I had it list the key points of the article, then write the summary from that list, and it was much better."
- *Professional:* "Our report pipeline chains extract → draft → review → revise, with a JSON validation gate after extraction."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Content creation | Outline → draft → edit | Higher quality than one-shot writing |
| Data processing | Extract → validate → transform | Errors caught early at a gate |
| IT documentation | Collect config → explain → format as runbook | Each step is checkable |
| AI app design | Predictable "workflow" vs open-ended agent | Easier to debug, test and cost-control |

## 4. Relation map
```mermaid
graph LR
  A["Prompt Chaining"]
  B["Prompt Engineering"] -->|technique of| A
  C["Chain of Thought"] -->|single-prompt cousin of| A
  A -->|each step can use| D["Few-Shot Prompting"]
  A -->|dynamic version becomes| E["AI Agent"]
  A -->|part of| F["Context Engineering"]
  A -->|reduces| G["Hallucination"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Prompt Engineering]] | Parent | Chaining is a structural technique within it |
| [[Chain of Thought]] | Relative | CoT: steps inside one answer; chaining: steps across calls |
| [[Few-Shot Prompting]] | Relative | Each link can have its own examples |
| [[AI Agent]] | Next step | Agent picks the next step itself; a chain's steps are fixed |
| [[Context Engineering]] | Relative | Each step gets only the context it needs |
| [[Hallucination]] | Opposite (it fights) | Review steps catch invented content |

## 5. How it works
```mermaid
flowchart TD
  A["Input document"] --> B["Prompt 1: extract facts as JSON"]
  B --> C{"Gate: valid JSON, required fields?"}
  C -->|no| B
  C -->|yes| D["Prompt 2: draft report from facts"]
  D --> E["Prompt 3: review draft against checklist, list issues"]
  E --> F["Prompt 4: revise draft using the issues"]
  F --> G["Final report"]
```

- **Pass data in tags:** `<facts>{{output_1}}</facts>` so the next prompt knows exactly what it receives.
- **Self-correction chain:** generate → critique → revise is a common, effective pattern.
- **Parallel branches:** independent steps (e.g. summarize 10 chapters) can run at the same time and merge afterwards.
- **Trade-off:** more calls = more latency, but each is simpler, cheaper to debug and more accurate.

**Before → after**
- ❌ `Read this 40-page audit, find all issues, prioritize them and write an email to management.`
- ✅ Step 1 `List every finding with page number.` → Step 2 `Rate each finding High/Medium/Low with a one-line reason.` → Step 3 `Write a 150-word email to management about the High findings.`

## 6. Tools & ways to work with it
- **Mental model / analogy:** An assembly line: each station does one job well and hands the part on; a quality check between stations stops faulty parts early.
- **Key question to ask:** "Where does a human expert naturally pause and check between steps? That's where I split."
- **Practical methods & tools:** In chat, just do it manually step by step; in code, simple scripts or workflow tools (n8n, LangChain/LangGraph, vendor SDKs); validate structured outputs between steps.
- **Go deeper:** Anthropic docs on chaining complex prompts; Anthropic's "Building effective agents" (workflows vs agents, Dec 2024).

## 7. Memorize the core
- **Memory hook:** "**Assembly line, not Swiss army knife**": one station, one tool, one job.
- **Don't confuse with:** *Prompt chaining* (fixed steps you designed) vs *[[AI Agent]]* (model chooses steps dynamically) vs *[[Chain of Thought]]* (reasoning in one response).

## 8. Self-check
<details>
<summary>Q1: What's the main advantage of a chain over one big prompt, and the main cost?</summary>

Each step is focused, more accurate and debuggable (you can see where it fails). Cost: more calls, so more latency and orchestration effort.
</details>

<details>
<summary>Q2: Design a 3-step chain to turn raw meeting notes into action items in a ticket system.</summary>

1) Extract decisions and tasks with owner and deadline as JSON. 2) Validate JSON / ask for missing owners. 3) Format each task as a ticket title + description.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
