---
title: Large Language Model
aliases: [LLM, LLMs, Large Language Models, Foundation Model, Language Model]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models]
related: ["[[Transformer]]", "[[Tokenization]]", "[[Context Window]]", "[[Prompt Engineering]]", "[[Fine-Tuning]]", "[[RLHF]]", "[[Hallucination]]", "[[Retrieval-Augmented Generation]]", "[[AI Agent]]", "[[Claude]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Large Language Model

> **Core in one line:** A huge neural network trained to predict the next token of text.

## 1. Definition
- **Simple:** A computer program that has read an enormous amount of text and learned to continue any text you give it, so it can answer, write and explain.
- **Precise:** A (usually decoder-only) [[Transformer]] neural network with billions of parameters, pretrained by next-token prediction on large text and code corpora, then post-trained (instruction tuning, [[RLHF]]) to follow instructions; it generates output one [[Tokenization|token]] at a time.
- **Other meanings:**
  - *LLM* (law): Master of Laws (Legum Magister), a postgraduate law degree.

## 2. In a sentence
- *Everyday:* "The chatbot on the support page is just an LLM with the company FAQ in its prompt."
- *Professional:* "We evaluated three LLMs on our ticket-classification set before picking the cheapest one that hit 95% accuracy."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Software development | Code generation, review, coding agents | Speeds up routine code; output still needs review and tests |
| IT operations | Log analysis, scripting, documentation Q&A | Faster triage; risk of confident wrong answers |
| Business / office | Drafting, summarizing, translating | Most common everyday use of generative AI |
| Security | Phishing detection, vuln research; also new attack surface | [[Prompt Injection]] and data leakage are LLM-specific risks |
| Data | Extraction and classification of unstructured text | Replaces many hand-written rules and regexes |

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

## 5. How it works
1. **Pretraining:** read trillions of tokens, learn to predict the next one. This builds language skill and world knowledge, frozen at a *knowledge cutoff*.
2. **Post-training:** instruction tuning and [[RLHF]] turn the raw text-continuer into a helpful assistant.
3. **Inference:** your prompt is tokenized; the model computes probabilities for the next token, picks one, appends it, and repeats until it stops.

```mermaid
flowchart TD
  A["Prompt text"] --> B["Tokenizer splits text into tokens"]
  B --> C["Transformer layers compute next-token probabilities"]
  C --> D["Pick one token"]
  D --> E{"Stop token or limit reached?"}
  E -->|no, append token| C
  E -->|yes| F["Detokenize into answer text"]
```

- **Parameters:** learned weights (billions to trillions); more usually means more capable but slower and pricier ⚠️ exact sizes of commercial models are mostly not published.
- **Reasoning models:** current LLMs can "think" (generate hidden reasoning tokens) before answering, tunable via effort settings ⏳ 12/2026.
- **No live memory:** between requests the model remembers nothing; anything it should know must be in the [[Context Window]].

## 6. Tools & ways to work with it
- **Mental model / analogy:** An extremely well-read autocomplete: it has absorbed patterns from a library's worth of text, but it predicts what *sounds right*, not what it has looked up.
- **Key question to ask:** "Does the model actually have the information to answer this, or do I need to give it in the prompt?"
- **Practical methods & tools:** Chat apps (Claude, ChatGPT, Gemini), vendor APIs, local models via Ollama or LM Studio, evaluation sets before choosing a model, [[Prompt Engineering]] and [[Retrieval-Augmented Generation]] before considering [[Fine-Tuning]].
- **Go deeper:** Vendor model docs (Anthropic, OpenAI, Google), the paper "Attention Is All You Need" (2017), introductory video courses on neural networks and transformers.

## 7. Memorize the core
- **Memory hook:** "**L**ots of text, **L**earn patterns, **M**ake the next token" = LLM. Picture a giant librarian finishing your sentences.
- **Don't confuse with:** *LLM* (model) vs *chatbot app* (product around it, e.g. Claude.ai); *parameters* (learned weights) vs *tokens* (text units); *[[Context Window]]* (what it sees now) vs *training data* (what it learned once).

## 8. Self-check
<details>
<summary>Q1: What is the single training objective at the heart of pretraining?</summary>

Predicting the next token given all previous tokens.
</details>

<details>
<summary>Q2: An LLM gives a wrong answer about a software release from last month. Why, and what do you do?</summary>

The release is likely after the model's knowledge cutoff, so it guesses. Give it the release notes in the prompt (or use web search / [[Retrieval-Augmented Generation]]) and ask it to answer only from those.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
