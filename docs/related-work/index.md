# Related Work — Annotated Bibliography

Papers and articles relevant to fixing BPE tokenization in language models, organized by theme.

---

## Foundations & Background

| # | Title | Source | Notes file |
|---|-------|--------|------------|
| 1 | Fundamentals of Tokenization in Language Processing | Blog (SD-AI, 2025) | [notes](01-fundamentals-of-tokenization.md) |
| 2 | Implementing BPE from Scratch | Blog (Ivan Leo) | [notes](02-implementing-bpe.md) |

## Diagnosing BPE Problems

| # | Title | Authors | Venue | Notes file |
|---|-------|---------|-------|------------|
| 3 | Tokenization Is More Than Compression | Schmidt et al. | arXiv 2024 | [notes](03-tokenization-more-than-compression.md) |
| 4 | BPE Gets Picky | Chizhov et al. | EMNLP 2024 | [notes](04-bpe-gets-picky.md) |

## Improving the Tokenizer (Training-Free / Post-Hoc)

| # | Title | Authors | Venue | Notes file |
|---|-------|---------|-------|------------|
| 5 | BoundlessBPE | Schmidt et al. | arXiv 2025 | [notes](05-boundless-bpe.md) |
| 6 | AdaptBPE: General Purpose to Specialized Tokenizers | Liyanage & Yvon | EACL 2026 | [notes](06-adapt-bpe-specialized.md) |
| 7 | Adaptive BPE for Vocabulary Adaptation in Finetuning | Balde et al. | EMNLP Findings 2024 | [notes](07-adaptive-bpe-finetuning.md) |

## Efficiency & Runtime

| # | Title | Authors | Venue | Notes file |
|---|-------|---------|-------|------------|
| 8 | Incremental Re-tokenization in BPE SentencePiece | Hellsten | MSc Thesis, Umeå Univ. 2024 | [notes](08-incremental-retokenization.md) |

---

## Key Themes Across Papers

- **Pre-tokenization is the bottleneck** — BoundlessBPE and Schmidt et al. 2024 both show that regex-based word splitting constrains BPE more than the merge algorithm itself.
- **Vocabulary quality > compression** — PickyBPE and Schmidt et al. 2024 independently show that raw token count minimization is the wrong optimization target.
- **Domain gap is a first-order concern** — Both AdaptBPE papers show significant gains from domain-specific vocabulary adjustment without any LM retraining.
- **Morphological alignment matters** — Schmidt et al. 2024 identify this as the real driver of tokenizer performance.
