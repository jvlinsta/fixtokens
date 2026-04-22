# Fundamentals of Tokenization in Language Processing

**Source:** SD-AI Blog, December 2025  
**URL:** https://sd-ai.co.uk/2025/12/02/fundamentals-of-tokenization-in-language-processing/  
**Type:** Tutorial / Explainer

---

## Summary

An accessible introduction to how tokenization works in LLMs, covering why character-level and word-level tokenization fail, how BPE finds the statistical middle ground, and the practical tradeoffs of modern byte-level BPE.

## Key Points

- Tokens are the atomic units LLMs process; subword tokenization balances vocabulary size against sequence length.
- BPE algorithm: start with characters → count pair frequencies → merge most frequent → repeat to target vocab size (typically 50k–100k tokens).
- Modern implementations use **byte-level BPE** (GPT-2 style): first encode text as UTF-8 bytes, then run BPE — guarantees any Unicode input is representable without UNK tokens.
- The example "understanding" → "under" + "standing" illustrates morphological compositionality as an emergent property.
- Tradeoffs acknowledged: vocabulary size vs. memory usage vs. processing speed; cross-lingual fertility differences mentioned but not deeply analyzed.

## Limitations Noted

- Brief mention of the need to reduce token count disparities across languages.
- Languages with non-Latin scripts remain underserved by tokenizers trained on English-dominant corpora.
- No empirical analysis; purely conceptual.

## Relevance to This Project

Useful onboarding reference. Establishes the baseline understanding of BPE that motivates our work: what BPE does well (subword compositionality, open vocabulary) and where it falls short (language imbalance, arbitrary pre-tokenization boundaries).
