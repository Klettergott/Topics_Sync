---
title: Hallucination
aliases: [AI Hallucination, LLM Hallucination, Confabulation, Fabrication]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, reliability]
related: ["[[Large Language Model]]", "[[Prompt Engineering]]", "[[Retrieval-Augmented Generation]]", "[[Chain of Thought]]", "[[Context Window]]", "[[Prompt Chaining]]", "[[Fine-Tuning]]", "[[AI Agent]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Hallucination

> **Core in one line:** An AI stating something false or invented as if it were fact.

## 1. Definition
- **Simple:** When the AI confidently makes something up, like a fake book title or a command option that doesn't exist.
- **Precise:** Output from a [[Large Language Model]] that is fluent and plausible but factually incorrect, unsupported by its input, or fabricated (e.g. citations, APIs, quotes), arising because the model generates likely text rather than retrieving verified facts.
- **Other meanings:**
  - *Hallucination* (medicine/psychology): perceiving something that isn't there; the AI term borrows the word. Some prefer "confabulation" as more accurate.

## 2. In a sentence
- *Everyday:* "It gave me a great source for my essay, but the article it cited doesn't exist; a classic hallucination."
- *Professional:* "The assistant hallucinated a `Set-NetAdapter -FastMode` parameter, so we now require it to answer from the docs we attach."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| IT / scripting | Invented cmdlets, flags, config keys | Scripts fail or, worse, do the wrong thing |
| Research / writing | Fake citations, wrong dates, wrong quotes | Credibility and legal risk |
| Customer support bots | Invented policies or prices | Companies have been held to bot statements ⚠️ |
| Security | Fake package names suggested by AI | Attackers register them ("slopsquatting") ⚠️ |
| Agents | Claims about files or results never checked | Wrong actions built on false beliefs |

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

## 5. How it works
The model is trained to produce *plausible* continuations. When it lacks the fact, the most plausible-sounding text is often a confident guess.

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

**Prompt fixes, before → after**
- ❌ `What are the PowerShell parameters for configuring Hyper-V Replica?`
- ✅ `Using only the documentation below, list the parameters for Enable-VMReplication. If something isn't in the docs, write "not in docs". <docs>…</docs>`

Other levers: ask for direct quotes before answering; ask for sources and verify them; lower stakes with a review step; in agents, instruct "never claim anything about a file you haven't opened."

## 6. Tools & ways to work with it
- **Mental model / analogy:** A confident student bluffing in an oral exam: fluent, convincing, sometimes completely wrong, because silence feels worse than guessing.
- **Key question to ask:** "Where would the model have gotten this fact from, and can I check it?"
- **Practical methods & tools:** Verify names, numbers, commands, links; use web search or RAG features; run generated code in a test environment first; ask "how confident are you, and what would change your answer?"
- **Go deeper:** Vendor docs on reducing hallucinations (Anthropic "reduce hallucinations" guide); OWASP Top 10 for LLM Apps 2025 entry *LLM09: Misinformation*.

## 7. Memorize the core
- **Memory hook:** "**Fluent ≠ factual.**" Picture a smooth-talking tour guide inventing history for a monument they've never read about.
- **Don't confuse with:** *hallucination* (invented content) vs *outdated answer* (true at knowledge cutoff, false now) vs *[[Prompt Injection]]* (attacker-induced wrong behavior).

## 8. Self-check
<details>
<summary>Q1: Name three prompt-level techniques that reduce hallucinations.</summary>

Provide the source material and say "answer only from it"; allow "I don't know"; ask for supporting quotes first. (Also: verification step, smaller scope.)
</details>

<details>
<summary>Q2: An AI recommends installing the npm package "express-auth-helperz". What do you do before running npm install?</summary>

Check that it really exists, who publishes it, download counts and repo. AI-suggested non-existent package names can be registered by attackers.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
