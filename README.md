# Tabular Foundation Models — Paper Review

> **Course Assignment:** Paper review on non-standard modality foundation models  

---

## 📖 Overview

This repository contains materials for a deep-dive paper review on **Tabular Foundation Models** — a new class of transformer-based models that can predict on any tabular dataset in a single forward pass, with no training on your data at all.

The primary reference is the comprehensive survey from LAMDA (Nanjing University), accepted to **IEEE TPAMI in January 2026**, synthesized with four additional landmark papers from 2025–2026.

---

## 📂 Repository Contents

| File | Description |
|------|-------------|
| [`tabular_foundation_models.pptx`](https://docs.google.com/presentation/d/1vBqRyRfxS1934wshYCXdS_3nnaeXiZQi/edit?usp=sharing&ouid=110669345003562363976&rtpof=true&sd=true) | presentation deck |
| [`Video Presentation`](https://drive.google.com/drive/folders/1HSbSqr6TXmC-ptPbLQg5XpIRuMk4EIfD?usp=sharing) | Video walkthrough of the paper review |
| [Medium Article ↗](https://medium.com/@keerthanapm257/the-table-whisperers-how-ai-finally-learned-to-read-your-spreadsheets-37f582391fa1) | Written article published on Medium |

---

## 📰 Medium Article

**[Forget XGBoost — Tabular Foundation Models Are Here]()**  
*Add your Medium URL here after publishing*

A long-form article (~18 min read) covering:
- Why tabular data resisted deep learning for a decade
- The LAMDA three-tier taxonomy (Specialized → Transferable → Foundation)
- How in-context learning works for tables
- Architecture deep dives: TabPFNv2, TabICL, TabICLv2
- Ablation study findings — what actually drives performance
- TabArena & TALENT benchmark results
- Open problems and practical guidance

---

## 🗂️ Papers Surveyed

### Primary Survey
| Paper | Authors | Venue | Link |
|-------|---------|-------|------|
| **Representation Learning for Tabular Data: A Comprehensive Survey** | Jiang, Liu, Cai, Zhou, Ye — LAMDA, Nanjing University | IEEE TPAMI Jan 2026 | [arXiv:2504.16109](https://arxiv.org/abs/2504.16109) |

### Additional Papers

| Paper | Authors | Venue | Link |
|-------|---------|-------|------|
| A Closer Look at Deep Learning on Tabular Datasets (TALENT — 300 datasets) | Ye et al. — LAMDA | Updated Nov 2025 | [arXiv:2407.00956](https://arxiv.org/abs/2407.00956) |
| Accurate Predictions on Small Data with a Tabular Foundation Model **(TabPFNv2)** | Hollmann et al. — Prior Labs | **Nature 637, 319–326 (2025)** | [nature.com](https://www.nature.com/articles/s41586-024-08328-6) |
| TabICL: A Tabular Foundation Model for In-Context Learning on Large Data | Qu, Holzmüller, Varoquaux, Le Morvan — INRIA Saclay | ICML 2025 | [arXiv:2502.05564](https://arxiv.org/abs/2502.05564) |
| TabICLv2: A Better, Faster, Scalable, and Open Tabular Foundation Model | Qu et al. — INRIA / ENS Paris | Feb 2026 | [arXiv:2602.11139](https://arxiv.org/abs/2602.11139) |
| TabPFN-2.5: Advancing the State of the Art in Tabular Foundation Models | Grinsztajn et al. — Prior Labs | Nov 2025 | [arXiv:2511.08667](https://arxiv.org/abs/2511.08667) |
| CARTE: Pretraining and Transfer for Tabular Learning | Kim, Grinsztajn, Varoquaux — INRIA | ICML 2024 | [arXiv:2402.16785](https://arxiv.org/abs/2402.16785) |
| TabLLM: Few-Shot Classification of Tabular Data with Large Language Models | Hegselmann et al. | AISTATS 2023 | [arXiv:2210.10723](https://arxiv.org/abs/2210.10723) |
| Why Do Tree-Based Models Still Outperform Deep Learning on Tabular Data? | Grinsztajn, Oyallon, Varoquaux — INRIA | NeurIPS 2022 | [arXiv:2207.08815](https://arxiv.org/abs/2207.08815) |
| TabArena: A Living Benchmark for ML on Tabular Data | Erickson et al. | NeurIPS 2025 D&B | [tabarena.ai](https://tabarena.ai) |

---

## 🔑 Key Findings

**1. Tabular foundation models now beat tuned trees on small datasets — zero-shot.**  
TabPFNv2 outperforms a carefully-tuned XGBoost on datasets under 10K rows without any gradient descent on your data.

```python
# That's all it takes
from tabpfn import TabPFNClassifier
clf = TabPFNClassifier()
clf.fit(X_train, y_train)   # no gradient updates — context loading
preds = clf.predict(X_test) # single forward pass
```

**2. Synthetic data quality is the dominant performance lever.**  
The TabICLv2 ablation study (60 validation datasets) found:

| Design Choice | Elo Gain |
|--------------|----------|
| Better synthetic prior | **+200 Elo** |
| QASSMax attention | +100 Elo |
| Muon optimizer | +100 Elo |
| Target-aware embedding | +100 Elo |
| Repeated feature grouping | +30 Elo |

> The data generator matters as much as the architecture. Invest in your prior.

**3. Scaling laws hold.**  
Performance improves as a power law of model size and synthetic pretraining data, with exponents in [0.15, 0.45] — the same structure as LLM scaling laws.

**4. Cross-domain generalization is real.**  
TabPFN-based models achieved #1 on the GIFT-Eval time-series leaderboard and outperformed GNNs on node classification — despite being trained only on synthetic tabular data.

---

## 🧭 Practical Decision Guide

| Dataset Size | Recommended Approach |
|---|---|
| **< 10K rows** | TabPFNv2 first — `pip install tabpfn`, zero-shot, no tuning |
| **10K – 100K rows** | TabICLv2 or TabICL — open-source, often beats CatBoost without tuning |
| **> 100K rows** | CatBoost / XGBoost — trees still dominant at scale |
| **Need interpretability** | XGBoost + SHAP — regulated industries require it |
| **0–8 labeled examples** | TabLLM / GPT-4 prompting — world knowledge beats statistics in extreme few-shot |

---

## 📜 Citation

```bibtex
@article{jiang2025tabular,
  title   = {Representation Learning for Tabular Data: A Comprehensive Survey},
  author  = {Jiang, Jun-Peng and Liu, Si-Yang and Cai, Hao-Run and Zhou, Qile and Ye, Han-Jia},
  journal = {IEEE Transactions on Pattern Analysis and Machine Intelligence},
  year    = {2026},
  note    = {arXiv:2504.16109}
}
```