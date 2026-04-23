# Novel Contribution: Framing and Evaluation Plan

## The Gap This Work Fills

Schmidt et al. (2024) established that **compression efficiency does not predict downstream task performance** — the standard optimization target for BPE is the wrong one. Yet no existing work offers a principled replacement objective. Existing fixes (PickyBPE, BoundlessBPE, AdaptBPE) improve tokenizers through hand-designed heuristics, each targeting a specific known pathology. They have no unified objective and no way to know when they are done.

**Our claim:** tokenization quality can be *learned*. We propose to train a reward model that predicts downstream performance from tokenization decisions, and use it to drive a tokenizer improvement loop — first as a scorer, then as a training signal.

---

## Core Novel Contributions

### 1. TokenRM: A Reward Model for Tokenization Quality

A lightweight model trained to predict downstream LM performance (perplexity, task accuracy) from tokenization properties of a span, without running the full LM forward pass.

**Inputs to TokenRM:**
- Token sequence for a given text span (or multiple candidate segmentations)
- Derived features: token length distribution, fertility, subword morphological alignment score, IoS scores, cross-pretoken boundary count

**Output:** scalar quality score correlating with downstream metric

**Training signal:** collected offline — enumerate tokenization variants for a fixed text corpus, run a small LM on each, record perplexity delta. Train TokenRM to predict this delta.

**Why this is novel:**
- Schmidt et al. diagnose that compression doesn't predict quality; we close the loop by *learning* what does.
- Enables cheap, differentiable tokenization quality estimation — no LM forward pass needed at tokenizer design time.
- Subsumes and unifies the heuristics: PickyBPE's IoS, BoundlessBPE's Rényi efficiency, morphological alignment — all become candidate features rather than hand-tuned thresholds.

---

### 2. RL-Guided Tokenizer Training

Use TokenRM as a reward signal to optimize tokenizer merge decisions via policy gradient.

**Formulation:**
- **State:** current vocabulary + corpus statistics
- **Action:** choose next merge (standard BPE) vs. delete a token (PickyBPE) vs. supermerge (BoundlessBPE)
- **Reward:** TokenRM score evaluated on a held-out probe set after applying the action
- **Policy:** learned merge-selection network, initialized from frequency-ranked BPE order

This reframes tokenizer training as a sequential decision process where each merge step is an action evaluated against a learned downstream proxy — rather than a greedy frequency-maximization.

**Why this is novel:**
- No prior work applies RL to the tokenizer training loop itself.
- Existing methods fix specific failure modes; RL can discover fixes that aren't hand-coded.
- The action space (merge / delete / supermerge) unifies BoundlessBPE and PickyBPE under one framework.

---

### 3. Controlled Ablation on a Known-Distribution Model

Use **OLMo v2** (fully open weights + open pretraining data) to isolate tokenization effects from data confounds.

- We know exactly what text OLMo v2 was trained on, so perplexity changes under tokenizer variants are attributable to tokenization — not to data distribution shifts.
- **Qwen3.5** serves as a cross-architecture replication target with strong multilingual coverage.

No published tokenization study has done systematic ablations on a model where the pretraining corpus is fully known and reproducible. This makes our results more falsifiable than prior work.

---

## Evaluation Plan

### Datasets
| Corpus | Domain | Purpose |
|--------|--------|---------|
| Dolma / C4 subset | General web | Matches OLMo v2 pretraining distribution |
| The Stack (Python + JS) | Code | Domain adaptation experiment |
| PubMed abstracts | Biomedical | Domain adaptation experiment |
| FLORES-200 subset | Low-resource languages | Multilingual fertility analysis |

### Models
| Model | Role |
|-------|------|
| OLMo v2 1B | Primary ablation target (open data) |
| OLMo v2 7B | Scale check |
| Qwen3.5 (small variant) | Cross-architecture replication |

### Baselines (in order, each phase builds on the last)

| Baseline | Description |
|----------|-------------|
| B0 | Vanilla BPE (GPT-2 regex, 50K vocab) |
| B1 | BoundlessBPE (BOUNDLESS_PATTERN + supermerges) |
| B2 | PickyBPE (IoS-based deletion) |
| B3 | B1 + B2 combined |
| B4 | AdaptBPE domain swap (Liyanage & Yvon EACL 2026) |
| **Ours-P2** | **TokenRM scorer applied to B3 candidates** |
| **Ours-P3** | **RL-trained tokenizer with TokenRM reward** |

### Metrics

| Metric | What it measures |
|--------|-----------------|
| Perplexity on held-out domain text | LM quality under new tokenizer |
| Bytes per token | Compression efficiency (sanity check) |
| Rényi efficiency | Token distribution uniformity |
| Token fertility per language | Multilingual fairness |
| MMLU (5-shot) | General reasoning downstream |
| HumanEval pass@1 | Code generation |
| BioASQ F1 | Biomedical QA |

### Key Ablations

1. **Reward signal ablation:** TokenRM trained on perplexity delta vs. task accuracy delta vs. combined — does the choice of supervision signal matter?
2. **Feature ablation:** which features drive TokenRM predictions? (IoS, fertility, morphological alignment, boundary counts)
3. **Data size for TokenRM:** how many (tokenization, LM performance) pairs are needed to train a useful reward model?
4. **Transfer:** train TokenRM on general domain, evaluate on code/biomedical — does it generalize?
5. **Phase ceiling:** where does each phase's improvement plateau? This shows whether RL is justified or heuristics suffice.

---

## Novelty Summary (for paper framing)

> We introduce **TokenRM**, a reward model for tokenization quality that predicts downstream LM performance without running a full forward pass, trained on offline-collected (tokenization variant, perplexity delta) pairs. We use TokenRM (i) as a cheap scorer to select among candidate tokenizer designs (Phase 2) and (ii) as a reward signal in an RL loop that learns merge/delete/supermerge decisions jointly (Phase 3). We evaluate on OLMo v2 — the first tokenization study conducted on a model with a fully known and reproducible pretraining distribution — enabling clean attribution of performance changes to tokenization rather than data. We show that heuristic fixes (BoundlessBPE, PickyBPE, AdaptBPE) approach but do not reach the ceiling achievable by a learned objective, and that TokenRM-guided RL closes this gap.

---

## Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| TokenRM doesn't generalize across domains | Train domain-specific variants; include transfer ablation |
| RL training is unstable / expensive | Start with Phase 2 (scoring only); RL is optional if Phase 2 already demonstrates the reward model's value |
| OLMo v2 continued pretraining is expensive | Use 1B variant; limit to 5–10B tokens of continued pretraining for tokenizer adaptation |
| Heuristics already close most of the gap | If true, this is a *result* — it tells the field where the ceiling of non-invasive methods is, which is itself publishable |
