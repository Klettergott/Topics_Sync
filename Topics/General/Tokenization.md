---
title: Tokenization
aliases: [Tokens, Token, Tokenizer, LLM Tokens, Byte Pair Encoding, BPE]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, nlp]
related: ["[[Large Language Model]]", "[[Context Window]]", "[[Prompt Engineering]]", "[[Prompt Caching]]", "[[Transformer]]", "[[Embedding]]"]
version: 1.0.0
created: 2026-12-11
updated: 2026-12-16
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Tokenization

> **Core in one line:** Splitting text into tokens, the units LLMs read, write and bill.

## In one sentence
- **Simple (a 12-year-old gets it):** Before an AI reads your text, it chops it into small pieces (whole words, word parts or symbols) and turns each piece into a number. ([S4](https://github.com/openai/tiktoken))
- **Precise (expert):** Tokenization maps a string to a sequence of integer IDs from a fixed vocabulary of subword units, typically learned with byte-pair encoding (BPE) or a related algorithm. ([S2](https://huggingface.co/docs/transformers/tokenizer_summary), [S1](https://arxiv.org/abs/1508.07909))

## 1. Level 1 — Beginner: the picture

*For someone with no prior knowledge. Goal: a mental picture and one connection to everyday life.*

- **In plain words:** An AI model cannot read letters. A tokenizer cuts text into pieces called tokens and gives each piece a number; the model only works with those numbers, and turns its answer numbers back into text. ([S4](https://github.com/openai/tiktoken))
- **Picture it:** LEGO bricks. The model never sees your sentence, only the standard bricks it was built from: a common word is one big brick, a rare word is several small bricks, and every brick has a catalogue number.
- **Where you meet it:** Chatbot limits and API prices are counted in tokens, not words. ([S3](https://platform.claude.com/docs/en/build-with-claude/token-counting))
- *Everyday sentence:* "My long German text used more of the free limit because German words split into more tokens."

## 2. Level 2 — Intermediate: how it works

*For someone with basic to medium knowledge. Goal: understand the mechanism and still keep the picture.*

- **Definition:** A tokenizer splits text into subword units from a fixed vocabulary and maps each unit to an integer ID; the process is reversible, so IDs can be turned back into the exact text. ([S4](https://github.com/openai/tiktoken), [S2](https://huggingface.co/docs/transformers/tokenizer_summary))
- **How it works:**
  1. Text is split into pieces from the tokenizer's vocabulary (the brick catalogue). ([S2](https://huggingface.co/docs/transformers/tokenizer_summary))
  2. Common words become one token; rarer words split into several subwords, e.g. "encoding" → "encod" + "ing". ([S4](https://github.com/openai/tiktoken))
  3. Each piece is replaced by its ID number, which is what the model sees. ([S4](https://github.com/openai/tiktoken))
  4. The model predicts the next token ID; a detokenizer turns output IDs back into text. ([S4](https://github.com/openai/tiktoken))
- **Rules of thumb for English:** 1 token ≈ 4 characters ≈ ¾ of a word; 100 tokens ≈ 75 words. Varies by model. ([S5](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them))
- **Key terms:** **vocabulary** (the full list of known tokens), **BPE** (byte-pair encoding, the most common way to build the vocabulary), [[Context Window]] (token limit per request), [[Embedding]] (the vector a token ID is turned into inside the model).

```mermaid
flowchart TD
  A["Text: 'Unbelievable firewall rules'"] --> B["Split into subwords, e.g. 'Un' 'believ' 'able' ' firewall' ' rules'"]
  B --> C["Look up IDs in the vocabulary"]
  C --> D["IDs enter the model"]
  D --> E["Model outputs next token ID"]
  E --> F["Detokenizer turns IDs back into text"]
```
> [!info]
> The split shown is illustrative; every model family has its own tokenizer and splits differently.

| Field | Role of the topic there | Why it matters |
|---|---|---|
| LLM usage and cost | Input and output are billed per token ([S3](https://platform.claude.com/docs/en/build-with-claude/token-counting)) | Token count = cost |
| [[Context Window]] | Prompt size limits are measured in tokens ([S3](https://platform.claude.com/docs/en/build-with-claude/token-counting)) | Decides how much you can paste in |
| Multilingual use | Splitting is language-dependent; non-English text often needs more tokens per character ([S5](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them)) | The same message can cost more in Spanish or German |
| Payments security (other meaning) | Card numbers are replaced by surrogate tokens ([S6](https://listings.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf)) | Can reduce PCI DSS scope |

- *Professional sentence:* "The 50-page runbook is about 30K tokens, so it fits in the context window but we should cache it."

## 3. Level 3 — Expert: precise view

*For practitioners. Goal: the full, exact picture, including the terms around it.*

- **Formal definition:** Subword tokenization lets a model with a fixed vocabulary handle open-vocabulary text by encoding rare and unknown words as sequences of subword units; BPE was adapted from a compression algorithm for this purpose. ([S1](https://arxiv.org/abs/1508.07909))
- **Mechanics in detail (BPE):** start from a base vocabulary of characters (or the 256 byte values in byte-level BPE), count adjacent symbol pairs in the training corpus, merge the most frequent pair into a new symbol, repeat until vocabulary size = base size + number of merges. ([S2](https://huggingface.co/docs/transformers/tokenizer_summary))
- **Byte-level BPE:** using bytes as the base means every input can be encoded and no `<unk>` token is needed; GPT-2's vocabulary is 50,257 tokens (256 bytes + 50,000 merges + 1 end-of-text token). ([S2](https://huggingface.co/docs/transformers/tokenizer_summary))
- **Properties:** reversible and lossless, works on arbitrary text, compresses text to about 4 bytes per token on average. ([S4](https://github.com/openai/tiktoken))
- **Variants:** WordPiece (BERT family; merges by likelihood instead of frequency), Unigram (T5; prunes a large candidate set), SentencePiece (library that runs BPE or Unigram on raw text, treating spaces as `▁`, useful for languages without spaces). ([S2](https://huggingface.co/docs/transformers/tokenizer_summary))
- **Limits, edge cases, pitfalls:** the model sees tokens, not letters, so letter-level tasks (counting letters, spelling) are harder; splitting is language-dependent, raising cost for many non-English texts; token counts from counting APIs are estimates that can differ slightly from billed usage. ([S4](https://github.com/openai/tiktoken), [S5](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them), [S3](https://platform.claude.com/docs/en/build-with-claude/token-counting))
- **Other meanings:**
  - *Tokenization* (payments/security): replacing a primary account number (PAN) with a surrogate token. ([S6](https://listings.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf))
  - *Token* (auth): a credential such as a JWT or API token; unrelated to LLM tokens. ⚠️ unsourced
  - *Tokenization* (blockchain/finance): representing an asset as a digital token on a ledger. ⚠️ unsourced

| Related term | How it relates at expert level |
|---|---|
| [[Embedding]] | Each token ID indexes a learned vector that the model actually computes with |
| [[Transformer]] | Processes the token sequence with attention ([S7](https://arxiv.org/abs/1706.03762)) |
| [[Context Window]] | Max tokens (input + output) per request ([S3](https://platform.claude.com/docs/en/build-with-claude/token-counting)) |
| [[Prompt Caching]] | Cache thresholds and savings are counted in tokens |
| WordPiece / Unigram / SentencePiece | Alternative subword algorithms and tooling ([S2](https://huggingface.co/docs/transformers/tokenizer_summary)) |

## 4. Relation map
```mermaid
mindmap
  root(("Tokenization"))
    Prerequisites
      Text encoding UTF-8
      Vocabulary
    Methods
      Byte Pair Encoding
      WordPiece
      SentencePiece
    Feeds into
      Embedding
      Transformer
    Consequences
      Context Window limits
      Cost per token
      Prompt Caching
    Used by
      Large Language Model
      Prompt Engineering
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Large Language Model]] | Relative | Consumes and produces tokens |
| [[Embedding]] | Next step | Each token ID is turned into a vector of numbers |
| [[Transformer]] | Next step | Processes the sequence of token embeddings |
| [[Context Window]] | Relative | Max number of tokens per request |
| [[Prompt Caching]] | Relative | Cache thresholds and savings are counted in tokens |
| [[Prompt Engineering]] | Relative | Shorter, cleaner prompts use fewer tokens |

## 5. Tools & ways to work with it
- **Key question to ask:** "How many tokens is this, and is all of it needed?"
- **Practical methods & tools:** `tiktoken` for OpenAI models ([S4](https://github.com/openai/tiktoken)); Anthropic's free `/v1/messages/count_tokens` endpoint ([S3](https://platform.claude.com/docs/en/build-with-claude/token-counting)); trim boilerplate and duplicate context to save tokens.
- **Go deeper:** the Hugging Face tokenizer summary ([S2](https://huggingface.co/docs/transformers/tokenizer_summary)) and the original subword BPE paper ([S1](https://arxiv.org/abs/1508.07909)).

## 6. Memorize the core
- **Memory hook:** "**Tokens are the coins of AI**": you pay in them, the context window is a wallet that holds only so many, and every model mints its own currency.
- **Don't confuse with:** *LLM token* (text piece) vs *auth/API token* (credential) vs *payment tokenization* (data masking); *token* vs *word* (not 1:1).

## 7. Self-check
<details>
<summary>Q1 (Level 1): Roughly how many tokens are 1,500 English words?</summary>

About 2,000 tokens (1 token ≈ ¾ word), varying by model and text.
</details>

<details>
<summary>Q2 (Level 2): Why might a model miscount the letter "r" in "strawberry"?</summary>

It sees subword tokens, not individual letters, so character-level details aren't directly visible to it.
</details>

<details>
<summary>Q3 (Level 3): Why does byte-level BPE never need an unknown-token symbol?</summary>

Its base vocabulary is all 256 byte values, so any input text can be expressed as a sequence of known tokens.
</details>

## 8. Sources

Every factual claim above links to one of these with `([S<n>](<url>))`. All links are public (no login or paywall) and were opened when the note was written.

| # | Source | Publisher | Tier | Backs | Accessed |
|---|---|---|---|---|---|
| S1 | [Neural Machine Translation of Rare Words with Subword Units](https://arxiv.org/abs/1508.07909) | Sennrich, Haddow, Birch (arXiv / ACL 2016) | A | Subword BPE origin, purpose | 2026-12-16 |
| S2 | [Summary of the tokenizers](https://huggingface.co/docs/transformers/tokenizer_summary) | Hugging Face | B | BPE mechanics, byte-level BPE, GPT-2 vocab, variants | 2026-12-16 |
| S3 | [Token counting](https://platform.claude.com/docs/en/build-with-claude/token-counting) | Anthropic | A | Token-based billing and context limits, counting endpoint | 2026-12-16 |
| S4 | [tiktoken](https://github.com/openai/tiktoken) | OpenAI (GitHub) | A | Tokens as numbers, reversibility, ~4 bytes/token, subword example | 2026-12-16 |
| S5 | [What are tokens and how to count them?](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them) | OpenAI Help Center | A | Rules of thumb, language dependence | 2026-12-16 |
| S6 | [PCI DSS Tokenization Guidelines](https://listings.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf) | PCI Security Standards Council | A | Payment tokenization, scope reduction | 2026-12-16 |
| S7 | [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | Vaswani et al. (arXiv) | A | Transformer architecture | 2026-12-16 |

**Read further:** S5 for a quick start, S2 for how the algorithms work, S1 for the original idea.

**Source check:** sufficient; unsourced ⚠️ claims: two "other meanings" (auth token, asset tokenization), non-critical.

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
