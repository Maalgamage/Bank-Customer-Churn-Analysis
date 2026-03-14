# Bank Customer Churn Prediction

**Module:** COM4303 — Data Science | Mini Data Science Project
**Student:** H. D. G. M. Umayanga | **Student ID:** 15030
**Submission Date:** 17th March 2026

---

## Research Question

Which behavioral and demographic characteristics are the strongest predictors of bank customer churn — and can a machine learning model identify at-risk customers before they leave, enabling proactive retention strategies in post-crisis banking environments?

---

## Motivation

Sri Lanka's economic crisis of 2022 severely eroded public trust in financial institutions. As a finance professional directly affected by this crisis, this project frames churn prediction not merely as a data problem, but as a financial stability issue — applying machine learning to identify at-risk customers before disengagement becomes departure.

---

## Repository Contents

| File | Description |
|------|-------------|
| `Bank_Churn_Analysis.ipynb` | Complete analysis notebook |
| `Churn_Modelling.csv` | Dataset — 10,000 customer records |
| `churn_eda.png` | Figure 1 — Exploratory Data Analysis |
| `churn_model_results.png` | Figure 2 — Confusion matrix and feature importance |
| `churn_insights.png` | Figure 3 — Churn by age, products, and activity |
| `model_comparison.png` | Figure 4 — Model accuracy comparison |

---

## Dataset

- **Source:** Bank Customer Churn Dataset, Kaggle (Gaurav Topre)
- **Size:** 10,000 records, 12 variables
- **Target Variable:** churn (1 = Churned, 0 = Stayed)
- **Missing Values:** None

---

## Key Findings

| Finding | Value |
|---------|-------|
| Overall churn rate | 20.37% |
| Highest risk age group | 50–60 years (56.2% churn) |
| Highest risk country | Germany (32.4% churn) |
| Inactive vs active churn | 26.9% vs 14.3% |
| Strongest predictor | Age (importance: 0.431) |
| Second strongest predictor | Products number (importance: 0.334) |
| Third strongest predictor | Active membership (importance: 0.155) |

---

## Models Evaluated

| Model | Accuracy |
|-------|----------|
| Decision Tree (Baseline) | 85.75% |
| Decision Tree (Balanced) | 73.75% |
| Random Forest | 86.65% |
| Gradient Boosting | 86.75% |

The Decision Tree was selected as the primary reporting model for its interpretability. Gradient Boosting achieved the highest raw accuracy at 86.75%.

---

## Analysis Workflow

1. Data loading and inspection
2. Preprocessing and encoding
3. Exploratory Data Analysis
4. Decision Tree classification
5. Multi-model comparison
6. Feature importance analysis
7. Insights and recommendations

---

## Technologies

- Python 3.12
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

---

## References

1. G. Topre, "Bank Customer Churn Dataset," Kaggle, 2021.
2. F. F. Reichheld and W. E. Sasser, "Zero defections: Quality comes to services," Harvard Business Review, vol. 68, no. 5, pp. 105–111, 1990.
3. F. Pedregosa et al., "Scikit-learn: Machine learning in Python," JMLR, vol. 12, pp. 2825–2830, 2011.
4. Central Bank of Sri Lanka, "Annual Report 2022," Colombo: CBSL, 2022.
