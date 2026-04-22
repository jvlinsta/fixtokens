# BoundlessBPE: Breaking the Pre-tokenization Barrier

**Authors:** Craig W. Schmidt, Varshini Reddy, Chris Tanner (Kensho Technologies), Yuval Pinter (Ben-Gurion University)  
**Year:** 2025  
**arXiv:** 2504.00178  
**URL:** https://arxiv.org/html/2504.00178v1  
**Type:** Algorithm / new tokenizer design

---

## Abstract

Pre-tokenization regex patterns fix >90% of common words as single tokens before BPE training begins, preventing the algorithm from learning cross-word frequency patterns. BoundlessBPE introduces **supermerges** — merges across pretoken boundaries — and **token deletions** (based on PickyBPE IoS) to escape this constraint. A new regex pattern, BOUNDLESS_PATTERN, is also proposed.

## Core Contributions

### 1. Supermerges
Adjacent pretokens that are each represented as a single token can be merged into **superword tokens**:
```
" of" + " the"  →  " of the"
```
This allows BPE to capture cross-word collocations and distribute high-frequency words (like " the") across multiple superwords, flattening the token frequency distribution.

- Supermerges constitute **31.3%** of all merges overall, rising to **44.4%** in the later stages of training.

### 2. Token Deletions (PickyBPE integration)
After each merge, tokens with high Intersection over Self (IoS) are deleted to free vocabulary space for more useful tokens.

### 3. BOUNDLESS_PATTERN
A new pre-tokenization regex addressing known gaps in the GPT-2 / tiktoken patterns:
- Correct handling of combining Unicode marks
- camelCase and snake_case splitting (for code)
- English contractions
- Multi-character punctuation sequences

## Results

| Metric | Improvement vs. baselines |
|--------|--------------------------|
| Rényi efficiency | ≥21% improvement |
| Bytes per token | ≥19.7% increase |
| Vocabulary coverage on eval | 97.5% vs. 82–95% for BPE/WordPiece/Unigram |

## Relevance to This Project

**Most directly applicable paper to Phase 1a/1b.**

- BOUNDLESS_PATTERN is a drop-in replacement for the pre-tokenization regex — testable without retraining the LM (just measure tokenization statistics on held-out corpora).
- Supermerges require full tokenizer retraining but could be applied to Qwen3.5 / OLMo v2 via continued pretraining on the new tokenizer.
- Open question: can supermerge tokens be injected into an existing vocabulary by extending it, with only embedding-layer training?

The same author group produced "Tokenization Is More Than Compression" — BoundlessBPE is their constructive answer to the gaps they identified there.
