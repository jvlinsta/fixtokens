# BPE Gets Picky: Efficient Vocabulary Refinement During Tokenizer Training

**Authors:** Pavel Chizhov, Catherine Arnett, Elizaveta Korotkova, Ivan P. Yamshchikov  
**Year:** 2024  
**Venue:** EMNLP 2024 (main conference)  
**ACL Anthology:** 2024.emnlp-main.925  
**URL:** https://aclanthology.org/2024.emnlp-main.925  
**Type:** Algorithm / tokenizer modification

---

## Abstract

Standard BPE accumulates "junk" intermediate tokens — merge products that appear in the vocabulary but receive negligible training signal because they are immediately consumed by further merges. PickyBPE introduces a deletion step during training that removes these tokens, freeing vocabulary slots for more useful entries.

## Core Concept: Intersection over Self (IoS)

For a token `t`, IoS measures how often `t` appears as a strict substring of another vocabulary token. A high IoS score indicates `t` is almost always consumed by a longer merge and therefore effectively untrained.

```
IoS(t) = count(t appears inside longer token) / count(t total)
```

Tokens exceeding an IoS threshold are **deleted** and their vocabulary slot is recycled for the next BPE merge.

## Method

1. Run standard BPE merge step.
2. After each merge, score all tokens by IoS.
3. Delete tokens above threshold; mark their slots available.
4. Continue until target vocabulary size reached.
5. Result: same vocabulary size, but fewer junk tokens and more coverage.

## Key Findings

- Eliminates under-trained tokens without degrading compression rate.
- Downstream task performance improves or stays flat — never degrades.
- Vocabulary coverage on held-out evaluation data increases.
- Compatible with any BPE-based tokenizer training pipeline.

## Connection to BoundlessBPE

BoundlessBPE's "Token Deletions" variant directly builds on PickyBPE, applying the same IoS-based deletion mechanism in the context of superword merges. PickyBPE is therefore a prerequisite concept for understanding BoundlessBPE.

## Relevance to This Project

**Phase 1b (vocabulary pruning)** is essentially PickyBPE applied post-hoc or during re-training. Key questions for our work:
- Can IoS-based deletion be applied to an already-trained tokenizer without LM retraining?
- What is the right IoS threshold for different domain/language settings?
- How does token deletion interact with tokenizer continuations for OLMo v2 / Qwen3.5?
