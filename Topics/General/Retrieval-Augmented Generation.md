---
title: Retrieval-Augmented Generation
aliases: [RAG, Retrieval Augmented Generation, Grounded Generation]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, search]
related: ["[[Large Language Model]]", "[[Embedding]]", "[[Vector Database]]", "[[Context Window]]", "[[Hallucination]]", "[[Fine-Tuning]]", "[[Context Engineering]]", "[[Prompt Injection]]", "[[AI Agent]]", "[[Prompt Engineering]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Retrieval-Augmented Generation

> **Core in one line:** Fetch relevant documents first, then let the LLM answer from them.

## 1. Definition
- **Simple:** Before the AI answers, a search finds the right pages from your own documents and hands them over, so the AI answers from real sources instead of memory.
- **Precise:** An architecture that retrieves relevant chunks from an external knowledge source (via vector, keyword or hybrid search) at query time and inserts them into the [[Context Window]], so the [[Large Language Model]] generates answers grounded in, and citable to, that content.
- **Other meanings:**
  - *RAG status* (project management): Red/Amber/Green traffic-light reporting; unrelated.

## 2. In a sentence
- *Everyday:* "The company chatbot uses RAG, so it quotes the actual HR policy instead of guessing."
- *Professional:* "We index all runbooks and KB articles; the RAG pipeline retrieves the top 5 chunks and the model must cite the article ID."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Internal knowledge / IT docs | Q&A over wikis, runbooks, tickets | Answers from your data, kept current by re-indexing |
| Customer support | Bots grounded in product docs | Fewer [[Hallucination]]s, citable answers |
| Search | Semantic search + summary | Finds meaning, not just keywords |
| Security / compliance | Access control on retrieved docs | Must not leak documents the user may not see |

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

## 5. How it works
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

- **Quality depends mostly on retrieval:** wrong chunks in → wrong answer out. Tune chunk size, overlap, hybrid search, reranking.
- **Prompt pattern:** documents first in `<document>` tags with source, question last, "answer only from the documents, cite the source, say if not found."
- **RAG vs long context** ⏳ 12/2026: with 1M-token windows, small corpora can just be pasted in (with [[Prompt Caching]]); RAG still wins for large, changing or permissioned corpora.
- **Agentic RAG:** instead of one fixed retrieval, an [[AI Agent]] runs searches as tools, refines queries and reads files just in time.

## 6. Tools & ways to work with it
- **Mental model / analogy:** An open-book exam: the student (LLM) is smart, but the librarian (retriever) must bring the right pages, or the answer is still wrong.
- **Key question to ask:** "When the answer was wrong, did retrieval fetch the right chunk at all?"
- **Practical methods & tools:** Vector DBs (pgvector, Qdrant, Weaviate, Pinecone, Chroma), Azure AI Search / Elasticsearch for hybrid; frameworks (LlamaIndex, LangChain); ready-made "projects / file search" features in chat apps; evals on retrieval hit rate.
- **Go deeper:** Lewis et al. 2020 "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"; Anthropic's "Contextual Retrieval" article (2024); vendor file-search docs.

## 7. Memorize the core
- **Memory hook:** "**R-A-G = Read, Add, Generate**": read the right pages, add them to the prompt, generate the answer.
- **Don't confuse with:** *RAG* (retrieve at query time) vs *[[Fine-Tuning]]* (train in advance); *RAG* (AI) vs *RAG status* (red/amber/green reporting); *embedding* (vector) vs *[[Tokenization]]* (text splitting).

## 8. Self-check
<details>
<summary>Q1: List the steps of a basic RAG pipeline.</summary>

Chunk documents → embed → store in vector DB; at query time embed the question → retrieve top-k chunks → insert into prompt → LLM answers with citations.
</details>

<details>
<summary>Q2: Your IT-KB bot gives wrong answers even though the right article exists. Where do you look first?</summary>

At retrieval: was the right chunk retrieved? Check chunking, embeddings, add keyword/hybrid search or reranking, and log the retrieved chunks per question.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
