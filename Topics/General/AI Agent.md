---
title: AI Agent
aliases: [AI Agents, LLM Agent, Agentic AI, Autonomous Agent, Agent Loop]
area: General
parent: "[[General]]"
tags: [topic, ai, agents, large-language-models]
related: ["[[Large Language Model]]", "[[Prompt Engineering]]", "[[Context Engineering]]", "[[Context Window]]", "[[Prompt Chaining]]", "[[Chain of Thought]]", "[[Prompt Injection]]", "[[Prompt Caching]]", "[[Retrieval-Augmented Generation]]", "[[Model Context Protocol]]", "[[Claude Code]]", "[[Claude]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# AI Agent

> **Core in one line:** An LLM in a loop that uses tools to pursue a goal on its own.

## In one sentence
- **Simple (a 12-year-old gets it):** An AI that doesn't just answer but does things: it looks things up, runs commands or edits files, checks the result, and keeps going until the job is done. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **Precise (expert):** A system in which a [[Large Language Model]] dynamically directs its own process and tool usage, typically an LLM using tools based on environmental feedback in a loop, rather than following predefined code paths. ([S1](https://www.anthropic.com/engineering/building-effective-agents))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** A normal chatbot only talks. An agent also has tools (search, files, commands) and keeps working in a loop: decide, act, look at the result, decide again, until the goal is reached. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **Picture it:** An intern with a laptop and a to-do list. Capable and tireless, but you decide which accounts they get and which actions need your sign-off. Or a robot vacuum: it moves, bumps, adjusts and keeps going until the room is done.
- **Where you meet it:** Coding assistants that read your project, edit files, run tests and open pull requests. ([S2](https://code.claude.com/docs/en/overview))
- *Everyday sentence:* "The agent booked nothing by itself; it found three hotel options and asked me before paying."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** Agents are LLMs that use tools based on feedback from their environment in a loop; they suit open-ended problems where the number of steps can't be predicted. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **How it works:**
  1. The model gets a goal, a system prompt and a list of tools (the intern's to-do list and laptop). ([S1](https://www.anthropic.com/engineering/building-effective-agents))
  2. It decides the next step and emits a tool call; the application executes it. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
  3. The tool result goes back into the context, and the model decides again. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
  4. Risky actions pause for human approval; the loop ends when the goal is met or a limit is reached. ([S3](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/))
- **Key terms:** **tool call**, **workflow vs agent**, **MCP** (open standard to connect AI apps to tools and data), **human-in-the-loop**, **least privilege**. ([S1](https://www.anthropic.com/engineering/building-effective-agents), [S4](https://modelcontextprotocol.io/docs/getting-started/intro))

```mermaid
flowchart TD
  A["Goal from user plus system prompt and tool list"] --> B["LLM reasons about next step"]
  B --> C{"Done?"}
  C -->|no| D["Emit tool call, e.g. run command, search, edit file"]
  D --> E{"Risky action?"}
  E -->|yes| F["Ask human for approval"]
  E -->|no| G["App executes tool"]
  F --> G
  G --> H["Tool result added to context"]
  H --> B
  C -->|yes| I["Final answer or summary"]
```

| Field | Role of the topic there | Why it matters |
|---|---|---|
| Software development | Coding agents read code, edit files, run commands, open PRs ([S2](https://code.claude.com/docs/en/overview)) | Handle multi-file changes, tests, PRs |
| IT operations | Triage incidents, query logs, run diagnostics | Speeds first response; needs strict permissions ([S3](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)) |
| Office / browser work | Research, forms, computer use | Automates multi-step web tasks |
| Security | Agents as targets of [[Prompt Injection]] ([S5](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)) | Tool access makes mistakes and attacks real |

- *Professional sentence:* "Our coding agent reads the failing test, edits the module, reruns the suite, and opens a PR only when everything passes."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** Anthropic distinguishes *workflows* (LLMs and tools orchestrated through predefined code paths) from *agents* (LLMs dynamically directing their own processes and tool usage); both build on the "augmented LLM" with retrieval, tools and memory. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **Design guidance:** find the simplest solution and add complexity only when needed; agents trade higher cost and compounding errors for flexibility, so test in sandboxes with guardrails. ([S1](https://www.anthropic.com/engineering/building-effective-agents))
- **Tool design:** a few high-impact, non-overlapping, namespaced tools; return meaningful, token-efficient context; error messages that tell the agent how to fix the call; descriptions written as for a new hire; iterate with evals. ([S6](https://www.anthropic.com/engineering/writing-tools-for-agents))
- **Context over long runs:** compaction, notes files and sub-agents keep long agent loops effective. ([S7](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
- **Excessive Agency (OWASP LLM06:2025):** damaging actions from unexpected or manipulated outputs, caused by excessive functionality, permissions or autonomy; mitigate with minimal extensions, no open-ended shell tools, least privilege, human approval for high-impact actions, authorization enforced downstream, logging and rate limits. ([S3](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/))
- **Limits, edge cases, pitfalls:** an agent that reads untrusted content can be steered by injected instructions ([S5](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)); every tool result consumes context ([S7](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)).
- **Other meanings:**
  - *Agent* (IT): monitoring or management software on a host (e.g. backup agent, Intune agent); unrelated to AI. ⚠️ unsourced
  - *Agent* (classic AI): any entity that perceives and acts in an environment; the broader textbook term. ⚠️ unsourced

| Related term | How it relates at expert level |
|---|---|
| [[Prompt Chaining]] | Workflow with fixed steps; the simpler alternative ([S1](https://www.anthropic.com/engineering/building-effective-agents)) |
| MCP | Standard way to plug tools and data into agents ([S4](https://modelcontextprotocol.io/docs/getting-started/intro)) |
| [[Context Engineering]] | Managing the window across long loops ([S7](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)) |
| [[Prompt Injection]] | Main attack on tool-using agents ([S5](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)) |
| Excessive Agency | OWASP risk for over-powered agents ([S3](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)) |
| [[Claude Code]] | Example of a coding agent ([S2](https://code.claude.com/docs/en/overview)) |

## 4. Relation map
```mermaid
mindmap
  root(("AI Agent"))
    Prerequisites
      Large Language Model
      Tool use
      Chain of Thought
    Building blocks
      System prompt
      Tools and Model Context Protocol
      Memory and notes
      Loop and stop condition
    Design skills
      Prompt Engineering
      Context Engineering
      Prompt Caching
    Simpler alternative
      Prompt Chaining workflow
    Risks
      Prompt Injection
      Excessive agency
      Compounding errors
    Examples
      Claude Code
      Retrieval-Augmented Generation as a tool
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Large Language Model]] | Prerequisite | The "brain" deciding each step |
| [[Chain of Thought]] | Prerequisite | Reasoning between tool calls |
| [[Prompt Chaining]] | Simpler alternative | Fixed steps (workflow) vs model-chosen steps (agent) |
| [[Context Engineering]] | Key skill | Managing growing context across the loop |
| [[Prompt Engineering]] | Key skill | System prompt and tool descriptions shape behavior |
| [[Model Context Protocol]] | Building block | Standard to plug tools and data into agents |
| [[Retrieval-Augmented Generation]] | Building block | Search as one of the agent's tools |
| [[Prompt Caching]] | Cost lever | Each loop resends tools + history |
| [[Context Window]] | Constraint | Fills quickly with tool results |
| [[Prompt Injection]] | Risk | Untrusted content can hijack tools |
| [[Claude Code]] | Example | Anthropic's coding agent |

## 5. Tools & ways to work with it
- **Key question to ask:** "What can this agent touch, and what's the worst outcome if it's wrong or tricked?"
- **Practical methods & tools:** Claude Code and the Agent SDK ([S2](https://code.claude.com/docs/en/overview)); MCP servers for tools ([S4](https://modelcontextprotocol.io/docs/getting-started/intro)); eval tasks with clear success checks ([S6](https://www.anthropic.com/engineering/writing-tools-for-agents)); prompt agents with a goal, done-criteria and "never assume file contents you haven't opened".
- **Go deeper:** "Building effective agents" ([S1](https://www.anthropic.com/engineering/building-effective-agents)); "Writing effective tools for AI agents" ([S6](https://www.anthropic.com/engineering/writing-tools-for-agents)); OWASP LLM06 Excessive Agency ([S3](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).

## 6. Memorize the core
- **Memory hook:** "**Think → Act → Observe → Repeat**" (TAOR). Picture a robot vacuum: it moves, bumps, adjusts, and keeps going until the room is done.
- **Don't confuse with:** *AI agent* vs *chatbot* (chatbot only talks; agent acts with tools); *agent* vs *workflow* ([[Prompt Chaining]] with fixed steps); *AI agent* vs *software agent* on a server (monitoring daemon).

## 7. Self-check
<details>
<summary>Q1 (Level 1): What three things turn an LLM into an agent?</summary>

Tools it can call, a loop that feeds tool results back, and a goal with a stop condition (plus usually memory/context management).
</details>

<details>
<summary>Q2 (Level 2): You want an agent to clean up stale AD accounts. Which guardrails do you set?</summary>

Read-only first (report), least-privilege service account, explicit allow-list of actions, human approval before disabling/deleting, logging, a limit on accounts per run, and test in a lab OU first.
</details>

<details>
<summary>Q3 (Level 3): Name the three root causes of Excessive Agency and one mitigation for each.</summary>

Excessive functionality → minimal, specific tools (no open-ended shell); excessive permissions → least-privilege, read-only, per-user scope; excessive autonomy → human approval for high-impact actions.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | Anthropic Engineering (Dec 2024) | A | Definition, workflows vs agents, augmented LLM, start simple, risks | 2026-12-16 |
| S2 | [Claude Code overview](https://code.claude.com/docs/en/overview) | Anthropic | A | Coding agent capabilities | 2026-12-16 |
| S3 | [LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) | OWASP Gen AI Security Project | A | Root causes and mitigations | 2026-12-16 |
| S4 | [What is the Model Context Protocol (MCP)?](https://modelcontextprotocol.io/docs/getting-started/intro) | Model Context Protocol | A | MCP definition | 2026-12-16 |
| S5 | [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) | OWASP Gen AI Security Project | A | Injection risk for agents | 2026-12-16 |
| S6 | [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents) | Anthropic Engineering (Sep 2025) | A | Tool design guidance | 2026-12-16 |
| S7 | [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Anthropic Engineering (Sep 2025) | A | Long-horizon context management | 2026-12-16 |

**Read further:** S1 first, then S6 for tool design and S3 for the security view.

**Source check:** sufficient; unsourced ⚠️ claims: two "other meanings" (non-critical).

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
