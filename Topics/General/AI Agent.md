---
title: AI Agent
aliases: [AI Agents, LLM Agent, Agentic AI, Autonomous Agent, Agent Loop]
area: General
parent: "[[General]]"
tags: [topic, ai, agents, large-language-models]
related: ["[[Large Language Model]]", "[[Prompt Engineering]]", "[[Context Engineering]]", "[[Context Window]]", "[[Prompt Chaining]]", "[[Chain of Thought]]", "[[Prompt Injection]]", "[[Prompt Caching]]", "[[Retrieval-Augmented Generation]]", "[[Model Context Protocol]]", "[[Claude Code]]", "[[Claude]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# AI Agent

> **Core in one line:** An LLM in a loop that uses tools to pursue a goal on its own.

## 1. Definition
- **Simple:** An AI that doesn't just answer but does things: it looks things up, runs commands or edits files, checks the result, and keeps going until the job is done.
- **Precise:** A system in which a [[Large Language Model]] repeatedly decides on actions (tool calls such as search, code execution, APIs, file edits), observes the results, and plans next steps toward a goal with limited human input, dynamically directing its own process rather than following fixed code paths.
- **Other meanings:**
  - *Agent* (IT): monitoring or management software on a host (e.g. backup agent, SCCM/Intune agent); unrelated to AI.
  - *Agent* (classic AI): any entity that perceives and acts in an environment; the broader textbook term.

## 2. In a sentence
- *Everyday:* "The agent booked nothing by itself; it found three hotel options and asked me before paying."
- *Professional:* "Our coding agent reads the failing test, edits the module, reruns the suite, and opens a PR only when everything passes."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Software development | Coding agents ([[Claude Code]] and others) | Handle multi-file changes, tests, PRs |
| IT operations | Triage incidents, query logs, run diagnostics | Speeds first response; needs strict permissions |
| Office / browser work | Research, forms, computer use | Automates multi-step web tasks |
| Security | Agents as targets ([[Prompt Injection]]) and tools | Tool access makes mistakes and attacks real |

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

## 5. How it works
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

- **Workflow vs agent** (Anthropic "Building effective agents", Dec 2024): workflows follow predefined code paths ([[Prompt Chaining]], routing, parallelization); agents decide their own path. Start with the simplest solution; use agents when steps can't be predicted.
- **Good tool design:** few tools, clear names and descriptions, clear errors the model can act on.
- **Guardrails:** least privilege, sandboxing, approval for destructive or outward-facing actions, step/budget limits, logging. OWASP lists *Excessive Agency* (LLM06) as a top risk.
- **Prompt tips for agents:** state goal and done-criteria; "investigate before answering, never assume file contents"; "only make changes that are directly requested" against over-engineering; ask for a short summary after tool use.

## 6. Tools & ways to work with it
- **Mental model / analogy:** An intern with a laptop and a to-do list: capable and tireless, but you decide which accounts they get and which actions need your sign-off.
- **Key question to ask:** "What can this agent touch, and what's the worst outcome if it's wrong or tricked?"
- **Practical methods & tools:** Claude Code, Claude Agent SDK, OpenAI Agents SDK, LangGraph, n8n; MCP servers for tools; eval tasks with clear success checks ⏳ 12/2026.
- **Go deeper:** Anthropic "Building effective agents" (2024) and "Effective context engineering for AI agents" (2025); vendor agent SDK docs; OWASP Top 10 for LLM Applications 2025.

## 7. Memorize the core
- **Memory hook:** "**Think → Act → Observe → Repeat**" (TAOR). Picture a robot vacuum: it moves, bumps, adjusts, and keeps going until the room is done.
- **Don't confuse with:** *AI agent* vs *chatbot* (chatbot only talks; agent acts with tools); *agent* vs *workflow* ([[Prompt Chaining]] with fixed steps); *AI agent* vs *software agent* on a server (monitoring daemon).

## 8. Self-check
<details>
<summary>Q1: What three things turn an LLM into an agent?</summary>

Tools it can call, a loop that feeds tool results back, and a goal with a stop condition (plus usually memory/context management).
</details>

<details>
<summary>Q2: You want an agent to clean up stale AD accounts. Which guardrails do you set?</summary>

Read-only first (report), least-privilege service account, explicit allow-list of actions, human approval before disabling/deleting, logging, a limit on accounts per run, and test in a lab OU first.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
