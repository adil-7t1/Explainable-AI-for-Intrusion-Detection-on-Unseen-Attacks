# 🛡️ Explainable AI for Intrusion Detection on Unseen Attacks

An explainable intrusion detection system evaluated on the **CICIoT2023** dataset, with a leakage-aware protocol and a dedicated test for **unseen attack categories** — the attacks the model was never trained on.

> Information Security (DSNS4433) assignment · Ahmed Imtiaz, M Soban Saqib, M Adil Khan · Submitted to Dr. Sehrish Aqeel

## Overview

Most intrusion detection models are only tested on attacks they have already seen. This project asks a harder question: **can the model detect an attack category that was completely withheld from training — and can it explain its alerts?**

The complete pipeline lives in a single notebook (`IS_Assignment_Notebook.ipynb`): data download/cleaning, model training, unseen-attack evaluation, SHAP explanations, figures and result tables. **Run All** re-runs everything top-to-bottom in a few minutes.

## Methodology

- **Leakage-aware protocol** — exact duplicates removed; validation/test rows duplicating training rows removed; preprocessing (median imputation) fitted on training data only
- **Stratified sampling** — max 20,000/category (train), 5,000/category (validation/test)
- **Fixed operating point** — alert threshold set on benign validation traffic only, at a **1% false-positive target**
- **Known-attack detection** — Logistic Regression vs **XGBoost**
- **Unseen-attack test** — leave-one-category-out (LOCO): each attack category is withheld from training in turn; XGBoost and a benign-only **Isolation Forest** are scored at the same fixed threshold
- **Explainability** — SHAP global explanations and per-case explanations for alerts
- **Computational cost** measured alongside detection performance

## Figures

| Figure | Shows |
|---|---|
| `figures/class_distribution.png` | Class balance of the sampled dataset |
| `figures/model_comparison.png` | Logistic Regression vs XGBoost comparison |
| `figures/confusion_matrix.png` | Confusion matrix at the fixed operating point |
| `figures/per_class_metrics.png` | Per-class detection metrics |
| `figures/unseen_attack_detection.png` | LOCO unseen-attack detection results |
| `figures/shap_importance.png` · `figures/shap_summary.png` | SHAP feature importance and summary |

## How to Run

1. Open `IS_Assignment_Notebook.ipynb`
2. Run All — it uses `data/` if present, otherwise downloads the real CICIoT2023 subset
3. Outputs are written to `results/*.csv`, `results/summary.json` and `figures/*.png`

Saved outputs in the notebook show the completed run, so results can be reviewed without re-running.

## Tech Stack

Python · XGBoost · scikit-learn · SHAP · Pandas · Matplotlib

---

Built by [Muhammad Adil Khan](https://github.com/adil-7t1) with Ahmed Imtiaz and M Soban Saqib · BS Data Science, University of Central Punjab
