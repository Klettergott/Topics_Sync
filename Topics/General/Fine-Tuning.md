---
title: Fine-Tuning
aliases: [Fine Tuning, Finetuning, Model Fine-Tuning, LoRA, Supervised Fine-Tuning, SFT]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, training]
related: ["[[Large Language Model]]", "[[Prompt Engineering]]", "[[Few-Shot Prompting]]", "[[Retrieval-Augmented Generation]]", "[[RLHF]]", "[[Hallucination]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Fine-Tuning

> **Core in one line:** Further training a pretrained model on your own examples to specialize it.

## 1. Definition
- **Simple:** Taking an AI that already knows a lot and giving it extra lessons with your own examples, so it gets better at one specific job.
- **Precise:** Continued training of a pretrained [[Large Language Model]] on a smaller, task-specific dataset (e.g. input/output pairs), updating all or a subset of its weights (parameter-efficient methods such as LoRA) to change its behavior, format or domain performance.
- **Other meanings:**
  - *Fine-tuning* (general): small adjustments to optimize anything, e.g. "fine-tuning the firewall rules".

## 2. In a sentence
- *Everyday:* "Instead of fine-tuning, I just gave it three examples, which was enough."
- *Professional:* "We fine-tuned a small open model on 5,000 labeled tickets; it now classifies as well as the big model at a fraction of the cost."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| ML engineering | Specializing open-weight models | Cheaper/faster small models for narrow tasks |
| Enterprise AI | Consistent style, format, classification | Shorter prompts, more consistent output |
| Model providers | SFT and [[RLHF]] as post-training | How base models become assistants |
| Cost / ops | Training + hosting + retraining effort | Often not worth it vs prompting/RAG |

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

## 5. How it works
```mermaid
flowchart TD
  A["Define narrow task and success metric"] --> B["Try prompting and RAG first"]
  B --> C{"Good enough?"}
  C -->|yes| D["Stop, no fine-tuning needed"]
  C -->|no| E["Collect hundreds to thousands of quality examples"]
  E --> F["Train: full or LoRA adapter on base model"]
  F --> G["Evaluate on held-out test set"]
  G --> H{"Better than prompting?"}
  H -->|no| E
  H -->|yes| I["Deploy and monitor, retrain when data drifts"]
```

**When to choose what**
| Goal | Best first tool |
|---|---|
| Follow a format / tone | [[Prompt Engineering]] + [[Few-Shot Prompting]] |
| Answer from company docs | [[Retrieval-Augmented Generation]] |
| High-volume narrow task, cut cost/latency | Fine-tune a smaller model |
| Teach new, changing facts | RAG (fine-tuning gets stale) |

- **LoRA** trains small adapter matrices instead of all weights: far less GPU memory, swappable adapters.
- **Availability** ⏳ 12/2026: fine-tuning options for the newest frontier models differ by vendor and are limited for some; open-weight models (Llama, Mistral, Qwen etc.) are fully tunable. Check current vendor docs.

## 6. Tools & ways to work with it
- **Mental model / analogy:** Prompting is briefing a contractor each time; fine-tuning is sending them to a training course so they work your way by default.
- **Key question to ask:** "Have I proven that prompting plus examples plus retrieval can't do this?"
- **Practical methods & tools:** Hugging Face Transformers/PEFT, Unsloth, vendor fine-tuning APIs, eval sets before and after.
- **Go deeper:** Hugging Face course and PEFT docs; LoRA paper (Hu et al., 2021); vendor fine-tuning guides.

## 7. Memorize the core
- **Memory hook:** "**RAG for facts, fine-tune for form.**" Picture a chef: RAG hands them the day's fresh ingredients, fine-tuning trains their cooking style.
- **Don't confuse with:** *fine-tuning* (updates weights) vs *[[Few-Shot Prompting]]* (prompt only) vs *[[Prompt Caching]]* (cost optimization, no learning); *pretraining* (huge, general) vs *fine-tuning* (small, specific).

## 8. Self-check
<details>
<summary>Q1: Why is fine-tuning usually a poor way to give a model your company's current product prices?</summary>

Prices change, so the model gets stale; fine-tuning doesn't reliably store exact facts; RAG retrieves the current price at query time.
</details>

<details>
<summary>Q2: What does LoRA change compared to full fine-tuning?</summary>

It freezes the base weights and trains small low-rank adapter matrices, so it's cheaper in memory and storage, and adapters can be swapped.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
