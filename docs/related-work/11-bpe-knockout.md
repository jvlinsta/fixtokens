# BPE-knockout: Pruning Pre-existing BPE Tokenisers with Backwards-compatible Morphological Semi-supervision

**Authors:** Thomas Bauwens, Pieter Delobelle  
**Year:** 2024  
**Venue:** NAACL 2024  
**ACL Anthology:** 2024.naacl-long.324  
**URL:** https://aclanthology.org/2024.naacl-long.324/  
**Type:** Algorithm / tokenizer modification

---

## Abstract

Standard BPE training is unsupervised and morphologically blind. This often results in vocabulary units that are concatenations of partial morphemes (e.g., crossing a compound boundary), which prevents consistent representation of intra-word patterns and bloats the vocabulary. BPE-knockout identifies these "blameworthy" BPE merges using morphological semi-supervision and removes the resulting subwords from the vocabulary. Crucially, it does this in a backwards-compatible way: removing a token does not impede the use of longer tokens that relied on it during training. The method improves morphological alignment in English, Dutch, and German, and improves downstream performance on token-based tasks even when applied to existing, pretrained LMs (via continued pretraining).

## Core Concept: Morphologically Blameworthy Merges

A BPE merge is considered "blameworthy" if it combines characters or subwords across a true morphological boundary (e.g., a derivational affix boundary or a compound word boundary) in a way that obscures the underlying morphemes.

If the vocabulary contains these cross-boundary tokens, the model is forced to learn redundant representations for the same root meaning, and the tokenizer's segmentation positions will not align with the linguistic structure of the word.

## Method

1. **Identify:** Use morphological analyzers or dictionaries (semi-supervision) to identify which tokens in a pretrained BPE vocabulary cross morphological boundaries.
2. **Knockout (Prune):** Remove these blameworthy tokens from the vocabulary.
3. **Backwards Compatibility:** If token `C` (blameworthy) was formed by `A + B`, and later `D` was formed by `C + X`, removing `C` does not invalidate `D`. The tokenizer is adjusted so that `D` can still be formed (effectively acting as if `D` was formed by `A + B + X`).

## Key Findings

| Metric | Effect of BPE-knockout |
|--------|------------------------|
| Morphological alignment | Improved segmentation at derivational/compound boundaries (EN, NL, DE) |
| Vocabulary size | Reduced (bloat removed) |
| Downstream task performance | Improved on token-based tasks (tested on Dutch RoBERTa) |
| Pretraining salvageability | Can be applied to existing LMs via continued pretraining |

## Connection to Other Work

- **Morphological alignment:** Directly supports the central claim of Schmidt et al. 2024 (`03-tokenization-more-than-compression.md`) that morphological alignment is the true driver of tokenizer performance, not compression.
- **Vocabulary Pruning:** Like PickyBPE (`04-bpe-gets-picky.md`) and LiteToken (`10-litetoken.md`), BPE-knockout removes tokens from an existing vocabulary. However, while PickyBPE and LiteToken use statistical frequency (IoS / usage frequency) to identify "junk" tokens, BPE-knockout uses explicit linguistic/morphological knowledge.
- **Post-hoc modification:** Like LiteToken and AdaptBPE (`06-adapt-bpe-specialized.md`), it modifies a pretrained tokenizer. BPE-knockout explicitly demonstrates that LMs can recover from this pruning via continued pretraining.

## Relevance to This Project

**Directly applicable to Phase 1b (vocabulary pruning) and Phase 4 (domain ablations).**

- **Phase 1b:** Provides a linguistically-motivated alternative (or complement) to statistically-motivated pruning like PickyBPE/LiteToken. We should consider whether morphological semi-supervision is feasible for our target domains, or if statistical methods are sufficient proxies.
- **Continued Pretraining:** The finding that an existing LM (like RoBERTa, or in our case, OLMo v2 / Qwen3.5) can be salvaged via continued pretraining after vocabulary pruning is a crucial validation of our planned methodology for testing tokenizer improvements on pretrained weights.
- **Open question:** Does statistical pruning (IoS) implicitly remove morphologically blameworthy merges, or are these two sets of "bad" tokens disjoint? Comparing the tokens removed by LiteToken vs. BPE-knockout would be a valuable analysis.
