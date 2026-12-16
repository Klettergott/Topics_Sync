---
title: Retrieval-Augmented Generation
aliases: [RAG, Retrieval Augmented Generation, Grounded Generation]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, search]
related: ["[[Large Language Model]]", "[[Embedding]]", "[[Vector Database]]", "[[Context Window]]", "[[Hallucination]]", "[[Fine-Tuning]]", "[[Context Engineering]]", "[[Prompt Injection]]", "[[AI Agent]]", "[[Prompt Engineering]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Retrieval-Augmented Generation

> **Core in one line:** Fetch relevant documents first, then let the LLM answer from them.

## In one sentence
- **Simple (a 12-year-old gets it):** Before the AI answers, a search finds the right pages from your own documents and hands them over, so the AI answers from real sources instead of memory. ([S2](https://www.anthropic.com/news/contextual-retrieval))
- **Precise (expert):** An architecture that combines a model's parametric memory with non-parametric memory: relevant chunks are retrieved from an external index at query time and inserted into the prompt so the [[Large Language Model]] generates grounded, citable answers. ([S1](https://arxiv.org/abs/2005.11401), [S2](https://www.anthropic.com/news/contextual-retrieval))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** The AI doesn't know your company's documents. RAG first searches them for the parts that match your question and gives those to the AI together with the question. ([S2](https://www.anthropic.com/news/contextual-retrieval))
- **Picture it:** An open-book exam. The student (the AI) is smart, but the librarian (the search) must bring the right pages; if the librarian brings the wrong pages, the answer is still wrong.
- **Where you meet it:** Company chatbots that quote the actual HR policy or product manual and show which document they used. ([S2](https://www.anthropic.com/news/contextual-retrieval))
- *Everyday sentence:* "The company chatbot uses RAG, so it quotes the actual HR policy instead of guessing."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** RAG retrieves relevant information from a knowledge base and appends it to the user's prompt. ([S2](https://www.anthropic.com/news/contextual-retrieval))
- **How it works:**
  1. **Index (ahead of time):** split documents into chunks, turn each chunk into an embedding vector, store them in an index. ([S2](https://www.anthropic.com/news/contextual-retrieval))
  2. **Retrieve (the librarian):** embed the question and find the most similar chunks; add keyword search (BM25) so exact terms like error codes aren't missed. ([S2](https://www.anthropic.com/news/contextual-retrieval))
  3. **Generate (the student):** put the chunks into the prompt, documents first and question last, and ask for an answer that cites them. ([S5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices))
  4. Re-index when documents change; no model retraining is needed. ([S1](https://arxiv.org/abs/2005.11401))
- **Key terms:** **chunk**, **embedding** (meaning as a vector), **vector database**, **BM25 / hybrid search**, **reranking**.

```mermaid
flowchart TD
  subgraph Indexing["Indexing, done ahead of time"]
    A["Documents"] --> B["Split into chunks"]
    B --> C["Create embeddings"]
    C --> D["Store in vector database"]
  end
  subgraph Query["At question time"]
    E["User question"] --> F["Embed question"]
    F --> G["Retrieve top-k similar chunks, optional keyword hybrid and rerank"]
    D --> G
    G --> H["Prompt: chunks plus question plus cite sources"]
    H --> I["LLM answer with citations"]
  end
```

| Field | Role of the topic there | Why it matters |
|---|---|---|
| Internal knowledge / IT docs | Q&A over wikis, runbooks, tickets | Answers from your data, kept current by re-indexing |
| Customer support | Bots grounded in product docs | Fewer [[Hallucination]]s, citable answers ([S6](https://genai.owasp.org/llmrisk/llm092025-misinformation/)) |
| Search | Semantic + keyword (hybrid) search ([S2](https://www.anthropic.com/news/contextual-retrieval)) | Finds meaning and exact terms |
| Security / compliance | Access control on retrieved docs | Must not leak documents the user may not see |

- *Professional sentence:* "We index all runbooks and KB articles; the RAG pipeline retrieves the top 5 chunks and the model must cite the article ID."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** Lewis et al. (2020) define RAG models that combine pre-trained parametric memory (a seq2seq model) with non-parametric memory (a dense vector index of Wikipedia accessed by a neural retriever), addressing the difficulty of updating and attributing knowledge stored in weights. ([S1](https://arxiv.org/abs/2005.11401))
- **Retrieval quality:** contextual retrieval (prepending chunk-specific context before embedding and BM25 indexing) cut failed retrievals by 49%, and by 67% with reranking. ([S2](https://www.anthropic.com/news/contextual-retrieval))
- **RAG vs long context:** for knowledge bases under ~200,000 tokens, including everything in the prompt with [[Prompt Caching]] can replace RAG; RAG wins for large, changing or permissioned corpora. ⏳ Dec 2026 ([S2](https://www.anthropic.com/news/contextual-retrieval))
- **Agentic RAG:** an [[AI Agent]] keeps lightweight references and retrieves just in time with search tools, refining queries as it goes. ([S3](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
- **Limits, edge cases, pitfalls:** wrong chunks in, wrong answer out; RAG does not fully prevent [[Prompt Injection]], and retrieved documents are an indirect injection channel ([S7](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)); RAG with verified sources is a primary mitigation for misinformation ([S6](https://genai.owasp.org/llmrisk/llm092025-misinformation/)).
- **Other meanings:** *RAG status* (project management): Red/Amber/Green traffic-light reporting; unrelated. ⚠️ unsourced

| Related term | How it relates at expert level |
|---|---|
| [[Embedding]] | Vector representation used for semantic retrieval ([S2](https://www.anthropic.com/news/contextual-retrieval)) |
| Vector database | Stores and searches embeddings, e.g. pgvector for Postgres ([S4](https://github.com/pgvector/pgvector)) |
| BM25 / hybrid search | Lexical retrieval combined with embeddings ([S2](https://www.anthropic.com/news/contextual-retrieval)) |
| [[Fine-Tuning]] | Parametric alternative; harder to update ([S1](https://arxiv.org/abs/2005.11401)) |
| [[Context Engineering]] | Just-in-time retrieval as context strategy ([S3](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)) |

## 4. Relation map
```mermaid
mindmap
  root(("Retrieval-Augmented Generation"))
    Prerequisites
      Large Language Model
      Embedding
      Vector Database
    Pipeline
      Chunking
      Indexing
      Retrieval
      Reranking
      Generation with citations
    Solves
      Hallucination
      Knowledge cutoff
      Private data access
    Risks
      Bad retrieval
      Prompt Injection via documents
      Permission leaks
    Alternatives and next
      Fine-Tuning
      Long Context Window
      Agentic search
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Embedding]] | Prerequisite | Text turned into vectors so similar meaning = nearby |
| [[Vector Database]] | Prerequisite | Stores embeddings, finds nearest chunks fast |
| [[Large Language Model]] | Prerequisite | Writes the final answer from retrieved chunks |
| [[Context Window]] | Relative | Retrieved chunks must fit; RAG keeps context small |
| [[Hallucination]] | Opposite (it fights) | Grounding reduces, but doesn't eliminate, invention |
| [[Fine-Tuning]] | Alternative | Fine-tuning shapes behavior; RAG supplies facts |
| [[Prompt Injection]] | Risk | Poisoned documents can carry instructions |
| [[Context Engineering]] | Parent idea | RAG is one way to curate context |
| [[AI Agent]] | Next step | Agentic search: model decides what and when to search |

## 5. Tools & ways to work with it
- **Key question to ask:** "When the answer was wrong, did retrieval fetch the right chunk at all?"
- **Practical methods & tools:** pgvector ([S4](https://github.com/pgvector/pgvector)) or another vector store; hybrid BM25 + embeddings with reranking ([S2](https://www.anthropic.com/news/contextual-retrieval)); documents in `<document>` tags with `<source>`, question last, quotes first ([S5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)); log retrieved chunks per question.
- **Go deeper:** Lewis et al. 2020 ([S1](https://arxiv.org/abs/2005.11401)); Anthropic "Contextual Retrieval" ([S2](https://www.anthropic.com/news/contextual-retrieval)).

## 6. Memorize the core
- **Memory hook:** "**R-A-G = Read, Add, Generate**": read the right pages, add them to the prompt, generate the answer.
- **Don't confuse with:** *RAG* (retrieve at query time) vs *[[Fine-Tuning]]* (train in advance); *RAG* (AI) vs *RAG status* (red/amber/green reporting); *embedding* (vector) vs *[[Tokenization]]* (text splitting).

## 7. Self-check
<details>
<summary>Q1 (Level 1): List the steps of a basic RAG pipeline.</summary>

Chunk documents → embed → store in vector DB; at query time embed the question → retrieve top-k chunks → insert into prompt → LLM answers with citations.
</details>

<details>
<summary>Q2 (Level 2): Your IT-KB bot gives wrong answers even though the right article exists. Where do you look first?</summary>

At retrieval: was the right chunk retrieved? Check chunking, embeddings, add keyword/hybrid search or reranking, and log the retrieved chunks per question.
</details>

<details>
<summary>Q3 (Level 3): Your whole knowledge base is 120,000 tokens. Do you need a RAG pipeline?</summary>

Probably not: below ~200k tokens you can include it all in the prompt with prompt caching; use RAG once it grows, changes often or needs per-user permissions.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) | Lewis et al. (arXiv / NeurIPS 2020) | A | Original definition, parametric vs non-parametric memory | 2026-12-16 |
| S2 | [Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) | Anthropic (Sep 2024) | A | RAG pipeline, BM25 hybrid, 49%/67% results, <200k tokens guidance | 2026-12-16 |
| S3 | [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Anthropic Engineering | A | Just-in-time / agentic retrieval | 2026-12-16 |
| S4 | [pgvector](https://github.com/pgvector/pgvector) | pgvector (GitHub) | A | Vector search in Postgres | 2026-12-16 |
| S5 | [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Anthropic | A | Documents first, XML tags, quotes | 2026-12-16 |
| S6 | [LLM09:2025 Misinformation](https://genai.owasp.org/llmrisk/llm092025-misinformation/) | OWASP Gen AI Security Project | A | RAG as hallucination mitigation | 2026-12-16 |
| S7 | [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) | OWASP Gen AI Security Project | A | RAG does not fully mitigate injection | 2026-12-16 |

**Read further:** S2 for a practical pipeline, S1 for the original idea.

**Source check:** sufficient; unsourced ⚠️ claims: "RAG status" meaning (non-critical).

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
