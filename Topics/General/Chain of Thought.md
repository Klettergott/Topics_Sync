---
title: Chain of Thought
aliases: [CoT, Chain-of-Thought Prompting, Step-by-Step Reasoning, Extended Thinking, Adaptive Thinking, Reasoning Models]
area: General
parent: "[[General]]"
tags: [topic, ai, prompting, reasoning]
related: ["[[Prompt Engineering]]", "[[Large Language Model]]", "[[Few-Shot Prompting]]", "[[Prompt Chaining]]", "[[Hallucination]]", "[[Context Window]]", "[[AI Agent]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Chain of Thought

> **Core in one line:** Letting the model reason step by step before giving its final answer.

## In one sentence
- **Simple (a 12-year-old gets it):** Asking the AI to "show its work" like in math class, which makes it make fewer mistakes on hard problems. ([S1](https://arxiv.org/abs/2201.11903))
- **Precise (expert):** A technique in which a [[Large Language Model]] generates a series of intermediate reasoning steps before its final answer, originally elicited by prompting and now built into models as adjustable "thinking". ([S1](https://arxiv.org/abs/2201.11903), [S3](https://platform.claude.com/docs/en/build-with-claude/effort))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** If you ask an AI a tricky question and let it write down its steps first, it gets the answer right more often than when it must answer at once. ([S1](https://arxiv.org/abs/2201.11903), [S2](https://arxiv.org/abs/2205.11916))
- **Picture it:** Scratch paper in an exam. You are allowed to write intermediate steps before filling in the answer sheet, and each step is one link of a chain; skip a link and the chain breaks.
- **Where you meet it:** Chat assistants that show "thinking…" before answering a hard question. ([S3](https://platform.claude.com/docs/en/build-with-claude/effort))
- *Everyday sentence:* "When I asked it to think it through first, it caught its own mistake in the subnet math."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** Generating intermediate reasoning steps before the answer significantly improves performance on multi-step tasks such as arithmetic and logic. ([S1](https://arxiv.org/abs/2201.11903))
- **How it works:**
  1. **Few-shot CoT:** show a few worked examples with their steps in the prompt; the model imitates the scratch-paper style. ([S1](https://arxiv.org/abs/2201.11903))
  2. **Zero-shot CoT:** simply add "Let's think step by step". ([S2](https://arxiv.org/abs/2205.11916))
  3. **Built-in thinking:** current models think in dedicated thinking blocks; you set how much with an effort level. ([S3](https://platform.claude.com/docs/en/build-with-claude/effort))
  4. **Structured CoT:** ask for reasoning in `<thinking>` tags and the answer in `<answer>` tags so code can strip the reasoning. ⚠️ unsourced (common pattern)
- **Key terms:** **few-shot / zero-shot**, **reasoning tokens**, **effort**, **faithfulness** (does the written reasoning match what drove the answer?).

```mermaid
timeline
  title From prompt trick to built-in feature
  2022 : Chain-of-thought prompting with few-shot exemplars
       : Zero-shot "Let's think step by step"
  2025 : Study shows written reasoning is often unfaithful
  2026 : Adaptive thinking controlled by effort levels
```

| Field | Role of the topic there | Why it matters |
|---|---|---|
| Math, subnetting, calculations | Step-by-step working ([S1](https://arxiv.org/abs/2201.11903)) | Fewer arithmetic and logic slips |
| Troubleshooting | Hypothesis → check → conclusion | Better root-cause analysis |
| Coding agents | Planning before editing | Fewer wrong or half-done changes |
| Cost / latency | Lower effort saves tokens, latency and cost ([S3](https://platform.claude.com/docs/en/build-with-claude/effort)) | Use more thinking only where accuracy is worth it |

- *Professional sentence:* "We run the incident root-cause step at high effort so the model reasons through the logs before proposing a fix."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** Chain-of-thought prompting supplies "a series of intermediate reasoning steps" as exemplars; with eight exemplars a 540B-parameter model reached state-of-the-art accuracy on GSM8K, surpassing fine-tuned GPT-3 with a verifier. ([S1](https://arxiv.org/abs/2201.11903))
- **Zero-shot result:** "Let's think step by step" raised text-davinci-002 from 17.7% to 78.7% on MultiArith and from 10.4% to 40.7% on GSM8K. ([S2](https://arxiv.org/abs/2205.11916))
- **Built-in control (Claude):** `output_config.effort` with levels `low`, `medium`, `high`, `xhigh`, `max` (model-dependent); effort steers how often and how deeply the model thinks in adaptive mode and is a behavioural signal, not a strict token budget. ⏳ Dec 2026 ([S3](https://platform.claude.com/docs/en/build-with-claude/effort))
- **Faithfulness:** when models used a hint, they mentioned it in their reasoning only 25% (Claude 3.7 Sonnet) and 39% (DeepSeek R1) of the time; written reasoning is not a reliable window into the model's process. ([S4](https://www.anthropic.com/research/reasoning-models-dont-say-think))
- **Limits, edge cases, pitfalls:** CoT fixes reasoning slips, not missing knowledge; reviewing summarized thinking helps spot faulty assumptions ([S5](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)); `low` effort suits simple or speed-sensitive tasks such as sub-agents, while shallow reasoning on hard problems calls for raising effort ([S3](https://platform.claude.com/docs/en/build-with-claude/effort)).
- **Other meanings:** *extended / adaptive thinking* — vendor names for built-in CoT. ([S3](https://platform.claude.com/docs/en/build-with-claude/effort))

| Related term | How it relates at expert level |
|---|---|
| [[Few-Shot Prompting]] | Original CoT used few-shot exemplars ([S1](https://arxiv.org/abs/2201.11903)) |
| [[Prompt Chaining]] | Steps across separate calls instead of inside one response |
| [[Hallucination]] | CoT does not supply missing facts ([S5](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)) |
| Reasoning models | Models with built-in, effort-controlled thinking ([S3](https://platform.claude.com/docs/en/build-with-claude/effort)) |
| CoT faithfulness | Whether stated reasoning reflects actual computation ([S4](https://www.anthropic.com/research/reasoning-models-dont-say-think)) |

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

## 5. Tools & ways to work with it
- **Key question to ask:** "Does this task need several dependent steps, or is it a one-hop answer?"
- **Practical methods & tools:**
  - ❌ `How many usable hosts does 10.0.0.0/27 have?` (fast answer, sometimes wrong)
  - ✅ `Work out how many usable hosts 10.0.0.0/27 has. Show the calculation, then give the final number on its own line.` → 2^5 = 32 addresses − 2 = **30**
  - Raise or lower effort in the API instead of hand-scripting steps on current models ([S3](https://platform.claude.com/docs/en/build-with-claude/effort)); skip extra thinking for lookups, formatting and short rewrites.
- **Go deeper:** Wei et al. 2022 ([S1](https://arxiv.org/abs/2201.11903)); Kojima et al. 2022 ([S2](https://arxiv.org/abs/2205.11916)); Anthropic's faithfulness study ([S4](https://www.anthropic.com/research/reasoning-models-dont-say-think)).

## 6. Memorize the core
- **Memory hook:** "**Scratch paper before the answer sheet.**" Picture a chain where each link is one reasoning step; skip a link and the chain breaks.
- **Don't confuse with:** *Chain of Thought* (steps inside one response) vs *[[Prompt Chaining]]* (several separate prompts); *visible reasoning* vs *true internal process* (see faithfulness, Level 3).

## 7. Self-check
<details>
<summary>Q1 (Level 1): Why does "show your work" help an AI on a subnetting question?</summary>

Writing intermediate steps lets it build the answer link by link instead of guessing the final number in one jump, so fewer slips.
</details>

<details>
<summary>Q2 (Level 2): CoT didn't stop the model from inventing a CLI flag. Why not?</summary>

CoT fixes reasoning errors, not missing knowledge. Give it the documentation and permission to say it doesn't know.
</details>

<details>
<summary>Q3 (Level 3): On a current Claude model, what's the preferred way to get more careful reasoning, and why shouldn't you trust the shown reasoning blindly?</summary>

Raise `output_config.effort` (adaptive thinking) instead of scripting steps; studies show models often omit what actually drove their answer, so the reasoning text may be unfaithful.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) | Wei et al. (arXiv 2022) | A | Definition, few-shot CoT, GSM8K result | 2026-12-16 |
| S2 | [Large Language Models are Zero-Shot Reasoners](https://arxiv.org/abs/2205.11916) | Kojima et al. (arXiv 2022) | A | "Let's think step by step", benchmark gains | 2026-12-16 |
| S3 | [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) | Anthropic | A | Effort parameter, levels, adaptive thinking, when to lower effort | 2026-12-16 |
| S4 | [Reasoning models don't always say what they think](https://www.anthropic.com/research/reasoning-models-dont-say-think) | Anthropic Research (Apr 2025) | A | CoT faithfulness figures | 2026-12-16 |
| S5 | [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) | Anthropic | A | Reviewing thinking to find faulty assumptions | 2026-12-16 |

**Read further:** S2 is the shortest way into the idea, S1 the classic paper, S4 the essential caveat.

**Source check:** sufficient; unsourced ⚠️ claims: `<thinking>`/`<answer>` tag pattern (non-critical).

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
