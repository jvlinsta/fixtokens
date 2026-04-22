# Tokenization Is More Than Compression

**Authors:** Craig W. Schmidt, Varshini Reddy, Haoran Zhang, Alec Alameddine, Omri Uzan, Yuval Pinter, Chris Tanner  
**Year:** 2024  
**arXiv:** 2402.18376  
**URL:** https://arxiv.org/html/2402.18376v2  
**Type:** Empirical study

---

## Abstract

Challenges the dominant assumption that tokenization quality is driven by compression efficiency. Introduces PathPiece — a shortest-path tokenizer that minimizes token count — to isolate compression effects. Trains 64 LMs (350M–2.4B params) across 18 tokenization variants. Finds compression is a poor predictor of downstream performance.

## Methods

- **PathPiece:** Builds a directed acyclic graph over the input; finds minimum token-count segmentation via shortest path. Enables controlled manipulation of compression independent of vocabulary construction.
- **Experimental grid:** 3 components varied independently — pre-tokenization pattern, vocabulary construction algorithm, segmentation strategy.
- **Models:** 350M–2.4B parameters trained from scratch on each tokenizer variant.
- **Metrics:** Downstream accuracy on classification, QA, generation; corpus token count (compression proxy).

## Key Findings

| Finding | Detail |
|---------|--------|
| Compression ↛ accuracy | Corpus token count has only −0.241 correlation with downstream accuracy |
| Top algorithms equivalent | BPE, Unigram, WordPiece, PathPiece are statistically indistinguishable on downstream tasks |
| Pre-tokenization dominates | Morphological alignment of pre-tokenization pattern matters more than the merge algorithm |
| BPE init is best | Vocabulary construction seeded from large BPE vocabularies outperforms n-gram initialization |
| Vocab size plateau | Performance is flat across 32K–50K vocabulary sizes |

## Relevance to This Project

**Central negative result:** there is no free lunch from compression-focused tokenizer improvements alone. This motivates our shift toward morphologically-informed pre-tokenization (Phase 1a), vocabulary quality metrics like IoS (Phase 1b), and domain alignment (Phase 1c) rather than raw compression maximization.

Directly cited by BoundlessBPE and PickyBPE — understanding this paper is prerequisite context for both.
