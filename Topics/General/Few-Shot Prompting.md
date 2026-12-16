---
title: Few-Shot Prompting
aliases: [Few-Shot Learning, Multishot Prompting, In-Context Learning, One-Shot Prompting, Zero-Shot Prompting, Examples in Prompts]
area: General
parent: "[[General]]"
tags: [topic, ai, prompting]
related: ["[[Prompt Engineering]]", "[[Large Language Model]]", "[[Chain of Thought]]", "[[Fine-Tuning]]", "[[Context Window]]", "[[Prompt Chaining]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Few-Shot Prompting

> **Core in one line:** Show the model a few example input/output pairs instead of only describing.

## 1. Definition
- **Simple:** Instead of explaining exactly what you want, you show the AI two or three finished examples and let it copy the pattern.
- **Precise:** A [[Prompt Engineering]] technique that places a small number of demonstration input/output pairs in the prompt so the [[Large Language Model]] infers the task, format and style through in-context learning, without changing model weights.
- **Other meanings:**
  - *Zero-shot:* no examples, instructions only. *One-shot:* exactly one example.
  - *Few-shot learning* (ML research): training classifiers from very few labeled samples; related idea, different setting.

## 2. In a sentence
- *Everyday:* "I pasted two of my old LinkedIn posts as examples and the new draft finally sounded like me."
- *Professional:* "Adding four labeled tickets as examples fixed the inconsistent category names in our classifier output."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Data extraction / classification | Examples define labels and format | Consistent, parseable output |
| Writing and tone | Samples of desired voice | Style is easier to show than describe |
| IT helpdesk | Example ticket summaries | Uniform summaries across agents |
| Model selection | Few-shot vs [[Fine-Tuning]] | Few-shot is free and instant; fine-tuning needs data and training |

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

## 5. How it works
```mermaid
flowchart TD
  A["Write the instruction"] --> B["Add 1 example"]
  B --> C["Test on real inputs"]
  C --> D{"Format and tone right?"}
  D -->|no| E["Add 2 to 4 more diverse examples, incl. an edge case"]
  E --> C
  D -->|yes| F["Freeze examples in template"]
```

**Before → after**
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

**Good example rules** (Anthropic docs ⏳ 12/2026): 3 to 5 examples, relevant to real inputs, diverse (cover edge cases so the model doesn't copy one surface pattern), clearly marked with `<example>` tags.

## 6. Tools & ways to work with it
- **Mental model / analogy:** Training a new colleague by handing them three finished reports: "make it look like these."
- **Key question to ask:** "Do my examples vary enough that the model learns the rule, not just copies one example?"
- **Practical methods & tools:** Keep a file of "golden" examples per task; put them in tags; mix positive edge cases; ask the model to generate extra examples, then review them yourself.
- **Go deeper:** Anthropic docs on multishot prompting; OpenAI prompt engineering guide (few-shot section); the GPT-3 paper "Language Models are Few-Shot Learners" (2020).

## 7. Memorize the core
- **Memory hook:** "**Show, don't tell**": like a cooking class where the chef plates three dishes and says "now you."
- **Don't confuse with:** *few-shot prompting* (examples in prompt, no training) vs *[[Fine-Tuning]]* (actual training); *examples* vs *instructions* (if they conflict, models often follow the examples).

## 8. Self-check
<details>
<summary>Q1: What is the difference between zero-shot, one-shot and few-shot?</summary>

Zero examples, exactly one example, and several (typically 2 to 5) examples in the prompt.
</details>

<details>
<summary>Q2: All your examples are short tickets, and the model now truncates long ones. What went wrong?</summary>

The examples weren't diverse; the model picked up "short" as part of the pattern. Add examples with long inputs and outputs.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
