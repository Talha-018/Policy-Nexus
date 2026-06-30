## Overview

Analyzing the impact of the Pradhan Mantri Jan Arogya Yojana (PM-JAY) on health insurance coverage in India using data from the National Family Health Survey (NFHS-4 and NFHS-5).

Combining exploratory data analysis, Difference-in-Differences (DiD), XGBoost, and SHAP explainability to understand insurance coverage patterns and identify the key factors associated with insured households.

---

## Dataset

- NFHS-4 Household Recode (2015–16)
- NFHS-5 Household Recode (2019–21)

Combined Dataset:
- **1,238,208 households**

---

## Project Workflow

1. Data Preparation
2. Feature Engineering
3. Exploratory Data Analysis
4. Difference-in-Differences (DiD)
5. XGBoost Classification
6. SHAP Explainability

---

## Model Performance

| Metric | Value |
|--------|-------|
| Accuracy | 76.25% |
| Precision | 70.34% |
| Recall | 53.77% |
| F1 Score | 60.94% |
| ROC-AUC | 0.806 |

---

## Key Findings

- Insurance coverage increased from **26.0%** to **42.8%** between NFHS-4 and NFHS-5.
- BPL households had higher insurance coverage than non-BPL households.
- Insurance coverage varied significantly across states.
- Survey period, BPL status, and state were the most influential predictors according to SHAP analysis.

---

- Incorporate additional demographic variables such as caste and religion.
- Perform a more detailed state-level causal analysis.
- Explore alternative machine learning models for comparison.
