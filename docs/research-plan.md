# Research Plan: Fixing BPE Tokenization

## Problem Statement

Standard BPE tokenization carries several well-documented deficiencies:

- **Pre-tokenization rigidity** — regex-based word splitting fixes >90% of common words as atomic tokens before BPE even runs, preventing the algorithm from learning cross-word frequency patterns (BoundlessBPE).
- **Under-trained / junk tokens** — intermediate merge products accumulate in the vocabulary and receive insufficient training signal (PickyBPE).
- **Vocabulary-domain mismatch** — generic tokenizers waste capacity on low-utility tokens when applied to specialized domains or low-resource languages (AdaptBPE EACL 2026).
- **Vocabulary ordering artifact** — appending domain-specific tokens at the end of a pretrained vocabulary causes BPE merge rules to deprioritize them (AdaptBPE EMNLP 2024).
- **Compression ≠ quality** — optimizing for token count minimization does not improve downstream performance; morphological alignment matters more (Schmidt et al. 2024).

---

## Phase 1 — Training-Free Heuristics (Non-Invasive)

No model weight changes. Modify the tokenizer artifact only.

### 1a: Pre-tokenization redesign
- Replace the default regex pattern with BOUNDLESS_PATTERN or a morphology-aware alternative.
- Expected gain: better handling of code, camelCase, contractions, combining marks.
- Baseline: measure Rényi efficiency and bytes-per-token before/after.

### 1b: Vocabulary pruning (PickyBPE)
- Identify and remove intermediate "junk" merges via Intersection over Self (IoS) scoring.
- Drop low-frequency / high-IoS tokens; replace with more useful merges.
- Metric: vocabulary coverage on eval corpus, downstream perplexity.

### 1c: Domain vocabulary adaptation (AdaptBPE-style)
- For a target domain corpus, swap low-utility generic tokens for frequent domain subwords.
- Re-order domain-specific entries to respect BPE merge priority.
- Measure: compression ratio on domain corpus, classification/summarisation accuracy.

### 1d: Incremental re-tokenization
- For live/streaming applications: implement localized re-tokenization around edits rather than full re-tokenization.
- Measure: latency, token stability on modified spans.

---

## Phase 2 — Auxiliary Prediction Model

Train a lightweight scorer/reranker on top of a frozen base tokenizer.

- Input: candidate tokenization sequences for a given span.
- Output: score predicting downstream model performance (proxy: perplexity, task accuracy).
- Architecture candidates: small transformer head, token-level CRF, beam search re-scorer.
- Open question: what supervision signal? Perplexity delta? Human annotation of ambiguous splits?

---

## Phase 3 — RL Training (Tokenization Reward Model)

Learn a tokenization policy jointly with or prior to LM training.

- Define a reward: e.g., BLEU/Rouge improvement, downstream task accuracy delta, or token efficiency gain.
- Explore RLHF-style loop: tokenizer policy → LM forward pass → reward → policy gradient update.
- Alternative: formulate as a structured prediction problem and train with minimum-risk.
- Risk: computational cost; need clear stopping criterion and reward specification.

---

## Phase 4 — Domain Ablations

Controlled experiments to isolate the effect of tokenization choices.

### Corpora
- General web text (C4, Dolma)
- Code (The Stack)
- Scientific/biomedical (PubMed, S2ORC)
- Low-resource languages

### Models
- **Qwen3.5** — known pretraining distribution, strong multilingual baseline.
- **OLMo v2** — fully open weights + data, enables controlled ablations without confounding data unknowns.

### Measurements
- Bytes per token, Rényi efficiency, vocabulary coverage
- Downstream: perplexity, MMLU, coding benchmarks, multilingual NER/QA
- Token fertility per language/domain

---

## Open Questions

1. Can BoundlessBPE supermerges be applied post-hoc to an existing tokenizer without retraining the LM?
2. What is the minimum domain corpus size for AdaptBPE vocabulary swaps to be beneficial?
3. Is there a principled way to set the IoS threshold in PickyBPE, or is it task-dependent?
4. How do tokenization fixes interact with quantization and speculative decoding?
