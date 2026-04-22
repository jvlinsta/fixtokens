# Implementing BPE from Scratch

**Source:** Ivan Leo's Blog  
**URL:** https://ivanleo.com/blog/implementing-bpe  
**Type:** Implementation walkthrough

---

## Summary

Step-by-step construction of a BPE tokenizer from raw bytes, with three progressively optimized versions culminating in an 8.3× speedup over the naive baseline.

## Algorithm Walkthrough

1. Encode input text as UTF-8 bytes (256 base tokens).
2. Count all adjacent byte pairs across the corpus.
3. Merge the most frequent pair into a new token; update counts.
4. Repeat until target vocabulary size reached.

## Optimizations Described

| Optimization | Mechanism | Effect |
|---|---|---|
| Parallel pre-tokenization | Multi-core word counting | Linear speedup in corpus scan |
| In-place list mutation | Avoid dict reconstruction per merge | Reduced allocation overhead |
| Inverted index (pair → word locations) | O(1) lookup of affected positions after a merge | Only adjacent pairs need count updates |

### Key Insight
After a merge of pair `(a, b)`, only pairs `(x, a)`, `(a, b)`, `(b, y)` change counts. An inverted index that maps each pair to its occurrence positions makes this surgical — no full rescan needed.

## Limitations Implied

- The implementation is single-tokenizer, offline: the full corpus must be seen before any merges.
- No handling of pre-tokenization regex; assumes whitespace-split words as atomic units.
- Greedy merge order (highest count first) is deterministic but not globally optimal.

## Relevance to This Project

Concrete reference for anyone modifying or extending the BPE training loop (e.g., implementing PickyBPE deletions, BoundlessBPE supermerges, or an incremental variant). The inverted index pattern is directly reusable in an online/streaming retokenization setting.
