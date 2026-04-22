# Incremental Re-tokenization in BPE-trained SentencePiece Models

**Author:** Simon Hellsten  
**Year:** 2024  
**Institution:** Umeå University, Department of Computing Science  
**Repository:** diva2:1843124 (Umeå DiVA portal)  
**URL:** https://umu.diva-portal.org/smash/get/diva2:1843124/FULLTEXT01.pdf  
**Type:** MSc Thesis

---

## Abstract

When text is edited (a character inserted, a word changed), naively re-tokenizing the entire document is wasteful. This thesis develops and evaluates an **incremental re-tokenization algorithm** for BPE-trained SentencePiece models that limits reprocessing to text regions around the edit, rather than the full document.

## Core Idea

After a local text edit, most tokens in the document are stable — only tokens adjacent to the modification point are potentially affected. The algorithm:

1. Identifies the minimal **affected span** around the edit.
2. Re-tokenizes only that span.
3. Merges the new local tokenization back into the full sequence.

This is analogous to incremental parsing in compilers: avoid re-processing unchanged structure.

## Results

- Outperforms full re-tokenization in time efficiency, especially for large documents.
- The performance gap grows with document size (affected span is O(1) while full re-tokenization is O(n)).

## Limitations

- Thesis scope: tested on SentencePiece BPE only; generalization to tiktoken-style BPE or other frameworks not evaluated.
- Token boundary effects at the edge of the affected span require careful handling to avoid inconsistencies.
- Future work suggested: predictive models for token stability to further narrow the affected span.

## Relevance to This Project

**Relevant to Phase 1d and any streaming / interactive application.**

- If we deploy an improved tokenizer in a code editor, chat interface, or document processing pipeline, full re-tokenization on every keystroke is prohibitive.
- The incremental approach is also relevant to Phase 2 (auxiliary prediction model): if the model predicts tokenization quality, it should only re-score regions where tokenization changed.
- The "token stability" concept raised here connects to a deeper question: which BPE merge decisions are robust to small input perturbations, and which are fragile? Fragile tokenization is a known adversarial vulnerability.
