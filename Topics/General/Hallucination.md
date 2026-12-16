---
title: Hallucination
aliases: [AI Hallucination, LLM Hallucination, Confabulation, Fabrication]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, reliability]
related: ["[[Large Language Model]]", "[[Prompt Engineering]]", "[[Retrieval-Augmented Generation]]", "[[Chain of Thought]]", "[[Context Window]]", "[[Prompt Chaining]]", "[[Fine-Tuning]]", "[[AI Agent]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Hallucination

> **Core in one line:** An AI stating something false or invented as if it were fact.

## In one sentence
- **Simple (a 12-year-old gets it):** When the AI confidently makes something up, like a fake book title or a command option that doesn't exist. ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/))
- **Precise (expert):** Output from a [[Large Language Model]] that seems accurate but is fabricated or unsupported, arising largely because training and evaluation reward plausible guessing over admitting uncertainty. ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/), [S3](https://arxiv.org/abs/2509.04664))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** The AI is built to write text that sounds right. When it doesn't know a fact, it often fills the gap with a confident guess instead of saying "I don't know." ([S3](https://arxiv.org/abs/2509.04664))
- **Picture it:** A confident student bluffing in an oral exam: fluent, convincing, sometimes completely wrong, because silence feels worse than guessing.
- **Where you meet it:** A chatbot citing an article or a law that doesn't exist, or a support bot promising a refund policy the company never had. ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/))
- *Everyday sentence:* "It gave me a great source for my essay, but the article it cited doesn't exist; a classic hallucination."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** Content that seems accurate but is fabricated; a major source of misinformation from LLMs, alongside biased or incomplete training data. ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/))
- **How it works:**
  1. The model predicts plausible text; it does not look facts up unless they are in its context.
  2. If the answer is in the provided context, it can ground the answer in that text. ([S1](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations))
  3. If not, and guessing is rewarded more than abstaining, the bluffing student guesses. ([S3](https://arxiv.org/abs/2509.04664))
  4. Allowing "I don't know", quoting sources first and restricting answers to provided documents reduce, but don't eliminate, hallucinations. ([S1](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations))
- **Key terms:** **grounding** (answering from provided text), **abstention** (saying "I don't know"), [[Retrieval-Augmented Generation]], **confabulation** (alternative name).

```mermaid
flowchart TD
  A["Question"] --> B{"Is the answer in the context?"}
  B -->|yes| C["Model can ground answer in provided text"]
  B -->|no| D{"Was it reliably in training data?"}
  D -->|yes| E["Often correct, but can still mix details"]
  D -->|no or rare| F{"Allowed to say I dont know?"}
  F -->|no| G["Plausible guess = hallucination"]
  F -->|yes| H["Admits uncertainty"]
```

| Field | Role of the topic there | Why it matters |
|---|---|---|
| Software / scripting | Suggests insecure or non-existent libraries ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/)) | Code fails or pulls in malicious packages |
| Customer support bots | Air Canada's chatbot gave false information and the airline was successfully sued ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/)) | Companies are held to bot statements |
| Research / writing | Fake citations, wrong dates, wrong quotes | Credibility and legal risk |
| Agents | Claims about files or results never checked | Wrong actions built on false beliefs |

- *Professional sentence:* "The assistant hallucinated a `Set-NetAdapter -FastMode` parameter, so we now require it to answer from the docs we attach."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** OWASP LLM09:2025 lists hallucination, content that seems accurate but is fabricated, as a major cause of misinformation risk in LLM applications. ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/))
- **Mechanics in detail:** Kalai et al. argue hallucinations persist because training and evaluation reward guessing over acknowledging uncertainty, like a multiple-choice test without penalty for wrong answers. ([S3](https://arxiv.org/abs/2509.04664))
- **Mitigations (vendor):** allow "I don't know"; extract word-for-word quotes first on long documents (>20k tokens); cite and verify each claim, retracting unsupported ones; review summarized thinking; best-of-N consistency checks; iterative refinement; restrict to provided documents. ([S1](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations))
- **Mitigations (security):** RAG with verified sources, cross-verification and human oversight, automatic validation of key outputs, secure coding practices for code suggestions, UI labels on AI content, user training. ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/))
- **Limits, edge cases, pitfalls:** none of these techniques eliminate hallucinations, so critical facts must be validated ([S1](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)); attackers publish malicious packages under commonly hallucinated names ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/)).
- **Other meanings:** *hallucination* (medicine/psychology): perceiving something that isn't there; the AI term borrows the word. ⚠️ unsourced

| Related term | How it relates at expert level |
|---|---|
| Misinformation (LLM09) | The risk category hallucinations feed ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/)) |
| [[Retrieval-Augmented Generation]] | Grounding with verified sources ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/)) |
| [[Chain of Thought]] | Reviewing reasoning to spot faulty assumptions ([S1](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)) |
| [[Prompt Injection]] | Attacker-induced wrong behaviour, not spontaneous fabrication |
| Package hallucination | Non-existent libraries suggested in code ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/)) |

## 4. Relation map
```mermaid
mindmap
  root(("Hallucination"))
    Causes
      Next-token prediction
      Knowledge cutoff
      Missing context
      Pressure to always answer
    Typical forms
      Fake citations
      Invented API or CLI flags
      Wrong numbers and dates
    Countermeasures
      Retrieval-Augmented Generation
      Allow I dont know
      Quote sources first
      Chain of Thought
      Verification step
    Related
      Large Language Model
      Prompt Engineering
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Large Language Model]] | Prerequisite | Hallucination is inherent to how LLMs generate text |
| [[Prompt Engineering]] | Countermeasure | Grounding, permission to be unsure, clear scope |
| [[Retrieval-Augmented Generation]] | Countermeasure | Supplies real sources to answer from |
| [[Chain of Thought]] | Partial countermeasure | Fixes reasoning slips, not missing knowledge |
| [[Prompt Chaining]] | Countermeasure | Separate review/verification step |
| [[Context Window]] | Relative | Info missing or buried in context → guessing |
| [[Fine-Tuning]] | Relative | Can't reliably add facts; better for style/format |
| [[AI Agent]] | Relative | Agents can verify by tool use, or compound errors |

## 5. Tools & ways to work with it
- **Key question to ask:** "Where would the model have gotten this fact from, and can I check it?"
- **Practical methods & tools:**
  - ❌ `What are the PowerShell parameters for configuring Hyper-V Replica?`
  - ✅ `Using only the documentation below, list the parameters for Enable-VMReplication. If something isn't in the docs, write "not in docs". <docs>…</docs>` (external knowledge restriction + permission to abstain, [S1](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations))
  - Verify names, numbers, commands, links and package names before use ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/)); run generated code in a test environment first.
- **Go deeper:** Anthropic "Reduce hallucinations" ([S1](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)); OWASP LLM09:2025 ([S2](https://genai.owasp.org/llmrisk/llm092025-misinformation/)); "Why Language Models Hallucinate" ([S3](https://arxiv.org/abs/2509.04664)).

## 6. Memorize the core
- **Memory hook:** "**Fluent ≠ factual.**" Picture a smooth-talking tour guide inventing history for a monument they've never read about.
- **Don't confuse with:** *hallucination* (invented content) vs *outdated answer* (true at knowledge cutoff, false now) vs *[[Prompt Injection]]* (attacker-induced wrong behavior).

## 7. Self-check
<details>
<summary>Q1 (Level 1): Name three prompt-level techniques that reduce hallucinations.</summary>

Provide the source material and say "answer only from it"; allow "I don't know"; ask for supporting quotes first. (Also: verification step, smaller scope.)
</details>

<details>
<summary>Q2 (Level 2): An AI recommends installing the npm package "express-auth-helperz". What do you do before running npm install?</summary>

Check that it really exists, who publishes it, download counts and repo. AI-suggested non-existent package names can be registered by attackers.
</details>

<details>
<summary>Q3 (Level 3): According to Kalai et al., why do hallucinations survive post-training, and what would change that?</summary>

Training and benchmarks reward guessing over abstaining; scoring that penalizes confident errors more than "I don't know" would reduce the incentive to bluff.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) | Anthropic | A | Grounding, abstention, quotes, citations, verification techniques, limits | 2026-12-16 |
| S2 | [LLM09:2025 Misinformation](https://genai.owasp.org/llmrisk/llm092025-misinformation/) | OWASP Gen AI Security Project | A | Definition, package hallucination, Air Canada case, mitigations | 2026-12-16 |
| S3 | [Why Language Models Hallucinate](https://arxiv.org/abs/2509.04664) | Kalai, Nachum, Vempala, Zhang (arXiv 2025) | A | Cause: training and evaluation reward guessing | 2026-12-16 |

**Read further:** S1 for practical fixes, S3 for why it happens, S2 for the risk view.

**Source check:** sufficient; unsourced ⚠️ claims: medical meaning (non-critical).

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
