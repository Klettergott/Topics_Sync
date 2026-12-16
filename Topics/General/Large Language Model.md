---
title: Large Language Model
aliases: [LLM, LLMs, Large Language Models, Foundation Model, Language Model]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models]
related: ["[[Transformer]]", "[[Tokenization]]", "[[Context Window]]", "[[Prompt Engineering]]", "[[Fine-Tuning]]", "[[RLHF]]", "[[Hallucination]]", "[[Retrieval-Augmented Generation]]", "[[AI Agent]]", "[[Claude]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Large Language Model

> **Core in one line:** A huge neural network trained to predict the next token of text.

## In one sentence
- **Simple (a 12-year-old gets it):** A computer program that has read an enormous amount of text and learned to continue any text you give it, so it can answer, write and explain. ([S2](https://arxiv.org/abs/2005.14165))
- **Precise (expert):** A [[Transformer]] neural network with billions of parameters, pretrained as an autoregressive (next-token) language model on large text corpora and then post-trained, e.g. with supervised fine-tuning and [[RLHF]], to follow instructions. ([S1](https://arxiv.org/abs/1706.03762), [S2](https://arxiv.org/abs/2005.14165), [S3](https://arxiv.org/abs/2203.02155))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** An LLM learned from huge amounts of text which word piece usually comes next. When you type a question, it writes the answer one small piece at a time, each time picking a likely next piece. ([S2](https://arxiv.org/abs/2005.14165))
- **Picture it:** An extremely well-read autocomplete. Like the word suggestions on your phone keyboard, but trained on a library's worth of text: it predicts what *sounds right*, it does not look things up.
- **Where you meet it:** Chat assistants such as Claude, ChatGPT or Gemini, and the "AI" buttons in office and coding tools. ⚠️ unsourced (product list)
- *Everyday sentence:* "The chatbot on the support page is just an LLM with the company FAQ in its prompt."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** A large neural language model that generates text autoregressively, one [[Tokenization|token]] at a time, conditioned on everything before it. ([S2](https://arxiv.org/abs/2005.14165))
- **How it works:**
  1. **Pretraining:** the model reads very large text corpora and learns to predict the next token; GPT-3, for example, has 175 billion parameters. This is where the "well-read" part of the autocomplete comes from. ([S2](https://arxiv.org/abs/2005.14165))
  2. **Post-training:** supervised fine-tuning on example answers, then reinforcement learning from human feedback ([[RLHF]]), turn the text-continuer into an assistant that follows instructions. ([S3](https://arxiv.org/abs/2203.02155))
  3. **Inference:** your prompt is split into tokens; the model computes next-token probabilities, picks one, appends it and repeats until it stops. ([S2](https://arxiv.org/abs/2005.14165))
  4. **No live memory:** the model only "sees" what is in the current [[Context Window]], its working memory; chat apps resend the conversation history each turn. ([S4](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- **Key terms:** **parameters** (learned weights), [[Tokenization|tokens]] (text pieces), [[Context Window]] (working memory per request), **knowledge cutoff** (date after which the model has no reliable knowledge).

```mermaid
flowchart TD
  A["Prompt text"] --> B["Tokenizer splits text into tokens"]
  B --> C["Transformer layers compute next-token probabilities"]
  C --> D["Pick one token"]
  D --> E{"Stop token or limit reached?"}
  E -->|no, append token| C
  E -->|yes| F["Detokenize into answer text"]
```

| Field | Role of the topic there | Why it matters |
|---|---|---|
| Software development | Code generation, review, coding agents | Speeds up routine code; output still needs review and tests |
| IT operations | Log analysis, scripting, documentation Q&A | Faster triage; risk of confident wrong answers ([[Hallucination]]) |
| Business / office | Drafting, summarizing, translating | Common everyday use of generative AI |
| Security | New attack surface | [[Prompt Injection]] and data leakage are LLM-specific risks |
| Data | Extraction and classification of unstructured text | Replaces many hand-written rules and regexes |

- *Professional sentence:* "We evaluated three LLMs on our ticket-classification set before picking the cheapest one that hit 95% accuracy."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** An autoregressive language model, today almost always Transformer-based (self-attention, no recurrence), with parameter counts in the billions, that can perform many tasks from instructions or few-shot examples in the prompt without gradient updates. ([S1](https://arxiv.org/abs/1706.03762), [S2](https://arxiv.org/abs/2005.14165))
- **Mechanics in detail:** pretraining by next-token prediction → supervised fine-tuning on demonstrations → RLHF with a reward model trained on human preference rankings. Alignment can beat raw scale: outputs of a 1.3B InstructGPT model were preferred over the 175B GPT-3. ([S3](https://arxiv.org/abs/2203.02155))
- **Context:** everything in the request (system prompt, messages, tool definitions) plus the generated output counts toward the context window; accuracy and recall degrade as it fills ("context rot"). ([S4](https://platform.claude.com/docs/en/build-with-claude/context-windows))
- **Reasoning and effort:** current models can generate thinking before answering; e.g. Claude's latest models use adaptive thinking with a configurable default effort. ⏳ Dec 2026 ([S5](https://platform.claude.com/docs/en/about-claude/models/overview))
- **Knowledge cutoff:** vendors publish a reliable knowledge cutoff per model (e.g. Jun 2026 for Claude's 5.x family). ⏳ Dec 2026 ([S5](https://platform.claude.com/docs/en/about-claude/models/overview))
- **Limits, edge cases, pitfalls:** parameter counts of commercial models are usually not published ([S5](https://platform.claude.com/docs/en/about-claude/models/overview)); answers about events after the cutoff are guesses unless the facts are supplied in context; fluent output is not verified output ([[Hallucination]]).
- **Other meanings:** *LLM* (law): Master of Laws, a postgraduate law degree. ⚠️ unsourced

| Related term | How it relates at expert level |
|---|---|
| [[Transformer]] | The architecture: attention-only sequence model ([S1](https://arxiv.org/abs/1706.03762)) |
| [[RLHF]] | Post-training step that aligns outputs with human preferences ([S3](https://arxiv.org/abs/2203.02155)) |
| [[Few-Shot Prompting]] | In-context learning from examples, no weight updates ([S2](https://arxiv.org/abs/2005.14165)) |
| [[Context Window]] | Token budget for input + output per request ([S4](https://platform.claude.com/docs/en/build-with-claude/context-windows)) |
| [[Fine-Tuning]] | Further training of weights on task data ([S3](https://arxiv.org/abs/2203.02155)) |
| [[Retrieval-Augmented Generation]] | Supplies fresh or private facts in context instead of retraining |

## 4. Relation map
```mermaid
mindmap
  root(("Large Language Model"))
    Prerequisites
      Neural network
      Transformer
      Tokenization
    Training
      Pretraining
      Fine-Tuning
      RLHF
    Using it
      Prompt Engineering
      Context Window
      Retrieval-Augmented Generation
    Limits
      Hallucination
      Knowledge cutoff
    Next steps
      AI Agent
      Context Engineering
    Examples
      Claude
      GPT
      Gemini
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Transformer]] | Prerequisite | Architecture (attention) almost all LLMs are built on |
| [[Tokenization]] | Prerequisite | LLMs read and write tokens, not letters or words |
| [[Context Window]] | Relative | How much text the LLM can see in one request |
| [[Fine-Tuning]] | Relative | Further training of an existing LLM on specific data |
| [[RLHF]] | Relative | Post-training with human preference feedback |
| [[Prompt Engineering]] | Next step | How you steer an LLM without retraining it |
| [[Retrieval-Augmented Generation]] | Next step | Feeds the LLM fresh, relevant documents at query time |
| [[Hallucination]] | Opposite (failure) | Plausible but false output; a core LLM limitation |
| [[AI Agent]] | Next step | LLM + tools + loop that takes actions |
| [[Claude]] | Example | Anthropic's LLM family |

## 5. Tools & ways to work with it
- **Key question to ask:** "Does the model actually have the information to answer this, or do I need to give it in the prompt?"
- **Practical methods & tools:** chat apps and vendor APIs; local open models via Ollama ([S6](https://github.com/ollama/ollama)); evaluation sets before choosing a model; [[Prompt Engineering]] and [[Retrieval-Augmented Generation]] before considering [[Fine-Tuning]].
- **Go deeper:** "Attention Is All You Need" ([S1](https://arxiv.org/abs/1706.03762)), the GPT-3 paper ([S2](https://arxiv.org/abs/2005.14165)), the InstructGPT paper ([S3](https://arxiv.org/abs/2203.02155)).

## 6. Memorize the core
- **Memory hook:** "**L**ots of text, **L**earn patterns, **M**ake the next token" = LLM. Picture a giant librarian finishing your sentences.
- **Don't confuse with:** *LLM* (model) vs *chatbot app* (product around it, e.g. Claude.ai); *parameters* (learned weights) vs *tokens* (text units); *[[Context Window]]* (what it sees now) vs *training data* (what it learned once).

## 7. Self-check
<details>
<summary>Q1 (Level 1): What is the single training objective at the heart of pretraining?</summary>

Predicting the next token given all previous tokens.
</details>

<details>
<summary>Q2 (Level 2): An LLM gives a wrong answer about a software release from last month. Why, and what do you do?</summary>

The release is likely after the model's knowledge cutoff, so it guesses. Give it the release notes in the prompt (or use web search / [[Retrieval-Augmented Generation]]) and ask it to answer only from those.
</details>

<details>
<summary>Q3 (Level 3): Why can a small instruction-tuned model beat a much larger base model in user preference?</summary>

Post-training (supervised fine-tuning + RLHF) aligns outputs with what users want; InstructGPT 1.3B was preferred over GPT-3 175B.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | Vaswani et al. (arXiv) | A | Transformer architecture | 2026-12-16 |
| S2 | [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) | Brown et al. (arXiv) | A | Autoregressive LM, 175B parameters, few-shot without gradient updates | 2026-12-16 |
| S3 | [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) | Ouyang et al. (arXiv) | A | SFT + RLHF, 1.3B vs 175B preference | 2026-12-16 |
| S4 | [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows) | Anthropic | A | Working memory, what counts, context rot | 2026-12-16 |
| S5 | [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) | Anthropic | A | Knowledge cutoff, adaptive thinking, effort, no parameter counts | 2026-12-16 |
| S6 | [Ollama](https://github.com/ollama/ollama) | Ollama (GitHub) | A | Running open models locally | 2026-12-16 |

**Read further:** S4 for a practical view of how models see input, S2 for how LLMs became general-purpose, S3 for how assistants are trained.

**Source check:** sufficient; unsourced ⚠️ claims: product examples in Level 1, "LLM" law degree meaning (both non-critical).

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
