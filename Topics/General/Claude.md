---
title: Claude
aliases: [Claude AI, Anthropic Claude, Claude.ai, Claude API]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models]
related: ["[[Large Language Model]]", "[[Transformer]]", "[[Anthropic]]", "[[Generative AI]]", "[[Constitutional AI]]", "[[RLHF]]", "[[Context Window]]", "[[Tokenization]]", "[[Prompt Engineering]]", "[[Prompt Caching]]", "[[Model Context Protocol]]", "[[Claude Code]]", "[[AI Agent]]", "[[ChatGPT]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Claude

> **Core in one line:** Anthropic's transformer LLM family, served via apps, API and agent tooling.

## In one sentence
- **Simple (a 12-year-old gets it):** A computer program you can talk to in normal language that answers questions, writes text and works on code. ([S1](https://platform.claude.com/docs/en/about-claude/models/overview))
- **Precise (expert):** A family of [[Large Language Model]]s from [[Anthropic]], trained with methods including [[Constitutional AI]] and guided by a published constitution, exposed through the Messages API, consumer apps and agent harnesses such as [[Claude Code]]. ([S1](https://platform.claude.com/docs/en/about-claude/models/overview), [S5](https://arxiv.org/abs/2212.08073), [S4](https://www.anthropic.com/constitution), [S11](https://code.claude.com/docs/en/overview))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** Claude is an AI assistant made by the company Anthropic. You type or talk to it; it answers, writes, explains and can work on code and files. It comes in sizes: small and fast, or big and more capable. ([S1](https://platform.claude.com/docs/en/about-claude/models/overview))
- **Picture it:** A brilliant contractor with no memory between jobs. The context window is the briefing folder, tools are the keys you hand over, and effort is how long you let them think. Different-sized contractors cost different day rates.
- **Where you meet it:** The Claude apps on web, desktop and phone, and coding tools like Claude Code in a terminal or IDE. ([S11](https://code.claude.com/docs/en/overview))
- *Everyday sentence:* "I asked Claude to turn my messy notes into a clean summary."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** A product family of Anthropic LLMs in tiers (Haiku, Sonnet, Opus, Fable), used through apps or the API, where thinking depth is tuned with an effort setting. ([S1](https://platform.claude.com/docs/en/about-claude/models/overview), [S9](https://platform.claude.com/docs/en/build-with-claude/effort))
- **How it works:**
  1. You send a request (`system` + `messages` + optional `tools`) to the Messages API. ([S6](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview))
  2. Claude answers with content blocks; if it needs a tool, it stops with `stop_reason: "tool_use"` and a `tool_use` block. ([S6](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview))
  3. Your code runs the tool and sends back a `tool_result`; Claude continues until it is done (the contractor asks for a key, you hand it over). ([S6](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview))
  4. Some tools (web search, web fetch, code execution) run on Anthropic's side as server tools. ([S6](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview))
- **Key terms:** **tier** (model size/price class), **effort** (thinking depth), [[Context Window]], **tool use**, **MCP** (open standard for connecting tools and data). ([S9](https://platform.claude.com/docs/en/build-with-claude/effort), [S12](https://modelcontextprotocol.io/docs/getting-started/intro))

```mermaid
flowchart TD
  A["Pretraining: predict next token on large text and code corpus"] --> B["Base model"]
  B --> C["Supervised fine-tuning"]
  C --> D["RLHF: human preference feedback"]
  C --> E["Constitutional AI: AI feedback guided by written principles"]
  D --> F["Assistant model"]
  E --> F
  F --> G["Safety testing"]
  G --> H["Deployment plus runtime safety classifiers"]
```
> [!warning]
> Exact data, order and mix of Claude's training stages are not fully public; this is the commonly described shape. ⚠️

| Field | Role of the topic there | Why it matters |
|---|---|---|
| Software engineering | Coding agent ([[Claude Code]]) reads code, edits files, runs commands ([S11](https://code.claude.com/docs/en/overview)) | Automates multi-file changes and tests |
| IT operations | Log analysis, scripting, runbooks via API and tool use ([S6](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)) | Needs guardrails on write actions |
| Enterprise integration | API, plus cloud partners such as AWS Bedrock and Google Vertex AI ([S1](https://platform.claude.com/docs/en/about-claude/models/overview)) | Pick the platform by data residency and billing |
| Security | Fable requests in offensive cyber or dual-use bio areas can be blocked and re-routed ([S3](https://support.claude.com/en/articles/15363606-why-claude-switched-models-in-your-conversation-with-fable-models)) | Capability gating by use case |

- *Professional sentence:* "Our triage service calls `claude-sonnet-5-5` at low effort with prompt caching on the runbook, and escalates hard incidents to Opus."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** Anthropic's LLM family, served via `POST /v1/messages`; behaviour is shaped by a constitution used in training, building on Constitutional AI (supervised + RL phases with AI feedback, RLAIF, guided by a list of principles). ([S4](https://www.anthropic.com/constitution), [S5](https://arxiv.org/abs/2212.08073))
- **Model lineup** ⏳ Dec 2026 ([S1](https://platform.claude.com/docs/en/about-claude/models/overview)):

| Model | API ID | Context / max output | Price in / out per 1M tokens | Use |
|---|---|---|---|---|
| Haiku 5.5 | `claude-haiku-5-5` | 1M / 128K | from $0.10 / from $0.50 | High-volume, latency-sensitive |
| Sonnet 5.5 | `claude-sonnet-5-5` | 1M / 128K | $2 / $10 | Speed + intelligence |
| Opus 5.5 | `claude-opus-5-5` | 1M / 128K | $4 / $20 | Recommended starting point |
| Fable 5.2 | `claude-fable-5-2` | 1M / 128K | $8 / $40 | Demanding reasoning, long-horizon agents |
| Mythos 5.2 | — | 1M / 128K | $8 / $40 | Verified organizations only |

- **Fable vs Mythos:** Mythos shares Fable's specifications and pricing but is offered only to organizations verified through programs such as the Cyber Verification Program ([S2](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5)); Fable runs classifiers that can block requests in offensive cyber, dual-use biology and similar areas and re-run them on another Claude model (`fallbacks` parameter in the API) ([S3](https://support.claude.com/en/articles/15363606-why-claude-switched-models-in-your-conversation-with-fable-models), [S2](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5)). That both are the same underlying model is widely reported but not stated in the docs. ⚠️
- **Thinking:** adaptive on current models; depth set with `output_config.effort` (`low` … `max`). ([S9](https://platform.claude.com/docs/en/build-with-claude/effort))
- **Cost levers:** [[Prompt Caching]] (cache reads from 0.025× to 0.1× of input price) ([S8](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)); Message Batches at 50% of standard prices, most done within 1 hour ([S7](https://platform.claude.com/docs/en/build-with-claude/batch-processing)); lower effort; smaller tier.
- **Milestones:** Claude introduced 14 Mar 2023 ([S13](https://www.anthropic.com/news/introducing-claude)); Claude 3 family with Haiku, Sonnet, Opus on 4 Mar 2024 ([S14](https://www.anthropic.com/news/claude-3-family)); Claude 4 and Claude Code GA on 22 May 2025 ([S15](https://www.anthropic.com/news/claude-4)); Fable 5 on 9 Jun 2026 ([S2](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5)).
- **Limits, edge cases, pitfalls:** check the Models API for current IDs and limits instead of memory ([S1](https://platform.claude.com/docs/en/about-claude/models/overview)); handle classifier blocks and fallbacks on Fable ([S2](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5)).
- **Other meanings:**
  - *Claude* (first name): e.g. Claude Monet (painter), Claude Debussy (composer). ⚠️ unsourced
  - *Claude Shannon*: founder of information theory; the AI's name is widely reported to honor him. ⚠️ unsourced, not officially confirmed

| Related term | How it relates at expert level |
|---|---|
| [[Transformer]] | Architecture family of modern LLMs ([S10](https://arxiv.org/abs/1706.03762)) |
| [[Constitutional AI]] | Anthropic's AI-feedback training method ([S5](https://arxiv.org/abs/2212.08073)) |
| [[RLHF]] | Human-preference post-training |
| [[Claude Code]] | Agent harness; uses Claude models, is not a model ([S11](https://code.claude.com/docs/en/overview)) |
| [[Model Context Protocol]] | Open standard for tools and data ([S12](https://modelcontextprotocol.io/docs/getting-started/intro)) |
| [[Prompt Caching]] | Main cost lever for repeated context ([S8](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)) |
| [[ChatGPT]] | OpenAI's assistant; same idea, different vendor |

### Milestones
```mermaid
timeline
  title Claude milestones
  2023 : Claude introduced in March
  2024 : Claude 3 introduces Haiku, Sonnet, Opus tiers
  2025 : Claude 4 family, Claude Code generally available
  2026 : Fable 5 in June, Mythos for verified organizations
```

## 4. Relation map
```mermaid
mindmap
  root(("Claude"))
    Prerequisites
      Transformer
      Tokenization
      Large Language Model
    Training
      Pretraining
      RLHF
      Constitutional AI
    Runtime concepts
      Context Window
      Adaptive thinking and effort
      Prompt Caching
    Integration
      Messages API
      Model Context Protocol
      Claude Code
    Next steps
      AI Agent
      Prompt Engineering
    Competitors
      ChatGPT
      Gemini
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Transformer]] | Prerequisite | Neural network architecture (attention) Claude is built on |
| [[Tokenization]] | Prerequisite | Text is processed and billed in tokens, not words |
| [[Large Language Model]] | Prerequisite | The general technology; Claude is one product family |
| [[RLHF]] | Relative | Reinforcement learning from human feedback; tunes behavior after pretraining |
| [[Constitutional AI]] | Relative | Anthropic's method: AI feedback guided by a written constitution (RLAIF) |
| [[Context Window]] | Relative | Max tokens the model can see at once (1M on current models ⏳ 12/2026) |
| [[Prompt Caching]] | Next step | Reuse an identical prompt prefix to cut cost and latency |
| [[Model Context Protocol]] | Next step | Open standard (MCP) for plugging tools and data sources into Claude |
| [[Claude Code]] | Next step | Agent harness for coding; uses Claude models, is not a model itself |
| [[AI Agent]] | Next step | Model + tools + loop; Claude decides which tool to call next |
| [[Prompt Engineering]] | Next step | Steering output through instructions, context and examples |
| [[ChatGPT]] | Opposite / contrast | OpenAI's assistant (GPT models); same idea, different vendor and training approach |

## 5. Tools & ways to work with it
- **Key question to ask:** "What is the smallest tier and lowest effort that passes my eval, and which tools does it really need write access to?"
- **Practical methods & tools:**
  - Prompting: clear role and goal, all context up front, explicit output format ([[Prompt Engineering]]).
  - Ops: keep the system prompt stable for caching; log `usage` including cache read tokens ([S8](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)); handle tool-use and refusal/fallback flows ([S6](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), [S2](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5)).
  - Agents: least-privilege tools, approval for destructive actions, MCP servers instead of ad-hoc scripts ([S12](https://modelcontextprotocol.io/docs/getting-started/intro)).
  - Evaluate: build a small eval set from real requests before switching models or effort.
- **Go deeper:** models overview ([S1](https://platform.claude.com/docs/en/about-claude/models/overview)); tool use ([S6](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)); Claude's constitution ([S4](https://www.anthropic.com/constitution)); Claude Code docs ([S11](https://code.claude.com/docs/en/overview)).

## 6. Memorize the core
- **Memory hook:** **H-S-O-F** = "**H**ow **S**mart **O**ver **F**rontier": Haiku (short poem, fast) → Sonnet (medium) → Opus (big work) → Fable (grand story). *Mythos* is the gated sibling of Fable.
- **Loop hook:** "Ask → Act → Absorb": model asks for a tool (`tool_use`), your app acts, result is absorbed (`tool_result`), repeat until `end_turn`.
- **Don't confuse with:** *Anthropic* (company) vs *Claude* (product); *Claude Code* (harness) vs *Claude models*; *context window* (input capacity) vs *max output tokens*; *effort* (thinking depth) vs *temperature* (sampling randomness).

## 7. Self-check
<details>
<summary>Q1 (Level 1): What is the difference between Claude Fable 5.2 and Claude Mythos 5.2?</summary>

Same specifications and price. Fable is broadly available with safety classifiers that can block and re-route requests; Mythos is only available to organizations verified through Anthropic's programs. ⏳ Dec 2026
</details>

<details>
<summary>Q2 (Level 2): You build a log-triage bot that reads the same 50K-token runbook on every request. Name two ways to cut cost without losing quality.</summary>

Use prompt caching on the stable runbook prefix (cached reads cost a fraction of normal input), and test a smaller tier or lower effort against an eval. If results aren't needed instantly, use the Batch API (50% off).
</details>

<details>
<summary>Q3 (Level 3): Walk through what happens when Claude needs to check a server's disk usage via a tool.</summary>

The app sends a tool definition; Claude returns a `tool_use` block with arguments and `stop_reason: "tool_use"`; the app runs the command and sends a `tool_result`; Claude reads it and either calls another tool or ends with `end_turn` and an answer.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) | Anthropic | A | Lineup, IDs, prices, context, cloud partners, Models API | 2026-12-16 |
| S2 | [Introducing Claude Fable 5 and Claude Mythos 5](https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5) | Anthropic | A | Mythos access, fallbacks, Fable release date | 2026-12-16 |
| S3 | [Why Claude switched models in your conversation with Fable models](https://support.claude.com/en/articles/15363606-why-claude-switched-models-in-your-conversation-with-fable-models) | Anthropic Help Center | A | Classifiers, blocked areas, fallback behaviour | 2026-12-16 |
| S4 | [Claude's Constitution](https://www.anthropic.com/constitution) | Anthropic | A | Constitution used in training | 2026-12-16 |
| S5 | [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073) | Bai et al. (arXiv 2022) | A | CAI method, RLAIF | 2026-12-16 |
| S6 | [Tool use with Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) | Anthropic | A | Client/server tools, tool_use flow | 2026-12-16 |
| S7 | [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) | Anthropic | A | 50% price, timing | 2026-12-16 |
| S8 | [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | Anthropic | A | Cache pricing, usage fields | 2026-12-16 |
| S9 | [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) | Anthropic | A | Effort levels, adaptive thinking | 2026-12-16 |
| S10 | [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | Vaswani et al. (arXiv) | A | Transformer | 2026-12-16 |
| S11 | [Claude Code overview](https://code.claude.com/docs/en/overview) | Anthropic | A | Claude Code surfaces and capabilities | 2026-12-16 |
| S12 | [What is the Model Context Protocol (MCP)?](https://modelcontextprotocol.io/docs/getting-started/intro) | Model Context Protocol | A | MCP definition | 2026-12-16 |
| S13 | [Introducing Claude](https://www.anthropic.com/news/introducing-claude) | Anthropic (Mar 2023) | A | First release date | 2026-12-16 |
| S14 | [Introducing the next generation of Claude](https://www.anthropic.com/news/claude-3-family) | Anthropic (Mar 2024) | A | Claude 3 tiers | 2026-12-16 |
| S15 | [Introducing Claude 4](https://www.anthropic.com/news/claude-4) | Anthropic (May 2025) | A | Claude 4, Claude Code GA | 2026-12-16 |

**Read further:** S1 for the current lineup, S6 for how tools work, S4 for how Claude is meant to behave.

**Source check:** sufficient, but mostly vendor sources (expected for a product note); unsourced ⚠️ claims: training-stage diagram details, Fable/Mythos same-model claim, name meanings. **Corrections during migration:** removed unverified milestones (Claude 2 date, constitution date, Mythos Preview) and the claim that sampling parameters are no longer accepted.

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
