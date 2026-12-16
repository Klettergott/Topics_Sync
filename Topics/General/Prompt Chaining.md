---
title: Prompt Chaining
aliases: [Chained Prompts, Prompt Pipeline, Multi-Step Prompting, LLM Workflow]
area: General
parent: "[[General]]"
tags: [topic, ai, prompting, workflows]
related: ["[[Prompt Engineering]]", "[[Chain of Thought]]", "[[Few-Shot Prompting]]", "[[AI Agent]]", "[[Context Engineering]]", "[[Hallucination]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Prompt Chaining

> **Core in one line:** Split a big task into steps, each prompt's output feeding the next.

## In one sentence
- **Simple (a 12-year-old gets it):** Instead of asking the AI to do a big job in one go, you give it one small job at a time and pass each result to the next step. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **Precise (expert):** A workflow pattern that decomposes a task into a fixed sequence of [[Large Language Model]] calls, each processing the previous call's output, optionally with programmatic checks ("gates") between steps. ([S1](https://www.anthropic.com/engineering/building-effective-agents))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** A big job is cut into small steps. The AI does step 1, you (or a program) pass its result to step 2, and so on, with a check in between. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **Picture it:** An assembly line. Each station does one job well and hands the part on; a quality check between stations stops faulty parts early.
- **Where you meet it:** Asking a chatbot first for an outline, then for a draft from that outline, then for a review of the draft. ([S2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- *Everyday sentence:* "First I had it list the key points of the article, then write the summary from that list, and it was much better."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** Prompt chaining splits a task into a sequence of steps where each LLM call processes the output of the previous one; it trades latency for accuracy. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **How it works:**
  1. Decompose the task into fixed subtasks (the stations). ([S1](https://www.anthropic.com/engineering/building-effective-agents))
  2. Give each call one focused prompt; pass the previous output in clearly named XML tags such as `<facts>…</facts>`. ([S2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  3. Add gates: code checks (valid JSON? required fields?) before the next station. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
  4. Common chain: generate → review against criteria → refine (self-correction), each a separate call you can log and evaluate. ([S2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- **Key terms:** **workflow** (predefined code paths), **gate**, **sectioning** (parallel independent steps), **evaluator-optimizer** loop. ([S1](https://www.anthropic.com/engineering/building-effective-agents))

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

| Field | Role of the topic there | Why it matters |
|---|---|---|
| Content creation | Outline → draft → edit | Higher quality than one-shot writing |
| Data processing | Extract → validate → transform | Errors caught early at a gate ([S1](https://www.anthropic.com/engineering/building-effective-agents)) |
| IT documentation | Collect config → explain → format as runbook | Each step is checkable |
| AI app design | Predictable workflow vs open-ended agent ([S1](https://www.anthropic.com/engineering/building-effective-agents)) | Easier to debug, test and cost-control |

- *Professional sentence:* "Our report pipeline chains extract → draft → review → revise, with a JSON validation gate after extraction."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** One of the agentic *workflow* patterns, where LLMs and tools are orchestrated through predefined code paths, as opposed to *agents* that direct their own process. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **When to use:** tasks that decompose cleanly into fixed subtasks; you accept extra latency for higher accuracy per step. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **Neighbouring patterns:** parallelization (sectioning independent subtasks, or voting over several runs), evaluator-optimizer (generator + critic loop), routing, orchestrator-workers. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **Current models:** with adaptive thinking and sub-agent orchestration, models handle much multistep reasoning internally; explicit chains remain useful to inspect intermediate outputs or enforce a pipeline structure. ⏳ Dec 2026 ([S2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- **Limits, edge cases, pitfalls:** more calls mean more latency and orchestration; errors propagate down the line without gates; start with the simplest solution and add steps only when needed. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **Other meanings:** none common.

| Related term | How it relates at expert level |
|---|---|
| [[AI Agent]] | Model chooses steps dynamically; chaining fixes them in code ([S1](https://www.anthropic.com/engineering/building-effective-agents)) |
| [[Chain of Thought]] | Reasoning inside one response, not across calls |
| Evaluator-optimizer | A looping chain of generator and critic ([S1](https://www.anthropic.com/engineering/building-effective-agents)) |
| [[Prompt Engineering]] | Each step still needs a well-written prompt ([S2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)) |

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

## 5. Tools & ways to work with it
- **Key question to ask:** "Where does a human expert naturally pause and check between steps? That's where I split."
- **Practical methods & tools:**
  - ❌ `Read this 40-page audit, find all issues, prioritize them and write an email to management.`
  - ✅ Step 1 `List every finding with page number.` → Step 2 `Rate each finding High/Medium/Low with a one-line reason.` → Step 3 `Write a 150-word email to management about the High findings.`
  - In chat, do it manually step by step; in code, use simple scripts or workflow tools and validate structured outputs between steps ([S1](https://www.anthropic.com/engineering/building-effective-agents)).
- **Go deeper:** "Building effective agents" ([S1](https://www.anthropic.com/engineering/building-effective-agents)); Anthropic prompting best practices, chaining section ([S2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)).

## 6. Memorize the core
- **Memory hook:** "**Assembly line, not Swiss army knife**": one station, one tool, one job.
- **Don't confuse with:** *Prompt chaining* (fixed steps you designed) vs *[[AI Agent]]* (model chooses steps dynamically) vs *[[Chain of Thought]]* (reasoning in one response).

## 7. Self-check
<details>
<summary>Q1 (Level 1): What's the main advantage of a chain over one big prompt, and the main cost?</summary>

Each step is focused, more accurate and debuggable (you can see where it fails). Cost: more calls, so more latency and orchestration effort.
</details>

<details>
<summary>Q2 (Level 2): Design a 3-step chain to turn raw meeting notes into action items in a ticket system.</summary>

1) Extract decisions and tasks with owner and deadline as JSON. 2) Validate JSON / ask for missing owners. 3) Format each task as a ticket title + description.
</details>

<details>
<summary>Q3 (Level 3): When would you choose a workflow (chain) over an agent for an IT automation?</summary>

When the steps are known and fixed: a chain is predictable, testable and cheaper; use an agent only for open-ended problems where the number and order of steps can't be known in advance.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | Anthropic Engineering (Dec 2024) | A | Definition, gates, workflows vs agents, other patterns, start simple | 2026-12-16 |
| S2 | [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Anthropic | A | Self-correction chain, XML tags, when chaining is still useful | 2026-12-16 |

**Read further:** S1 is the reference for workflow patterns.

**Source check:** sufficient (2 tier-A sources); unsourced ⚠️ claims: none. Both sources are from one vendor; the pattern is widely used beyond it.

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
