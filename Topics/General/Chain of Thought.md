---
title: Chain of Thought
aliases: [CoT, Chain-of-Thought Prompting, Step-by-Step Reasoning, Extended Thinking, Adaptive Thinking, Reasoning Models]
area: General
parent: "[[General]]"
tags: [topic, ai, prompting, reasoning]
related: ["[[Prompt Engineering]]", "[[Large Language Model]]", "[[Few-Shot Prompting]]", "[[Prompt Chaining]]", "[[Hallucination]]", "[[Context Window]]", "[[AI Agent]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Chain of Thought

> **Core in one line:** Letting the model reason step by step before giving its final answer.

## 1. Definition
- **Simple:** Asking the AI to "show its work" like in math class, which makes it make fewer mistakes on hard problems.
- **Precise:** A prompting technique, now largely built into "reasoning models", in which the [[Large Language Model]] generates intermediate reasoning tokens before the final answer, improving accuracy on multi-step tasks such as math, logic, planning and debugging.
- **Other meanings:**
  - *Extended / adaptive thinking:* vendor features where the model reasons in dedicated hidden or summarized "thinking" blocks; the built-in form of CoT.

## 2. In a sentence
- *Everyday:* "When I asked it to think it through first, it caught its own mistake in the subnet math."
- *Professional:* "We run the incident root-cause step at high effort so the model reasons through the logs before proposing a fix."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Math, subnetting, calculations | Step-by-step working | Fewer arithmetic and logic slips |
| Troubleshooting | Hypothesis → check → conclusion | Better root-cause analysis |
| Coding agents | Planning before editing | Fewer wrong or half-done changes |
| Cost / latency | More thinking = more tokens | Use only where accuracy gain is worth it |

## 4. Relation map
```mermaid
graph LR
  A["Chain of Thought"]
  B["Large Language Model"] -->|capability of| A
  A -->|technique of| C["Prompt Engineering"]
  A -->|built in as| D["Reasoning models and thinking effort"]
  A -->|combine with| E["Few-Shot Prompting"]
  A -->|split across prompts becomes| F["Prompt Chaining"]
  A -->|reduces| G["Hallucination"]
  A -->|consumes| H["Context Window tokens"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Prompt Engineering]] | Parent | CoT is one of its classic techniques |
| [[Few-Shot Prompting]] | Relative | Examples that include reasoning = few-shot CoT |
| [[Prompt Chaining]] | Relative | CoT reasons within one response; chaining splits work across calls |
| [[Hallucination]] | Opposite (it fights) | Reasoning helps on logic errors, not on missing facts |
| [[AI Agent]] | Next step | Agents interleave thinking with tool calls |
| [[Context Window]] | Relative | Thinking tokens count toward limits and cost |

## 5. How it works
```mermaid
timeline
  title From prompt trick to built-in feature
  2022 : Chain-of-thought prompting paper, few-shot reasoning examples
       : "Let's think step by step" zero-shot CoT
  2024 : Dedicated reasoning models, e.g. OpenAI o1
  2025 : Extended thinking with token budgets in Claude
  2026 : Adaptive thinking with effort levels as the default
```

Three ways to get reasoning ⏳ 12/2026:
1. **Built-in thinking (preferred on current models):** set effort / reasoning level (e.g. Claude `output_config.effort`: low → max). The model decides how much to think.
2. **Plain prompt:** "Think this through carefully before answering." Anthropic notes general instructions often beat a hand-written step list.
3. **Structured CoT:** ask for reasoning in `<thinking>` tags and the answer in `<answer>` tags, so your code can strip the reasoning.

**Before → after**
- ❌ `How many usable hosts does 10.0.0.0/27 have?` (fast answer, sometimes wrong)
- ✅ `Work out how many usable hosts 10.0.0.0/27 has. Show the calculation, then give the final number on its own line.` → 2^5 = 32 addresses − 2 = **30**

**When not to:** simple lookups, formatting, short rewrites; extra thinking only adds latency and cost. Anthropic suggests "When in doubt, respond directly" or lower effort against overthinking.

## 6. Tools & ways to work with it
- **Mental model / analogy:** Scratch paper in an exam: you get the answer right more often when you're allowed to write down intermediate steps.
- **Key question to ask:** "Does this task need several dependent steps, or is it a one-hop answer?"
- **Practical methods & tools:** Effort/reasoning settings in APIs; "show your calculation" in chat; ask the model to double-check its answer against the requirements before finishing.
- **Go deeper:** Wei et al. 2022 "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"; Kojima et al. 2022 "Large Language Models are Zero-Shot Reasoners"; vendor docs on thinking/reasoning.

## 7. Memorize the core
- **Memory hook:** "**Scratch paper before the answer sheet.**" Picture a chain where each link is one reasoning step; skip a link and the chain breaks.
- **Don't confuse with:** *Chain of Thought* (steps inside one response) vs *[[Prompt Chaining]]* (several separate prompts); *visible reasoning* vs *true internal process* ⚠️ the written reasoning is not guaranteed to faithfully reflect how the model reached the answer.

## 8. Self-check
<details>
<summary>Q1: On a current reasoning model, what's the preferred way to get more careful reasoning?</summary>

Raise the effort/reasoning setting (or use adaptive thinking) instead of hand-scripting steps; optionally add "think carefully" in the prompt.
</details>

<details>
<summary>Q2: CoT didn't stop the model from inventing a CLI flag. Why not?</summary>

CoT fixes reasoning errors, not missing knowledge. Give it the documentation and permission to say it doesn't know.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
