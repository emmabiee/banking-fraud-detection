# Banking Scam & Fraud Trend Analytics

**GA Data Analytics Immersive — Capstone Project — Emma Poh**

## Overview

A machine learning project that detects fraudulent banking transactions by combining transaction data with clickstream browsing behaviour. The model scores each transaction with a fraud probability and segments them into actionable risk tiers (Low / Medium / High) to help fraud teams prioritise investigations.

## Datasets

| Dataset | Rows | Columns | Description |
|---|---|---|---|
| Transaction Train | 11,903 | 146 | Labelled transactions with fraud flag (7.7% fraud rate) |
| Transaction Test | 2,976 | 146 | Transactions for scoring |
| Clickstream | 408,837 | 10 | Browsing events (page views, device, location) linked by SESSION_ID |

**Source:** [Kaggle — Banking Fraud Transaction Dataset](https://www.kaggle.com/datasets/mohammadbolandraftar/my-dataset/data)

## Key Findings

- **International + Gift Card transactions** have an 89.3% fraud rate — the strongest combined signal
- **Early morning hours (1–7 AM)** show fraud rates up to 15%, double the baseline
- **Clickstream behaviour** adds predictive power beyond transaction data: sensitive page visits (fraud 3.5 vs legit 1.4), navigation entropy, dwell times on forgot-password (77s vs 32s), and direct-to-payment patterns
- **Best model achieves ROC-AUC ~0.95+** with statistically significant performance confirmed by paired t-tests
- **Data-driven risk tiering** captures ≥85% of fraud in the High Risk tier
- **Probability calibration** analysis confirms model predictions are well-aligned with observed fraud rates

## Methodology

1. **Data Loading & Quality Check** — Loaded three datasets, removed zero-variance columns upfront
2. **Data Dictionary** — Documented all 146+ columns with business context and fraud relevance
3. **Clickstream Feature Engineering** — Engineered 25+ behavioural features from 408K browsing events: page sensitivity, navigation complexity (Shannon entropy), timing behaviour (dwell times), session flow (direct-to-payment), and device features
4. **Transaction Feature Engineering** — Temporal patterns, financial ratios (credit utilisation, amount-to-limit), interaction terms (international × gift card), and flag aggregations
5. **Multicollinearity Pruning** — Removed redundant rolling aggregates (|r| > 0.90) while preserving key predictors
6. **Temporal Train/Validation Split** — 70/30 time-based split for realistic production-like evaluation
7. **Model Comparison** — Logistic Regression, Decision Tree, Random Forest, XGBoost/GradientBoosting — all with class balancing
8. **Hyperparameter Tuning** — Grid search with 5-fold stratified cross-validation optimising ROC-AUC
9. **Stacked Ensemble** — Out-of-fold stacking with logistic meta-learner (with analysis of temporal split limitations)
10. **Statistical Significance** — Paired t-tests on 10-fold CV scores confirming AUC differences are not due to chance
11. **Calibration Analysis** — Reliability diagrams and Brier scores assessing probability trustworthiness
12. **SHAP Explainability** — Game-theoretic feature importance for individual prediction explanations
13. **Train–Test Distribution Analysis** — KS tests validating model generalisability
14. **Risk Tier Segmentation** — Data-driven thresholds optimised for ≥85% fraud capture rate

## Repository Structure

```
├── Technical_Analysis_Enhanced.ipynb   # Main analysis notebook (64 cells)
├── EXECUTIVE_SUMMARY.md                # Non-technical findings & recommendations
├── data_dictionary.md                  # Standalone column reference
├── requirements.txt                    # Python dependencies
├── .gitignore                          # Files excluded from version control
├── 1. Raw Transaction train set.csv    # Training data
├── 1. Raw Transaction test set.csv     # Test data
├── 1. Raw Clickstream dataset.csv      # Clickstream browsing data
├── exports/                            # Generated outputs (after running notebook)
│   ├── data_dictionary.csv             # Full data dictionary
│   ├── clean_train_data.csv            # Cleaned training data
│   ├── tableau_ready_data.csv          # Scored data for Tableau
│   └── fig*.png                        # All 16 visualisations
└── README.md
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Technical_Analysis_Enhanced.ipynb
```

Run all cells sequentially. The notebook will:
1. Load and merge all three datasets
2. Remove zero-variance columns and engineer 40+ features
3. Train, tune, and compare four models + stacked ensemble
4. Run statistical significance tests and calibration analysis
5. Generate SHAP explanations
6. Segment transactions into data-driven risk tiers
7. Export clean data, data dictionary, and Tableau-ready CSV to `exports/`

## Tools & Libraries

Python 3.11+, pandas, NumPy, matplotlib, seaborn, scikit-learn, XGBoost, SHAP, SciPy

## Visualisations

The notebook produces 16 figures covering EDA, model performance, explainability, calibration, and risk segmentation. All are exported to `exports/` as high-resolution PNGs.

## Author

**Emma Poh** — GA Data Analytics Immersive
