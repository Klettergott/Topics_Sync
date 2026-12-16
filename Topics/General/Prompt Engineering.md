---
title: Prompt Engineering
aliases: [AI Prompting, Prompting, Prompt Design, Prompting Tips and Tricks, Prompt Writing]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, prompting]
related: ["[[Claude]]", "[[Large Language Model]]", "[[Context Window]]", "[[Tokenization]]", "[[Few-Shot Prompting]]", "[[Chain of Thought]]", "[[Prompt Chaining]]", "[[Hallucination]]", "[[Prompt Injection]]", "[[Retrieval-Augmented Generation]]", "[[Fine-Tuning]]", "[[Prompt Caching]]", "[[AI Agent]]", "[[Context Engineering]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Prompt Engineering

> **Core in one line:** Writing instructions, context and examples so an AI model reliably does what you want.

## In one sentence
- **Simple (a 12-year-old gets it):** Learning how to ask an AI clearly, like briefing a smart new helper who knows nothing about your situation. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- **Precise (expert):** The iterative design of model inputs (system/developer message, user message, examples, documents, output specification) to steer a [[Large Language Model]] toward accurate, well-formatted output, measured against explicit evals. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [S2](https://developers.openai.com/api/docs/guides/prompt-engineering))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** An AI only knows what you tell it about your situation. The clearer your request (who it is for, what you want, what good looks like), the better the answer. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- **Picture it:** Briefing a brilliant freelancer on day one: they know a lot about everything and nothing about *your* project, audience or taste. Everything they need must be in the brief.
- **Where you meet it:** Adding "for my grandmother, in 3 sentences" to a chat request and getting a much more usable answer. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- *Everyday sentence:* "Once I told the AI who the email was for and pasted an example, the draft was usable on the first try."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** Prompt engineering is writing clear, explicit instructions with context and examples, then testing them against evals and iterating. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [S2](https://developers.openai.com/api/docs/guides/prompt-engineering))
- **How it works:**
  1. Define success criteria and a small test set first. ([S2](https://developers.openai.com/api/docs/guides/prompt-engineering))
  2. Write the brief: be explicit; the "new colleague" test: if a colleague with minimal context would be confused, so is the model. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  3. Add context and the reason behind rules; the model generalizes from the "why". ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  4. Add 3–5 relevant, diverse examples and separate data from instructions with XML tags. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  5. Run the tests, change one thing, run again; pin model snapshots in production. ([S2](https://developers.openai.com/api/docs/guides/prompt-engineering))
- **Key terms:** **system / developer prompt** (standing rules, ranked above the user message), **few-shot**, **XML tags**, **evals**. ([S2](https://developers.openai.com/api/docs/guides/prompt-engineering))

```mermaid
flowchart TD
  A["Define success criteria, e.g. correct, under 150 words, valid JSON"] --> B["Write first draft prompt"]
  B --> C["Run on 5 to 20 real test inputs"]
  C --> D{"Meets criteria?"}
  D -->|no| E["Diagnose: vague? missing context? wrong format?"]
  E --> F["Change one thing: add context, example, constraint, or split task"]
  F --> C
  D -->|yes| G["Save prompt as template, keep test set as eval"]
```

**Anatomy of a strong prompt**

| Part | What to write | Example |
|---|---|---|
| Goal / task | Action verb + deliverable | "Write a 5-step troubleshooting guide…" |
| Context | Who it's for, why, what you already know | "…for first-level helpdesk staff; they can't use PowerShell" |
| Input data | Documents, logs, code, clearly separated | `<logs>…</logs>` |
| Constraints | Length, tone, must/must-not, scope | "Max 200 words, no vendor names" |
| Examples | 3 to 5 samples of good output | `<example>…</example>` |
| Output format | Shape of the answer | "Markdown table: Step, Command, Expected result" |
| Escape hatch | What to do if unsure | "If the logs don't show the cause, say so" |

| Field | Role of the topic there | Why it matters |
|---|---|---|
| Everyday chat use | Asking for emails, summaries, explanations | Specific asks give usable answers instead of generic ones |
| Software development | System prompts in apps, coding agents | Prompt is part of the product; version and test it ([S2](https://developers.openai.com/api/docs/guides/prompt-engineering)) |
| IT operations | Log triage, script generation, runbook Q&A | Grounding in docs and "say I don't know" reduce wrong fixes ([S3](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)) |
| Security | Untrusted text in the prompt | Can hijack an agent ([[Prompt Injection]], [S6](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)) |
| Data and analytics | Extraction, classification, JSON output | Consistent format makes outputs machine-readable |

- *Professional sentence:* "We moved the 40-page runbook above the question, added three `<example>` blocks and an eval set, and wrong answers dropped noticeably."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** Designing the full instruction hierarchy and content of a request: developer messages take priority over user messages; a developer prompt typically holds identity, instructions, examples and context, in roughly that order. ([S2](https://developers.openai.com/api/docs/guides/prompt-engineering))
- **The tips, with before → after:**
  1. **Be explicit and specific.** ❌ `Explain VLANs.` ✅ `Explain VLANs to an IT apprentice who knows what a switch is but not 802.1Q. Use one office example (Sales vs. HR), max 250 words, end with 3 quiz questions.` ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  2. **Give the reason, not just the rule.** ❌ `NEVER use ellipses.` ✅ `This text will be read aloud by a text-to-speech engine, so never use ellipses; it can't pronounce them.` ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  3. **Say what to do, not what to avoid.** ❌ `Don't use markdown.` ✅ `Write in smoothly flowing prose paragraphs.` Prompt style leaks into output: less markdown in the prompt, less in the answer. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  4. **Ask for action when you want action.** "Can you suggest some changes" often yields suggestions only; "Change this function to improve its performance" yields edits. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  5. **Show, don't describe:** 3–5 relevant, diverse examples in `<example>` tags. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  6. **Structure with XML tags** (`<instructions>`, `<context>`, `<input>`), consistent names, nested documents. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  7. **Long documents first, question last** (20k+ tokens): up to 30% better on complex multi-document inputs; ask for quotes first. ⏳ Dec 2026 ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  8. **Allow "I don't know"** and restrict answers to provided documents to reduce [[Hallucination]]. ([S3](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations))
  9. **Let it think for hard tasks:** "think thoroughly" often beats a hand-written step plan; control depth with effort on current models. ⏳ Dec 2026 ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [S4](https://platform.claude.com/docs/en/build-with-claude/effort))
  10. **Split big jobs into a chain** when you need to inspect intermediate outputs ([[Prompt Chaining]]). ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  11. **Pin the output format** with an explicit schema or structured formats such as JSON. Prefilling the last assistant turn is no longer supported from Claude 4.6 models on (400 error). ⏳ Dec 2026 ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  12. **Skip the shouting:** newer models can overtrigger on "CRITICAL: You MUST…"; "Use this tool when…" works better. ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  13. **Use a role, and make it specific:** a single role sentence in the system prompt focuses behaviour and tone ("review this as a security auditor focused on privilege escalation"). ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  14. **Iterate in the conversation:** treat the first answer as a draft ("shorter", "add a PowerShell example").
- **Troubleshooting:**

| Symptom | Fix |
|---|---|
| Generic, shallow answer | Add audience, context, constraints ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)) |
| Wrong or inconsistent format | Add an example; give an exact template ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)) |
| Made-up facts | Provide source docs; allow "I don't know"; quotes first ([S3](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)) |
| Preamble / fluff | "Start directly with the answer, no intro" |
| Suggests instead of doing | Imperative verbs: "Change…", "Write…", "Fix…" ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)) |
| Fails on complex task | Chain it, or raise effort ([S5](https://www.anthropic.com/engineering/building-effective-agents), [S4](https://platform.claude.com/docs/en/build-with-claude/effort)) |
| Agent overdoes it (extra files, features) | "Only make changes that are directly requested or clearly necessary" ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)) |

- **Vendor nuances** ⏳ Dec 2026:

| Vendor | Notable guidance |
|---|---|
| Anthropic ([[Claude]]) | XML tags, long docs first, 3–5 examples, explain why, effort for thinking depth, no last-turn prefill on 4.6+ ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)) |
| OpenAI (GPT) | `developer` messages rank above `user`; reasoning models take high-level goals ("senior co-worker"), GPT models need explicit steps ("junior coworker"); pin snapshots and run evals ([S2](https://developers.openai.com/api/docs/guides/prompt-engineering)) |
| Both | Clear and specific, examples, separate data from instructions, test against an eval set |

- **Limits, edge cases, pitfalls:** wording cannot fix missing knowledge (supply documents); untrusted content in prompts can inject instructions ([S6](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)); prompt engineering is a subset of [[Context Engineering]] for multi-step agents ([S7](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)).
- **Other meanings:** *Prompt* (CLI): the shell prompt (`$`, `PS C:\>`) waiting for a command; unrelated. ⚠️ unsourced

| Related term | How it relates at expert level |
|---|---|
| [[Context Engineering]] | Broader: curating all tokens over time ([S7](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)) |
| [[Few-Shot Prompting]] | The examples lever ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)) |
| [[Chain of Thought]] | Reasoning lever; effort on current models ([S4](https://platform.claude.com/docs/en/build-with-claude/effort)) |
| [[Prompt Chaining]] | Splitting into calls ([S5](https://www.anthropic.com/engineering/building-effective-agents)) |
| [[Fine-Tuning]] | Changes weights instead of inputs |

## 4. Relation map
```mermaid
mindmap
  root(("Prompt Engineering"))
    Prerequisites
      Large Language Model
      Tokenization
      Context Window
    Techniques
      Few-Shot Prompting
      Chain of Thought
      Prompt Chaining
      XML tags and structure
    Problems it fights
      Hallucination
      Prompt Injection
    Alternatives
      Fine-Tuning
      Retrieval-Augmented Generation
    Next steps
      Context Engineering
      AI Agent
      Prompt Caching
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Large Language Model]] | Prerequisite | The thing being prompted; predicts text from what's in context |
| [[Context Window]] | Prerequisite | Everything the model sees at once; the prompt lives here |
| [[Tokenization]] | Prerequisite | Prompts are counted and billed in tokens |
| [[Claude]] | Relative | Example model family; vendor-specific tips below come from Anthropic's docs |
| [[Few-Shot Prompting]] | Relative (technique) | Show 1 to 5 examples instead of describing the format |
| [[Chain of Thought]] | Relative (technique) | Let the model reason before answering; now mostly built-in "thinking" |
| [[Prompt Chaining]] | Relative (technique) | Split a big task into several prompts, output of one feeds the next |
| [[Hallucination]] | Opposite (failure mode) | Confident but false output; reduced by grounding and permission to be unsure |
| [[Prompt Injection]] | Opposite (attack) | Malicious instructions hidden in data the model reads |
| [[Fine-Tuning]] | Alternative | Changes model weights; prompting changes only the input |
| [[Retrieval-Augmented Generation]] | Next step | Automatically fetches relevant documents into the prompt |
| [[Context Engineering]] | Next step | Designing the whole context (tools, memory, docs) for agents |
| [[Prompt Caching]] | Next step | Stable prompt prefix gets reused cheaper and faster |
| [[AI Agent]] | Next step | Model + tools + loop; system prompt defines its behavior |

## 5. Tools & ways to work with it
- **Key question to ask:** "If I handed this prompt to a smart stranger, could they produce exactly what I want without asking me anything?" ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
- **Practical methods & tools:**
  - Reusable template: **Goal · Context · Input · Constraints · Format · Example**.
  - Keep a personal prompt library (e.g. a `Prompts/` folder in this vault) for tasks you repeat.
  - Ask the model to improve your prompt or your examples ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)).
  - For apps: version prompts in code, keep an eval set of real inputs, pin model snapshots ([S2](https://developers.openai.com/api/docs/guides/prompt-engineering)).
- **Go deeper:** Anthropic prompting best practices ([S1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)); OpenAI prompt engineering guide ([S2](https://developers.openai.com/api/docs/guides/prompt-engineering)); Anthropic "Reduce hallucinations" ([S3](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)).

## 6. Memorize the core
- **Memory hook:** **"CC-FEET"** — the brief has to stand on its own feet: **C**ontext, **C**lear goal, **F**ormat, **E**xamples, **E**scape hatch ("say if unsure"), **T**est and iterate. Picture a robot walking only once you've given it all six.
- **Don't confuse with:** *[[Fine-Tuning]]* (changes the model's weights) vs *prompt engineering* (changes only the input); *[[Prompt Injection]]* (an attack via prompts) vs *prompt engineering* (legit design); *system prompt* (standing rules from the app/developer) vs *user prompt* (the request).

## 7. Self-check
<details>
<summary>Q1 (Level 1): Name four parts of a strong prompt besides the task itself.</summary>

Any four of: context (audience, purpose), input data clearly separated, constraints (length, tone, scope), examples, output format, an escape hatch for uncertainty.
</details>

<details>
<summary>Q2 (Level 2): You paste a 60-page vendor manual and ask a question at the top. Answers are vague and sometimes invented. What three changes do you make?</summary>

Move the manual to the top in `<document>` tags and the question to the end; ask the model to first quote the relevant passages, then answer; allow "Not in the manual" if the answer isn't there.
</details>

<details>
<summary>Q3 (Level 2): Rewrite "Don't be too technical and DON'T make it long!!!" into a better instruction.</summary>

Something like: "Write for a non-technical manager in 3 short paragraphs (max 150 words), explaining the impact rather than the mechanism, because they'll use it to decide on budget." Positive instruction, concrete limit, reason, no shouting.
</details>

<details>
<summary>Q4 (Level 3): Why does "Can you suggest improvements to this function?" often not change the code, and why might an old prompt with "CRITICAL: you MUST call the search tool" now cause problems?</summary>

The model takes the wording literally and offers suggestions; use an imperative. Newer models follow system prompts more closely, so aggressive wording makes them overtrigger the tool; use calm wording like "Use the search tool when…".
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Anthropic | A | Most tips: explicit, why, positive phrasing, action verbs, examples, XML, long context, thinking, prefill, aggressive language, roles, over-engineering | 2026-12-16 |
| S2 | [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) | OpenAI | A | Developer vs user priority, prompt order, reasoning vs GPT models, snapshots, evals | 2026-12-16 |
| S3 | [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) | Anthropic | A | "I don't know", grounding | 2026-12-16 |
| S4 | [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) | Anthropic | A | Thinking depth via effort | 2026-12-16 |
| S5 | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | Anthropic Engineering | A | Prompt chaining | 2026-12-16 |
| S6 | [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) | OWASP Gen AI Security Project | A | Injection risk | 2026-12-16 |
| S7 | [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Anthropic Engineering | A | Prompt vs context engineering | 2026-12-16 |

**Read further:** S1 is the single best reference; S2 for a second vendor's view.

**Source check:** sufficient; unsourced ⚠️ claims: CLI "prompt" meaning (non-critical). **Correction during migration:** the old Tip 13 said roles "add little on their own"; S1 says even a single role sentence makes a difference, so the tip was rewritten.

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
