# xai-model-reliability-benchmark
Comparative benchmark of Logistic Regression, ANN, SVM, and XGBoost across 5 datasets using Explainable AI (SHAP) — Presented at UYIK-2026.
# Methodological Reliability & Verifiability in Explainable AI (XAI)

[![Conference](https://img.shields.io/badge/Presented%20at-UYIK--2026-blue?style=flat-square)](https://github.com/senanurodabs-bit/xai-model-reliability-benchmark)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)]()
[![SHAP](https://img.shields.io/badge/XAI-SHAP-orange?style=flat-square)]()
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)]()
[![XGBoost](https://img.shields.io/badge/XGBoost-189AB4?style=flat-square)]()

> **Research Presentation:** 7th International Applied Statistics Congress (**UYIK-2026**), Yıldız Technical University, Istanbul — May 12, 2026.

## 📌 Overview
This repository hosts the code, methodology, and findings of our four-person research project investigating the **methodological reliability and verifiability** of Explainable AI (XAI) explanations across diverse predictive modeling tasks.

Rather than evaluating models solely on predictive accuracy, this benchmark examines how consistently different model families prioritize features when interpreted through **SHAP (SHapley Additive exPlanations)**.

## 🔬 Methodology & Scope
- **Datasets:** Evaluated across **5 distinct datasets** to test cross-domain consistency.
- **Models Compared:**
  - **Logistic Regression** (Linear Baseline)
  - **Support Vector Machine (SVM)**
  - **Artificial Neural Networks (ANN)**
  - **XGBoost** (Gradient Boosted Trees)
- **Interpretability Framework:** Global and local feature attribution analysis using **SHAP**.

## 📂 Repository Structure
```text
xai-model-reliability-benchmark/
├── README.md
├── notebooks/       # Cleaned Jupyter Notebooks (.ipynb) for modeling & SHAP analysis
├── visuals/         # SHAP summary plots, comparison charts, and kongre figures
├── presentation/    # UYIK-2026 slides / abstract PDF (optional)
└── requirements.txt # Python dependencies
