---
title: Tokenization
aliases: [Tokens, Token, Tokenizer, LLM Tokens, Byte Pair Encoding, BPE]
area: General
parent: "[[General]]"
tags: [topic, ai, large-language-models, nlp]
related: ["[[Large Language Model]]", "[[Context Window]]", "[[Prompt Engineering]]", "[[Prompt Caching]]", "[[Transformer]]", "[[Embedding]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
review_interval: 1
confidence:
status: new
---

# Tokenization

> **Core in one line:** Splitting text into tokens, the units LLMs read, write and bill.

## 1. Definition
- **Simple:** Before an AI reads your text, it chops it into small pieces (whole words, word parts or symbols) and turns each piece into a number.
- **Precise:** The process of mapping a string to a sequence of integer IDs from a fixed vocabulary of subword units, typically learned with byte-pair encoding (BPE) or similar algorithms; a [[Large Language Model]] processes, limits and prices text in these tokens.
- **Other meanings:**
  - *Tokenization* (payments/security): replacing sensitive data such as a card number with a non-sensitive placeholder token.
  - *Tokenization* (blockchain/finance): representing an asset as a digital token on a ledger.
  - *Token* (auth): a credential such as a JWT or API token; unrelated to LLM tokens.

## 2. In a sentence
- *Everyday:* "My long German text used more of the free limit because German words split into more tokens."
- *Professional:* "The 50-page runbook is about 30K tokens, so it fits in the context window but we should cache it."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| LLM usage and cost | Input and output are billed per token | Token count = cost and latency |
| [[Context Window]] | Limit is measured in tokens | Decides how much you can paste in |
| Model quirks | Model sees tokens, not letters | Explains bad letter-counting, odd spelling or math slips |
| Multilingual use | Non-English often needs more tokens per word | Same text can cost more in German, far more in some scripts |
| Payments security (other meaning) | PCI DSS scope reduction | Card data replaced by tokens |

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

## 5. How it works
```mermaid
flowchart TD
  A["Text: 'Unbelievable firewall rules'"] --> B["Split into subwords: 'Un' 'believ' 'able' ' firewall' ' rules'"]
  B --> C["Look up IDs in vocabulary, e.g. 1234, 5678"]
  C --> D["IDs become embeddings and enter the model"]
  D --> E["Model outputs next token ID"]
  E --> F["Detokenizer turns IDs back into text"]
```
> The split shown is illustrative; every model family has its own tokenizer and splits differently.

- **BPE idea:** start from bytes/characters, repeatedly merge the most frequent neighbouring pair into a new token, until the vocabulary reaches its target size (tens to hundreds of thousands of tokens).
- **Rules of thumb for English** ⚠️ approximate, varies by model: 1 token ≈ 4 characters ≈ ¾ of a word; 100 tokens ≈ 75 words.
- **Common words** are one token; rare words, names, code identifiers and non-English text split into several.
- **Spaces and capitalization matter:** `" Firewall"` and `"firewall"` can be different tokens.

## 6. Tools & ways to work with it
- **Mental model / analogy:** LEGO bricks: the model can't see the words themselves, only the standard bricks they were built from. Common words are one big brick, rare words are many small ones.
- **Key question to ask:** "How many tokens is this, and is all of it needed?"
- **Practical methods & tools:** OpenAI's web Tokenizer and `tiktoken` library; Anthropic's token-counting API endpoint; check `usage` fields in API responses; trim boilerplate and duplicate context to save tokens.
- **Go deeper:** Vendor docs on token counting, explainers on byte-pair encoding, Hugging Face tokenizers documentation.

## 7. Memorize the core
- **Memory hook:** "**Tokens are the coins of AI**": you pay in them, the context window is a wallet that holds only so many, and every model mints its own currency.
- **Don't confuse with:** *LLM token* (text piece) vs *auth/API token* (credential) vs *payment tokenization* (data masking); *token* vs *word* (not 1:1).

## 8. Self-check
<details>
<summary>Q1: Roughly how many tokens are 1,500 English words?</summary>

About 2,000 tokens (1 token ≈ ¾ word), varying by model and text.
</details>

<details>
<summary>Q2: Why might a model miscount the letter "r" in "strawberry"?</summary>

It sees subword tokens, not individual letters, so character-level details aren't directly visible to it.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
-
