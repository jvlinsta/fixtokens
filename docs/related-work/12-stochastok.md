# StochasTok: Improving Fine-Grained Subword Understanding in LLMs

**Authors:** Anya Sims, Thom Foster, Klara Kaleb, Tuan-Duy H. Nguyen, Joseph Lee, Jakob N. Foerster, Yee Whye Teh, Cong Lu  
**Year:** 2025 (updated 2026)  
**arXiv:** 2506.01687  
**URL:** https://arxiv.org/abs/2506.01687  
**Type:** Algorithm / tokenizer modification / subword regularization

---

## Abstract

LLMs struggle with fine-grained subword tasks (like spelling, character counting, or wordplay) because standard tokenization obscures the internal structure of words. Existing solutions like character-level tokenization or standard BPE-Dropout are computationally expensive or yield inconsistent results. StochasTok introduces a simple, efficient stochastic tokenization scheme that randomly splits tokens during training, allowing the model to "see" their internal structure. Pretraining with StochasTok substantially improves downstream performance on subword-level tasks (character counting, substring identification, math). Crucially, it can also be applied during post-training to instill subword understanding into existing pretrained models without training from scratch.

## Core Concept: Stochastic Token Splitting

Unlike BPE-Dropout (`09-bpe-dropout.md`), which stochastically skips BPE merges during the tokenization process, StochasTok operates as a simpler, direct splitting mechanism. During training, tokens are randomly split into smaller sub-components (down to the character level).

This forces the LM to learn that the semantic meaning of a word is distributed across its characters, and explicitly exposes the spelling and internal structure of the word to the model's attention mechanism.

## Method

1. **Training:** Apply StochasTok to randomly split tokens in the training corpus.
2. **Inference:** Revert to standard deterministic tokenization (or potentially use StochasTok if subword generation is required, though the paper emphasizes training-time application).
3. **Integration:** Can be applied during pretraining from scratch, or during a post-training/finetuning phase on an already pretrained model.

## Key Findings

| Task Category | Effect of StochasTok |
|---------------|----------------------|
| Character counting ("How many r's in strawberry?") | Substantial improvement |
| Substring identification / Wordplay | Substantial improvement |
| Math tasks (multi-digit numbers) | Substantial improvement |
| Computational cost | Lower than character-level models |

## Connection to Other Work

- **Direct evolution of BPE-Dropout (`09-bpe-dropout.md`):** Both are stochastic training-time regularizers. StochasTok claims to be simpler and more efficient than BPE-Dropout while specifically targeting the "spelling/character-awareness" failure modes of LLMs.
- **Alternative to Vocabulary Fixes:** While PickyBPE (`04-bpe-gets-picky.md`), BoundlessBPE (`05-boundless-bpe.md`), and BPE-knockout (`11-bpe-knockout.md`) try to create a *better* deterministic vocabulary, StochasTok accepts the existing vocabulary but forces the model to learn its internal character composition through stochastic splitting.
- **Post-training applicability:** Like BPE-knockout and LiteToken (`10-litetoken.md`), StochasTok is explicitly shown to work when applied to an already pretrained model via post-training.

## Relevance to This Project

**Directly applicable to Phase 1c (domain adaptation) and Phase 4 (domain ablations), specifically as a training technique.**

- **Phase 4 (Ablations):** If we are testing whether a new tokenizer (e.g., BoundlessBPE) improves subword tasks (like math or spelling), StochasTok is a critical baseline. We need to know if the improvement comes from the *vocabulary* or just from *exposing the model to subwords*.
- **Post-training on OLMo v2 / Qwen3.5:** The paper explicitly demonstrates that StochasTok works during post-training. We can apply this immediately to our target models during finetuning to see if it fixes their subword-level blind spots without needing to change their tokenizers at all.
- **Open question:** How does StochasTok's random splitting interact with the morphological boundaries discussed in BPE-knockout? Does random splitting accidentally create the same "blameworthy" cross-boundary fragments that BPE-knockout tries to eliminate?
