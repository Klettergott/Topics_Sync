---
title: Few-Shot Prompting
aliases: [Few-Shot Learning, Multishot Prompting, In-Context Learning, One-Shot Prompting, Zero-Shot Prompting, Examples in Prompts]
area: General
parent: "[[General]]"
tags: [topic, ai, prompting]
related: ["[[Prompt Engineering]]", "[[Large Language Model]]", "[[Chain of Thought]]", "[[Fine-Tuning]]", "[[Context Window]]", "[[Prompt Chaining]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Few-Shot Prompting

> **Core in one line:** Show the model a few example input/output pairs instead of only describing.

## In one sentence
- **Simple (a 12-year-old gets it):** Instead of explaining exactly what you want, you show the AI two or three finished examples and let it copy the pattern. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- **Precise (expert):** A [[Prompt Engineering]] technique that places a small number of demonstrations in the prompt so the [[Large Language Model]] infers task, format and style in context, without any gradient updates to its weights. ([S2](https://arxiv.org/abs/2005.14165), [S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** Some things are easier to show than to describe. You give the AI a few finished examples, and it produces new answers in the same style and format. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- **Picture it:** Training a new colleague by handing them three finished reports and saying "make it look like these." Like a cooking class where the chef plates three dishes and says "now you."
- **Where you meet it:** Pasting two of your old posts into a chat so the AI writes the next one in your voice. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- *Everyday sentence:* "I pasted two of my old LinkedIn posts as examples and the new draft finally sounded like me."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** Few-shot (or multishot) prompting adds a few well-crafted examples to the prompt; examples are one of the most reliable ways to steer output format, tone and structure. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- **How it works:**
  1. Write the instruction, then add examples that mirror the real use case (the finished reports). ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  2. Make them diverse, covering edge cases, so the model learns the rule instead of copying one surface pattern. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  3. Wrap them in `<example>` tags (several in `<examples>`) so they are not mistaken for instructions. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  4. Use 3–5 examples for best results; the model can also review your examples or generate more. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- **Key terms:** **zero-shot** (instructions only), **one-shot** (one example), **few-shot** (several), **in-context learning** (learning from the prompt, no training). ([S2](https://arxiv.org/abs/2005.14165))

```mermaid
flowchart TD
  A["Write the instruction"] --> B["Add 1 example"]
  B --> C["Test on real inputs"]
  C --> D{"Format and tone right?"}
  D -->|no| E["Add 2 to 4 more diverse examples, incl. an edge case"]
  E --> C
  D -->|yes| F["Freeze examples in template"]
```

| Field | Role of the topic there | Why it matters |
|---|---|---|
| Data extraction / classification | Examples define labels and format ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)) | Consistent, parseable output |
| Writing and tone | Samples of desired voice ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)) | Style is easier to show than describe |
| IT helpdesk | Example ticket summaries | Uniform summaries across agents |
| Model adaptation | Few-shot vs [[Fine-Tuning]]: no weight updates needed ([S2](https://arxiv.org/abs/2005.14165)) | Few-shot is instant; fine-tuning needs data and training |

- *Professional sentence:* "Adding four labeled tickets as examples fixed the inconsistent category names in our classifier output."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** In-context learning where the model is conditioned on a natural-language task description plus K demonstrations and applied "without any gradient updates or fine-tuning"; popularized by GPT-3 (175B parameters). ([S2](https://arxiv.org/abs/2005.14165))
- **Mechanics in detail:** examples steer format, tone and structure more reliably than descriptions; in reasoning models, worked examples (problem, method, answer) also shape how the model approaches similar problems in its thinking. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- **Few-shot + reasoning:** chain-of-thought prompting originally used few-shot exemplars that include the reasoning steps. ([S3](https://arxiv.org/abs/2201.11903))
- **Limits, edge cases, pitfalls:** non-diverse examples teach unintended patterns (all-short examples → truncated long answers) ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)); examples cost context tokens on every call; if examples and instructions conflict, outputs tend to follow the examples. ⚠️ unsourced
- **Other meanings:** *few-shot learning* (ML research): training classifiers from very few labeled samples; related idea, different setting. ⚠️ unsourced

| Related term | How it relates at expert level |
|---|---|
| [[Prompt Engineering]] | Parent discipline; examples are one of its main levers ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)) |
| [[Chain of Thought]] | Few-shot exemplars with reasoning steps ([S3](https://arxiv.org/abs/2201.11903)) |
| [[Fine-Tuning]] | Changes weights; few-shot does not ([S2](https://arxiv.org/abs/2005.14165)) |
| [[Context Window]] | Examples consume window space on every request |
| [[Large Language Model]] | In-context learning emerged with scale ([S2](https://arxiv.org/abs/2005.14165)) |

## 4. Relation map
```mermaid
graph LR
  A["Few-Shot Prompting"]
  B["Zero-Shot Prompting"] -->|adds examples to become| A
  A -->|is a technique of| C["Prompt Engineering"]
  A -->|uses| D["In-context learning of the LLM"]
  A -->|can combine with| E["Chain of Thought"]
  A -->|alternative to| F["Fine-Tuning"]
  A -->|consumes| G["Context Window tokens"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Prompt Engineering]] | Parent | Few-shot is one of its core techniques |
| [[Large Language Model]] | Prerequisite | In-context learning is an emergent LLM ability |
| [[Chain of Thought]] | Relative | Examples can include worked reasoning ("few-shot CoT") |
| [[Fine-Tuning]] | Alternative | Bakes examples into weights; few-shot keeps them in the prompt |
| [[Context Window]] | Relative | Every example costs tokens on every request |
| [[Prompt Chaining]] | Relative | Each step in a chain can have its own examples |

## 5. Tools & ways to work with it
- **Key question to ask:** "Do my examples vary enough that the model learns the rule, not just copies one example?"
- **Practical methods & tools:**
  - ❌ *Zero-shot:* `Classify this ticket by priority.` → varying labels ("High", "urgent", "P1"…)
  - ✅ *Few-shot:*
```text
Classify each ticket as P1, P2 or P3.
<examples>
<example>Ticket: "Whole site can't reach the internet" → P1</example>
<example>Ticket: "One user's mouse is laggy" → P3</example>
<example>Ticket: "Shared drive slow for the finance team" → P2</example>
</examples>
Ticket: "{{ticket}}" →
```
  - Keep a file of "golden" examples per task; ask the model to check them for relevance and diversity ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)).
- **Go deeper:** Anthropic prompting best practices, examples section ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)); the GPT-3 paper ([S2](https://arxiv.org/abs/2005.14165)).

## 6. Memorize the core
- **Memory hook:** "**Show, don't tell**": like a cooking class where the chef plates three dishes and says "now you."
- **Don't confuse with:** *few-shot prompting* (examples in prompt, no training) vs *[[Fine-Tuning]]* (actual training); *examples* vs *instructions*.

## 7. Self-check
<details>
<summary>Q1 (Level 1): What is the difference between zero-shot, one-shot and few-shot?</summary>

Zero examples, exactly one example, and several (typically 3 to 5) examples in the prompt.
</details>

<details>
<summary>Q2 (Level 2): All your examples are short tickets, and the model now truncates long ones. What went wrong?</summary>

The examples weren't diverse; the model picked up "short" as part of the pattern. Add examples with long inputs and outputs.
</details>

<details>
<summary>Q3 (Level 3): Why is few-shot prompting called "learning" even though the model's weights never change?</summary>

The model adapts its behaviour from demonstrations in the context at inference time (in-context learning); GPT-3 showed this works without gradient updates.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Anthropic | A | Examples steer format/tone, relevant + diverse + tagged, 3–5 examples, worked examples in thinking | 2026-12-16 |
| S2 | [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) | Brown et al. (arXiv 2020) | A | Zero/one/few-shot, in-context learning without gradient updates | 2026-12-16 |
| S3 | [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) | Wei et al. (arXiv 2022) | A | Few-shot exemplars with reasoning | 2026-12-16 |

**Read further:** S1 for practical rules, S2 for where the idea comes from.

**Source check:** sufficient; unsourced ⚠️ claims: examples-vs-instructions conflict, ML "few-shot learning" meaning (both non-critical).

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
