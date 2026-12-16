---
title: Fine-Tuning
aliases: [Fine Tuning, Finetuning, Model Fine-Tuning, LoRA, Supervised Fine-Tuning, SFT]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, training]
related: ["[[Large Language Model]]", "[[Prompt Engineering]]", "[[Few-Shot Prompting]]", "[[Retrieval-Augmented Generation]]", "[[RLHF]]", "[[Hallucination]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Fine-Tuning

> **Core in one line:** Further training a pretrained model on your own examples to specialize it.

## In one sentence
- **Simple (a 12-year-old gets it):** Taking an AI that already knows a lot and giving it extra lessons with your own examples, so it gets better at one specific job. ([S3](https://developers.openai.com/api/docs/guides/model-optimization))
- **Precise (expert):** Continued training of a pretrained [[Large Language Model]] on a smaller task-specific dataset, updating all weights or only a small set of extra parameters (parameter-efficient methods such as LoRA), to change behaviour, format or domain performance. ([S3](https://developers.openai.com/api/docs/guides/model-optimization), [S2](https://huggingface.co/docs/peft/index))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** A general AI model is trained further with many examples of one task, so that it does that task well without long instructions every time. ([S3](https://developers.openai.com/api/docs/guides/model-optimization))
- **Picture it:** Prompting is briefing a contractor every morning; fine-tuning is sending them on a training course so they work your way by default. The course changes their habits, but it is a poor way to teach them today's prices.
- **Where you meet it:** Chat assistants themselves are the result of fine-tuning a raw text predictor on example answers and human feedback. ([S4](https://arxiv.org/abs/2203.02155))
- *Everyday sentence:* "Instead of fine-tuning, I just gave it three examples, which was enough."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** Training a pretrained model further on example inputs and correct outputs (supervised fine-tuning) or on preferred vs rejected outputs (preference optimization). ([S3](https://developers.openai.com/api/docs/guides/model-optimization))
- **How it works:**
  1. Build evals first and try prompting; it may be all you need. ([S3](https://developers.openai.com/api/docs/guides/model-optimization))
  2. Collect high-quality examples of the task (the course material). ([S3](https://developers.openai.com/api/docs/guides/model-optimization))
  3. Train: full fine-tuning, or a parameter-efficient method that trains only a few extra parameters. ([S2](https://huggingface.co/docs/peft/index))
  4. Evaluate against the baseline; deploy only if it beats prompting. ([S3](https://developers.openai.com/api/docs/guides/model-optimization))
- **Key terms:** **SFT** (supervised fine-tuning), **DPO** (direct preference optimization), **PEFT / LoRA** (parameter-efficient methods), **evals** (test sets that measure quality).

```mermaid
flowchart TD
  A["Define narrow task and success metric"] --> B["Try prompting and RAG first"]
  B --> C{"Good enough?"}
  C -->|yes| D["Stop, no fine-tuning needed"]
  C -->|no| E["Collect quality examples"]
  E --> F["Train: full or LoRA adapter on base model"]
  F --> G["Evaluate on held-out test set"]
  G --> H{"Better than prompting?"}
  H -->|no| E
  H -->|yes| I["Deploy and monitor, retrain when data drifts"]
```

| Goal | Best first tool |
|---|---|
| Follow a format / tone | [[Prompt Engineering]] + [[Few-Shot Prompting]] |
| Answer from company docs or changing facts | [[Retrieval-Augmented Generation]]; updating knowledge stored in weights is hard ([S5](https://arxiv.org/abs/2005.11401)) |
| High-volume narrow task, cut cost/latency | Fine-tune a smaller model: shorter prompts, cheaper model ([S3](https://developers.openai.com/api/docs/guides/model-optimization)) |
| More examples than fit in one context window | Fine-tuning ([S3](https://developers.openai.com/api/docs/guides/model-optimization)) |

- *Professional sentence:* "We fine-tuned a small open model on 5,000 labeled tickets; it now classifies as well as the big model at a fraction of the cost."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** Gradient-based continued training of a pretrained model on a downstream dataset; methods include supervised fine-tuning, direct preference optimization and vision fine-tuning. ([S3](https://developers.openai.com/api/docs/guides/model-optimization))
- **LoRA:** freezes the pretrained weights and injects trainable low-rank decomposition matrices; versus full fine-tuning of GPT-3 175B it cuts trainable parameters about 10,000× and GPU memory about 3×, with no extra inference latency. ([S1](https://arxiv.org/abs/2106.09685))
- **PEFT:** a family of methods that fine-tune only a small number of extra parameters, cutting compute and storage while approaching full fine-tuning quality. ([S2](https://huggingface.co/docs/peft/index))
- **Post-training at providers:** assistants are built by SFT followed by RLHF; a 1.3B InstructGPT model was preferred over 175B GPT-3. ([S4](https://arxiv.org/abs/2203.02155))
- **Availability:** OpenAI lists fine-tuning methods but states they are being wound down, with new jobs only for eligible existing customers until 15 Dec 2026; open-weight models remain tunable with PEFT. ⏳ Dec 2026 ([S3](https://developers.openai.com/api/docs/guides/model-optimization), [S2](https://huggingface.co/docs/peft/index))
- **Limits, edge cases, pitfalls:** knowledge in weights is hard to update or trace to a source, so fine-tuning is a poor fact store ([S5](https://arxiv.org/abs/2005.11401)); every retrain costs data, compute and evaluation.
- **Other meanings:** *fine-tuning* (general): small adjustments to optimize anything, e.g. "fine-tuning the firewall rules". ⚠️ unsourced

| Related term | How it relates at expert level |
|---|---|
| [[RLHF]] | Preference-based post-training after SFT ([S4](https://arxiv.org/abs/2203.02155)) |
| LoRA / PEFT | Parameter-efficient fine-tuning methods ([S1](https://arxiv.org/abs/2106.09685), [S2](https://huggingface.co/docs/peft/index)) |
| [[Retrieval-Augmented Generation]] | Non-parametric memory for facts ([S5](https://arxiv.org/abs/2005.11401)) |
| [[Few-Shot Prompting]] | In-context alternative with no weight changes |
| Evals | Required baseline before and after training ([S3](https://developers.openai.com/api/docs/guides/model-optimization)) |

## 4. Relation map
```mermaid
graph LR
  A["Fine-Tuning"]
  B["Large Language Model"] -->|pretrained base for| A
  C["Few-Shot Prompting"] -->|lighter alternative to| A
  D["Prompt Engineering"] -->|try first before| A
  E["Retrieval-Augmented Generation"] -->|better for adding facts than| A
  A -->|related training stage| F["RLHF"]
  A -->|does not reliably fix| G["Hallucination"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Large Language Model]] | Prerequisite | You fine-tune an existing pretrained model |
| [[Prompt Engineering]] | Alternative (try first) | Changes input, not weights; instant and cheap |
| [[Few-Shot Prompting]] | Alternative | Examples in prompt vs examples baked into weights |
| [[Retrieval-Augmented Generation]] | Alternative | RAG = knowledge; fine-tuning = behavior/style |
| [[RLHF]] | Relative | Preference-based post-training; SFT usually comes first |
| [[Hallucination]] | Relative | Fine-tuning on facts doesn't reliably stop invention |

## 5. Tools & ways to work with it
- **Key question to ask:** "Have I proven that prompting plus examples plus retrieval can't do this?" ([S3](https://developers.openai.com/api/docs/guides/model-optimization))
- **Practical methods & tools:** Hugging Face PEFT ([S2](https://huggingface.co/docs/peft/index)); vendor fine-tuning APIs where still offered ([S3](https://developers.openai.com/api/docs/guides/model-optimization)); eval sets before and after.
- **Go deeper:** the LoRA paper ([S1](https://arxiv.org/abs/2106.09685)); PEFT docs ([S2](https://huggingface.co/docs/peft/index)); OpenAI's model optimization guide ([S3](https://developers.openai.com/api/docs/guides/model-optimization)).

## 6. Memorize the core
- **Memory hook:** "**RAG for facts, fine-tune for form.**" Picture a chef: RAG hands them the day's fresh ingredients, fine-tuning trains their cooking style.
- **Don't confuse with:** *fine-tuning* (updates weights) vs *[[Few-Shot Prompting]]* (prompt only) vs *[[Prompt Caching]]* (cost optimization, no learning); *pretraining* (huge, general) vs *fine-tuning* (small, specific).

## 7. Self-check
<details>
<summary>Q1 (Level 1): Why is fine-tuning usually a poor way to give a model your company's current product prices?</summary>

Prices change, so the model gets stale; knowledge stored in weights is hard to update and trace; RAG retrieves the current price at query time.
</details>

<details>
<summary>Q2 (Level 2): What should you build before you fine-tune, and why?</summary>

An eval set with realistic inputs, to get a prompting baseline; fine-tuning is only worth it if it measurably beats that baseline.
</details>

<details>
<summary>Q3 (Level 3): What does LoRA change compared to full fine-tuning?</summary>

It freezes the base weights and trains small low-rank adapter matrices, cutting trainable parameters and memory dramatically, with no added inference latency; adapters can be swapped.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) | Hu et al. (arXiv 2021) | A | LoRA mechanism and savings | 2026-12-16 |
| S2 | [PEFT](https://huggingface.co/docs/peft/index) | Hugging Face | B | Parameter-efficient fine-tuning | 2026-12-16 |
| S3 | [Model optimization](https://developers.openai.com/api/docs/guides/model-optimization) | OpenAI | A | Evals first, when to fine-tune, SFT/DPO/vision, wind-down notice | 2026-12-16 |
| S4 | [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) | Ouyang et al. (arXiv 2022) | A | SFT + RLHF post-training | 2026-12-16 |
| S5 | [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) | Lewis et al. (arXiv 2020) | A | Limits of knowledge in parameters | 2026-12-16 |

**Read further:** S3 for the decision process, S1 for the technique most people use today.

**Source check:** sufficient; unsourced ⚠️ claims: general meaning (non-critical). Note: vendor availability is changing quickly (⏳).

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
