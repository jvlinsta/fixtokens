# AdaptBPE: From General Purpose to Specialized Tokenizers

**Authors:** Vijini Pilana Liyanage, François Yvon  
**Year:** 2026  
**Venue:** EACL 2026 (19th Conference of the European Chapter of the ACL, Rabat)  
**ACL Anthology:** 2026.eacl-long.119  
**URL:** https://aclanthology.org/2026.eacl-long.119  
**Code:** https://github.com/vijini/Adapt-BPE  
**Type:** Post-hoc tokenizer adaptation

---

## Abstract

Generic tokenizers waste vocabulary capacity on low-utility tokens when deployed in specialized domains or underrepresented languages. AdaptBPE proposes a **post-training vocabulary fine-tuning** strategy: identify tokens with low utility in the target domain corpus, and selectively replace them with more frequent domain-specific subwords — without retraining the LM.

## Method

1. Train or load a generic BPE tokenizer.
2. Compute token frequencies on the target domain corpus.
3. Identify **low-utility tokens**: rare in the target domain but occupying vocabulary slots.
4. Replace them with subwords that are frequent in the target domain but absent or merged poorly in the current vocabulary.
5. Fixed vocabulary size preserved throughout.
6. No LM weight updates required (tokenizer artifact only).

## Key Findings

- Adapted tokenizers compress domain corpora **more effectively** than baselines at the same vocabulary size.
- Improvements hold across both **generation** (perplexity, BLEU) and **classification** tasks.
- Effective across multiple languages, suggesting the approach generalizes beyond English domain adaptation.

## Distinction from Balde et al. (2024)

Both papers are called "AdaptBPE" but address different problems:

| Paper | Problem | Fix |
|-------|---------|-----|
| Liyanage & Yvon (EACL 2026) | Generic tokens waste capacity in target domain | Swap low-utility tokens for domain subwords |
| Balde et al. (EMNLP 2024) | Domain vocab appended at end → wrong merge priority | Reorder merges to respect domain token priority |

## Relevance to This Project

**Primary candidate for Phase 1c (domain vocabulary adaptation).**

- Directly applicable to OLMo v2 / Qwen3.5: adapt their tokenizers to a target domain (code, biomedical, a low-resource language) and measure perplexity / task gains.
- Non-invasive: tokenizer artifact changes only, no LM retraining needed for initial experiments.
- Code is available, which lowers the barrier to running ablations.
- Key ablation: compare Liyanage & Yvon adaptation vs. full tokenizer retraining from scratch on domain corpus — how much does post-hoc adaptation close the gap?
