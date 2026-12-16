---
title: Prompt Engineering
aliases: [AI Prompting, Prompting, Prompt Design, Prompting Tips and Tricks, Prompt Writing]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, prompting]
related: ["[[Claude]]", "[[Large Language Model]]", "[[Context Window]]", "[[Tokenization]]", "[[Few-Shot Prompting]]", "[[Chain of Thought]]", "[[Prompt Chaining]]", "[[Hallucination]]", "[[Prompt Injection]]", "[[Retrieval-Augmented Generation]]", "[[Fine-Tuning]]", "[[Prompt Caching]]", "[[AI Agent]]", "[[Context Engineering]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Prompt Engineering

> **Core in one line:** Writing instructions, context and examples so an AI model reliably does what you want.

## 1. Definition
- **Simple:** Learning how to ask an AI clearly, like briefing a smart new helper who knows nothing about your situation.
- **Precise:** The iterative design of inputs (system prompt, user message, examples, documents, output spec) to steer a [[Large Language Model]] toward accurate, well-formatted output, measured against explicit success criteria.
- **Other meanings:**
  - *Prompt* (CLI): the shell prompt (`$`, `PS C:\>`) waiting for a command; unrelated.
  - *Context engineering*: the broader agent-era term for curating everything in the [[Context Window]] (tools, memory, retrieved docs), not just the wording.

## 2. In a sentence
- *Everyday:* "Once I told the AI who the email was for and pasted an example, the draft was usable on the first try."
- *Professional:* "We moved the 40-page runbook above the question, added three `<example>` blocks and an eval set, and wrong answers dropped noticeably."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Everyday chat use | Asking for emails, summaries, explanations | Specific asks give usable answers instead of generic ones |
| Software development | System prompts in apps, coding agents | Prompt is part of the product; needs versioning and tests |
| IT operations | Log triage, script generation, runbook Q&A | Grounding in real docs and "say I don't know" reduces wrong fixes |
| Security | Defending against [[Prompt Injection]] | Untrusted text in the prompt can hijack an agent |
| Data and analytics | Extraction, classification, structured JSON output | Consistent format makes outputs machine-readable |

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

## 5. How it works

### 5.1 The iteration loop
Prompting is engineering, not magic words: define "good", test, change one thing, test again.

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

### 5.2 Anatomy of a strong prompt
| Part | What to write | Example |
|---|---|---|
| Goal / task | Action verb + deliverable | "Write a 5-step troubleshooting guide…" |
| Context | Who it's for, why, what you already know | "…for first-level helpdesk staff; they can't use PowerShell" |
| Input data | Documents, logs, code, clearly separated | `<logs>…</logs>` |
| Constraints | Length, tone, must/must-not, scope | "Max 200 words, no vendor names" |
| Examples | 1 to 5 samples of good output | `<example>…</example>` |
| Output format | Shape of the answer | "Markdown table: Step, Command, Expected result" |
| Escape hatch | What to do if unsure | "If the logs don't show the cause, say so" |

### 5.3 The tips, with before → after

**Tip 1: Be explicit and specific (the "new colleague" test).** If a smart colleague with no background would be confused, so is the model.
- ❌ *Before:* `Explain VLANs.`
- ✅ *After:* `Explain VLANs to an IT apprentice who knows what a switch is but not 802.1Q. Use one office example (Sales vs. HR), max 250 words, end with 3 quiz questions.`

**Tip 2: Give the reason, not just the rule.** Models generalize from the "why".
- ❌ *Before:* `NEVER use ellipses.`
- ✅ *After:* `This text will be read aloud by a text-to-speech engine, so don't use ellipses; it can't pronounce them.`

**Tip 3: Say what to do, not only what to avoid.**
- ❌ *Before:* `Don't use markdown.`
- ✅ *After:* `Write in flowing prose paragraphs, like an email to a colleague.`
- Bonus: the style of your prompt leaks into the answer. A prompt full of bullets gets bullets back.

**Tip 4: Ask for action when you want action.**
- ❌ *Before:* `Can you suggest some improvements to this script?` → you get suggestions only.
- ✅ *After:* `Rewrite this script to add error handling and logging. Return the full script.`

**Tip 5: Show, don't describe (few-shot).** Examples are one of the most reliable ways to control format and tone. Anthropic suggests 3 to 5 diverse, relevant examples, wrapped in `<example>` tags; start with one and add more only if needed.
```text
Turn each ticket into a one-line summary.
<example>
Ticket: "User can't print since this morning, printer shows offline, others fine"
Summary: Printer offline for single user since AM; check driver/queue.
</example>
Ticket: "{{new ticket}}"
```

**Tip 6: Structure long prompts with tags or headings.** Separate instructions from data so the model doesn't mistake a pasted email for a command. XML tags (`<instructions>`, `<document>`, `<logs>`) or clear Markdown headings both work; use consistent names and refer to them ("using the logs in `<logs>`…").

**Tip 7: Long documents first, question last.** For long inputs (Anthropic: 20K+ tokens), put the documents at the top and the question at the end. Anthropic reports up to ~30% better answers in its tests ⏳ 12/2026. For grounding, ask it to first quote the relevant passages, then answer.

**Tip 8: Allow "I don't know".** Explicit permission to be uncertain reduces [[Hallucination]].
- ✅ `Answer only from the attached docs. If the answer isn't there, say "Not in the docs" instead of guessing.`

**Tip 9: Let it think for hard tasks.** Multi-step reasoning, math, debugging and planning benefit from thinking before answering. On current models thinking is built in and tuned with an effort/reasoning setting; a general "think this through carefully" usually beats a hand-written step list ⏳ 12/2026. On simple tasks, ask for a direct answer instead to avoid overthinking.

**Tip 10: Split big jobs into a chain.** One prompt per stage beats one mega-prompt.
```mermaid
flowchart TD
  A["Prompt 1: extract facts from the document"] --> B["Prompt 2: draft the report from the facts"]
  B --> C["Prompt 3: critique the draft against a checklist"]
  C --> D["Prompt 4: revise using the critique"]
```

**Tip 11: Pin down the output format.** For machine use, ask for an exact schema or use the API's structured-output / JSON mode. ⏳ 12/2026: "prefilling" (starting the assistant's answer yourself, e.g. with `{`) is **no longer supported** on Claude 4.6 and later; use instructions or structured outputs instead.

**Tip 12: Skip the shouting.** ALL-CAPS "CRITICAL: you MUST…" was a workaround for older models; current models can over-react to it. Calm, clear wording ("Use this tool when…") works better.

**Tip 13: Roles are optional; perspective matters.** "You are a world-class expert…" adds little on its own. Saying *which* perspective you want ("review this as a security auditor focused on privilege escalation") is what helps.

**Tip 14: Iterate in the conversation.** Treat the first answer as a draft: "shorter", "more concrete, add a PowerShell example", "you assumed X, but actually Y".

### 5.4 Troubleshooting table
| Symptom | Fix |
|---|---|
| Generic, shallow answer | Add audience, context, constraints; ask it to go beyond the basics |
| Wrong or inconsistent format | Add an example; give an exact template or schema |
| Made-up facts | Provide source docs; allow "I don't know"; ask for quotes first |
| Preamble / fluff | "Start directly with the answer, no intro" |
| Too long | Give a word or bullet limit; on some models effort alone doesn't shorten output ⏳ 12/2026 |
| Suggests instead of doing | Use imperative verbs: "Change…", "Write…", "Fix…" |
| Fails on complex task | Split into a [[Prompt Chaining]] sequence; let it think |
| Agent overdoes it (extra files, features) | "Only make changes that are directly requested or clearly necessary" |

### 5.5 Vendor nuances ⏳ 12/2026
| Vendor | Notable guidance |
|---|---|
| Anthropic ([[Claude]]) | XML tags, long docs first, 3 to 5 examples, explain why, adaptive thinking with effort, no last-turn prefill on 4.6+ |
| OpenAI (GPT) | `developer` messages for rules (rank above `user`); order identity → instructions → examples → context; reasoning models want high-level goals ("senior colleague"), non-reasoning models want precise steps ("junior colleague"); pin model snapshots and run evals |
| Both | Clear and specific, examples, separate data from instructions, test against an eval set, put stable content first for [[Prompt Caching]] |

## 6. Tools & ways to work with it
- **Mental model / analogy:** Briefing a brilliant freelancer on day one: they know a lot about everything and nothing about *your* project, audience or taste. Everything they need must be in the brief.
- **Key question to ask:** "If I handed this prompt to a smart stranger, could they produce exactly what I want without asking me anything?"
- **Practical methods & tools:**
  - Reusable template: **Goal · Context · Input · Constraints · Format · Example**.
  - Keep a personal prompt library (e.g. a `Prompts/` folder in this vault) for tasks you repeat.
  - Ask the model to improve your prompt: "Ask me 5 questions that would help you do this better" or "Rewrite this prompt to be clearer".
  - For apps: version prompts in code, keep a small eval set of real inputs, compare before switching models.
  - Vendor tools: Anthropic Console prompt generator and improver, OpenAI Playground ⏳ 12/2026.
- **Go deeper:** Anthropic "Prompting best practices" docs (platform.claude.com), Anthropic's interactive prompt engineering tutorial on GitHub, OpenAI prompt engineering guide and model-specific prompting guides (developers.openai.com), the Claude Cookbook.

## 7. Memorize the core
- **Memory hook:** **"CC-FEET"** — the brief has to stand on its own feet: **C**ontext, **C**lear goal, **F**ormat, **E**xamples, **E**scape hatch ("say if unsure"), **T**est and iterate. Picture a robot walking only once you've given it all six.
- **Don't confuse with:** *[[Fine-Tuning]]* (changes the model's weights) vs *prompt engineering* (changes only the input); *[[Prompt Injection]]* (an attack via prompts) vs *prompt engineering* (legit design); *system prompt* (standing rules from the app/developer) vs *user prompt* (the request).

## 8. Self-check
<details>
<summary>Q1: Name four parts of a strong prompt besides the task itself.</summary>

Any four of: context (audience, purpose), input data clearly separated, constraints (length, tone, scope), examples, output format, an escape hatch for uncertainty.
</details>

<details>
<summary>Q2: You paste a 60-page vendor manual and ask a question at the top. Answers are vague and sometimes invented. What three changes do you make?</summary>

Move the manual to the top in `<document>` tags and the question to the end; ask the model to first quote the relevant passages, then answer; allow "Not in the manual" if the answer isn't there.
</details>

<details>
<summary>Q3: Rewrite "Don't be too technical and DON'T make it long!!!" into a better instruction.</summary>

Something like: "Write for a non-technical manager in 3 short paragraphs (max 150 words), explaining the impact rather than the mechanism, because they'll use it to decide on budget." Positive instruction, concrete limit, reason, no shouting.
</details>

<details>
<summary>Q4: Why does "Can you suggest improvements to this function?" often not change the code, and how do you fix it?</summary>

The model takes the wording literally and offers suggestions. Use an imperative: "Refactor this function to … and return the full updated code."
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
