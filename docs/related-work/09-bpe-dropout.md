# BPE-Dropout: Simple and Effective Subword Regularization

**Authors:** Ivan Provilkov, Dmitrii Emelianenko, Elena Voita  
**Year:** 2020  
**Venue:** ACL 2020  
**arXiv:** 1910.13267  
**URL:** https://arxiv.org/abs/1910.13267  
**Type:** Subword regularization / segmentation modification

---

## Abstract

Standard BPE is deterministic: for a given vocabulary, each word has a single fixed segmentation. This blocks the model from learning compositional structure robustly and leaves it fragile to segmentation noise. Prior work (Kudo, 2018) addressed this only by switching tokenizer families (Unigram LM). BPE-Dropout shows BPE itself can produce multiple segmentations — by stochastically skipping merges during segmentation — while keeping the same vocabulary and inference-time behavior. Used at training only, it yields up to **+3 BLEU** over BPE and **+0.9 BLEU** over Kudo's subword regularization on machine translation.

## Core Concept: Stochastic Merge Dropping

Standard BPE segmentation greedily applies merges in priority order. BPE-Dropout modifies the segmentation loop:

1. At each merge step, independently drop the candidate merge with probability `p`.
2. Dropped merges are skipped for this segmentation pass only; the vocabulary is unchanged.
3. The result is a distribution over segmentations of the same word from the same BPE model.

```
Word: "unrelated"
p = 0:    [unrelated]            (deterministic BPE)
p > 0:    [un, related]
          [un, relate, d]
          [u, n, relate, d]
          ...
```

## Method

- **Training:** Apply BPE-Dropout with `p ≈ 0.1` (typical for source side) to produce varied segmentations each epoch — acts as data augmentation over segmentation.
- **Inference:** Set `p = 0`; standard deterministic BPE is recovered.
- **No tokenizer retraining** and **no vocabulary change** are required — only the segmentation procedure at training time is modified.

## Key Findings

| Setting | Improvement |
|---------|-------------|
| BPE-Dropout vs. standard BPE (MT) | up to +3 BLEU |
| BPE-Dropout vs. Kudo (2018) subword regularization | up to +0.9 BLEU |
| Larger gains on low-resource / small-data pairs | Yes |
| Benefit shrinks as training data grows | Yes — still positive |

- Dropout on the source side helps more than on the target side.
- Gains come from improved compositionality of rare-word representations and robustness to segmentation perturbations.

## Limitations

- Benchmarks are machine translation (Transformer seq2seq); transfer to autoregressive LM pretraining is plausible but not directly measured in the paper.
- Introduces a hyperparameter `p` that must be tuned per task / data scale.
- Training-time only: does not fix any vocabulary pathology (junk tokens, domain gaps) — only exposes the model to segmentation variation.

## Connection to Other Work

- **Kudo (2018) Unigram LM subword regularization** is the prior art; BPE-Dropout matches or exceeds it without changing tokenizer family.
- Complementary to vocabulary-quality fixes: PickyBPE (`04-bpe-gets-picky.md`) and BoundlessBPE (`05-boundless-bpe.md`) improve *what* is in the vocabulary; BPE-Dropout improves *how* the model learns to use whatever vocabulary it has.
- Orthogonal to AdaptBPE (`06-adapt-bpe-specialized.md`, `07-adaptive-bpe-finetuning.md`): domain adaptation changes vocabulary; BPE-Dropout perturbs segmentation.

## Relevance to This Project

**Candidate regularizer for any training / finetuning phase (Phase 1c, Phase 4 domain ablations, Phase 2 auxiliary model training).**

- Zero-cost to combine with an improved tokenizer — dropout operates on the segmentation procedure, not the vocabulary, so it stacks with BOUNDLESS_PATTERN, PickyBPE deletions, or AdaptBPE extensions.
- For OLMo v2 / Qwen3.5 finetuning experiments with limited domain data, BPE-Dropout is a cheap robustness baseline to include — a fair comparison must disentangle "better tokenizer" from "better segmentation exposure."
- Relevant to Phase 2 (auxiliary prediction model): if the model is trained to score tokenization quality, exposing it to multiple valid segmentations per word during training is a natural augmentation.
- Open question: does BPE-Dropout reduce the fragility / adversarial sensitivity of tokenization noted in the incremental re-tokenization work (`08-incremental-retokenization.md`)? Both touch on "token stability" from opposite directions — Dropout embraces variation, incremental retokenization minimizes it.
