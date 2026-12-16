---
title: Claude
aliases: [Claude AI, Anthropic Claude, Claude.ai, Claude API]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models]
related: ["[[Large Language Model]]", "[[Transformer]]", "[[Anthropic]]", "[[Generative AI]]", "[[Constitutional AI]]", "[[RLHF]]", "[[Context Window]]", "[[Tokenization]]", "[[Prompt Engineering]]", "[[Prompt Caching]]", "[[Model Context Protocol]]", "[[Claude Code]]", "[[AI Agent]]", "[[ChatGPT]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Claude

> **Core in one line:** Anthropic's transformer LLM family, served via apps, API and agent tooling.

## 1. Definition
- **Simple:** A computer program you can talk to in normal language that answers questions, writes text and works on code.
- **Precise:** A family of decoder-only, transformer-based [[Large Language Model]]s from [[Anthropic]], post-trained with [[RLHF]] and [[Constitutional AI]], exposed through the Messages API (`POST /v1/messages`), consumer apps and agent harnesses such as [[Claude Code]].
- **Other meanings:**
  - *Claude* (first name): e.g. Claude Monet (painter), Claude Debussy (composer).
  - *Claude Shannon*: founder of information theory (bit, entropy); the AI's name is widely reported to honor him ⚠️ (not officially confirmed).

## 2. In a sentence
- *Everyday:* "I asked Claude to turn my messy notes into a clean summary."
- *Professional:* "Our triage service calls `claude-sonnet-5-5` at low effort with prompt caching on the runbook, and escalates hard incidents to Opus."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Software engineering | Coding agent ([[Claude Code]], Agent SDK) | Reads repos, edits files, runs tests and commands autonomously |
| IT operations | Log analysis, scripting, runbooks via API and tool use | Automates first-line troubleshooting; needs guardrails on write actions |
| Enterprise integration | API on Anthropic, AWS Bedrock, Google Vertex AI, Microsoft Foundry ⏳ 12/2026 | Pick the platform by data residency, billing and feature parity |
| Security | Vulnerability research; restricted Mythos tier ⏳ 12/2026 | Offensive cyber capability is the reason some versions are access-gated |
| AI safety | Testbed for constitution, interpretability, safety classifiers | Shapes refusals, honesty and agent behavior |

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

## 5. How it works

### 5.1 Model lineup ⏳ 12/2026
Tiers follow poem/story size. Thinking is built in on all current models; you tune depth with **effort** (`low` → `max`) instead of turning it off.

| Model | API ID | Context / max output | Price in / out per 1M tokens | Use |
|---|---|---|---|---|
| Haiku 5.5 | `claude-haiku-5-5` | 1M / 128K | $0.10 / $0.50 (≤100K prompt) | High-volume, latency-sensitive |
| Sonnet 5.5 | `claude-sonnet-5-5` | 1M / 128K | $2 / $10 | Everyday coding, agents, enterprise |
| Opus 5.5 | `claude-opus-5-5` | 1M / 128K | $4 / $20 | Default for complex work |
| Fable 5.2 | `claude-fable-5-2` | 1M / 128K | $8 / $40 | Frontier "Mythos-class" with safeguards |
| Mythos 5.2 | `claude-mythos-5-2` | 1M / 128K | $8 / $40 | Same model, fewer safeguards; vetted orgs only |

- Fable and Mythos are **the same underlying model**; Fable adds safety classifiers. A flagged request ends with `stop_reason: "refusal"` and can be routed to a fallback model (e.g. Opus).
- Older models (Opus 4.x, Sonnet 4.6, Haiku 4.5) stay available for a while; always check the Models API (`GET /v1/models`) rather than memory.

### 5.2 Training pipeline (simplified)
```mermaid
flowchart TD
  A["Pretraining: predict next token on large text and code corpus"] --> B["Base model"]
  B --> C["Supervised fine-tuning on example dialogues"]
  C --> D["RLHF: human preference feedback"]
  C --> E["Constitutional AI: AI feedback guided by written principles"]
  D --> F["Assistant model"]
  E --> F
  F --> G["Safety testing under Responsible Scaling Policy"]
  G --> H["Deployment plus runtime safety classifiers"]
```
> ⚠️ Exact data, order and mix of training stages are not fully public; this is the commonly described shape.

### 5.3 Request and agent loop
Everything goes through one endpoint, `POST /v1/messages`: you send `system` + `messages` + optional `tools`; the model returns content blocks (`text`, `thinking`, `tool_use`).

```mermaid
flowchart TD
  U["App sends system prompt, messages, tools"] --> M["Claude reasons with adaptive thinking"]
  M --> Q{"stop_reason"}
  Q -->|tool_use| T["App runs tool, e.g. bash, MCP server, API"]
  T -->|tool_result appended| M
  Q -->|end_turn| R["Final answer"]
  Q -->|refusal| S["Safety classifier declined, optional fallback model"]
```

- **Client tools:** you define a JSON schema, Claude emits `tool_use`, *your* code executes it.
- **Server tools:** web search, web fetch, code execution run on Anthropic's side.
- **MCP:** connects external tool servers (Jira, GitHub, databases) without custom glue.
- **Cost levers:** [[Prompt Caching]] (cached prefix reads are much cheaper), Batch API (asynchronous, 50% off), lower effort, smaller tier.

### 5.4 Products ⏳ 12/2026
| Surface | What it is | Typical user |
|---|---|---|
| Claude apps (web, desktop, mobile) | Chat with Projects, Artifacts, connectors, computer use (beta) | Knowledge workers |
| [[Claude Code]] | Agentic coding in terminal, IDE, desktop, web | Developers, ops |
| Claude API / Developer Platform | Messages API, Batches, Files, tool use | Builders of apps |
| Agent SDK | Claude Code's harness as a library | Teams self-hosting agents |
| Managed Agents (beta) | Anthropic hosts agent loop and sandbox | Teams without agent infra |
| Cloud platforms | AWS Bedrock, Google Vertex AI, Microsoft Foundry | Enterprises already on that cloud |

### 5.5 Milestones
```mermaid
timeline
  title Claude milestones
  2023 : Claude 1 in March, Claude 2 in July
  2024 : Claude 3 introduces Haiku, Sonnet, Opus tiers
  2025 : Claude 4 family, Claude Code launches
  2026 : New constitution in January
       : Mythos Preview in April, gated for cyber risk
       : Fable 5 and Mythos 5 in June
       : Fable 5.2 and Mythos 5.2 in November
```

## 6. Tools & ways to work with it
- **Mental model / analogy:** A brilliant contractor with no memory between jobs: the context window is the briefing folder, tools are the keys you hand over, effort is how long you let them think.
- **Key question to ask:** "What is the smallest tier and lowest effort that passes my eval, and which tools does it really need write access to?"
- **Practical methods & tools:**
  - Prompting: clear role and goal, all context up front, describe the output format, use structured outputs (`output_config.format`) for JSON.
  - Ops: keep the system prompt stable for caching; log `usage` (input, output, cache read tokens); handle `refusal` and `max_tokens` stop reasons.
  - Agents: least-privilege tools, approval for destructive actions, MCP servers instead of ad-hoc scripts.
  - Evaluate: build a small eval set from real requests before switching models or effort.
- **Go deeper:** Anthropic platform docs (Messages API, tool use, prompt caching), Claude's constitution (anthropic.com/constitution), Anthropic's Responsible Scaling Policy, Claude Code docs, MCP specification (modelcontextprotocol.io).

## 7. Memorize the core
- **Memory hook:** **H-S-O-F** = "**H**ow **S**mart **O**ver **F**rontier": Haiku (short poem, fast) → Sonnet (medium) → Opus (big work) → Fable (grand story). *Mythos* is the "unsafe-to-tell" version of the same Fable.
- **Loop hook:** "Ask → Act → Absorb": model asks for a tool (`tool_use`), your app acts, result is absorbed (`tool_result`), repeat until `end_turn`.
- **Don't confuse with:** *Anthropic* (company) vs *Claude* (product); *Claude Code* (harness) vs *Claude models*; *context window* (input capacity) vs *max output tokens*; *effort* vs *temperature* (sampling parameters are no longer accepted on current models ⏳ 12/2026).

## 8. Self-check
<details>
<summary>Q1: What is the difference between Claude Fable 5.2 and Claude Mythos 5.2?</summary>

Same underlying model and price. Fable is broadly available with safety classifiers (cyber, bio etc.) that can refuse; Mythos has some safeguards lifted and is restricted to vetted organizations. ⏳ 12/2026
</details>

<details>
<summary>Q2: You build a log-triage bot that reads the same 50K-token runbook on every request. Name two ways to cut cost without losing quality.</summary>

Use prompt caching on the stable runbook prefix (cached reads cost a fraction of normal input), and test a smaller tier or lower effort against an eval. If results aren't needed instantly, use the Batch API (50% off).
</details>

<details>
<summary>Q3: Walk through what happens when Claude needs to check a server's disk usage via a tool.</summary>

The app sends a tool definition; Claude returns a `tool_use` block with arguments and `stop_reason: tool_use`; the app runs the command and sends a `tool_result`; Claude reads it and either calls another tool or ends with `end_turn` and an answer.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
