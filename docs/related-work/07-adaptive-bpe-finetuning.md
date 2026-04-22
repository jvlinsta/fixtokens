# Adaptive BPE Tokenization for Enhanced Vocabulary Adaptation in Finetuning Pretrained Language Models

**Authors:** Gunjan Balde, Soumyadeep Roy, Mainack Mondal, Niloy Ganguly  
**Year:** 2024  
**Venue:** EMNLP Findings 2024  
**arXiv:** 2410.03258  
**URL:** https://arxiv.org/abs/2410.03258  
**Type:** Vocabulary adaptation for finetuning

---

## Abstract

When finetuning a pretrained LM on a domain-specific corpus, practitioners typically extend the existing vocabulary by appending new tokens at the end. However, BPE merge rules are applied in order: earlier vocabulary entries take priority. Appended domain tokens therefore get deprioritized and tokenized poorly. This paper diagnoses this artifact and proposes **AdaptBPE**: a modified initialization that applies longest-string matching on newly added vocabulary before character-level tokenization, ensuring domain tokens receive appropriate merge priority.

## Problem in Detail

Standard vocabulary extension flow:
```
Pretrained vocab: [token_0, ..., token_N]  (merge priority = position in list)
Domain extension: [token_0, ..., token_N, domain_1, ..., domain_K]
                                           ^^^ lowest priority — always character-split first
```
Result: domain-specific terms that should tokenize as single units get fragmented into subwords.

## Fix: AdaptBPE Initialization

1. For a new input span, first apply **longest-string matching** against the domain vocabulary extension.
2. Any matched domain terms are locked as single tokens.
3. Remaining characters undergo standard BPE tokenization.
4. Effectively: domain tokens behave as if they were in the original vocabulary.

## Results

| Task | Improvement |
|------|-------------|
| Classification accuracy | +3.57% |
| Summarization (Rouge-L) | +1.87% |
| Human eval (faithfulness) | Significant improvement on high-OOV summaries |

## Relevance to This Project

**Directly actionable for Phase 1c / Phase 4 domain ablations.**

When running finetuning experiments on OLMo v2 or Qwen3.5 with domain corpora:
- Always use AdaptBPE-style initialization when extending their vocabularies, not naive appending.
- This is a near-zero-cost fix that should be the default in any domain adaptation experiment.
- Also relevant when evaluating Phase 2 (auxiliary prediction model): the model should not need to compensate for an easily-fixed initialization artifact.

## Distinction from Liyanage & Yvon (EACL 2026)

See [06-adapt-bpe-specialized.md](06-adapt-bpe-specialized.md) for a side-by-side comparison. These papers are complementary: apply Balde et al. fix during finetuning, and Liyanage & Yvon for standalone tokenizer adaptation.
