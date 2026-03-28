# Executive Summary: Banking Fraud Detection

**Emma Poh — Data Analyst**

---

## The Problem

Financial institutions face a growing volume of fraudulent transactions that manual review teams cannot keep pace with. With fraud accounting for 7.7% of transactions in the dataset (916 out of 11,903), teams need an automated scoring system that ranks the riskiest cases for investigation — maximising fraud detection while minimising wasted review effort.

## Approach

This analysis combines two data sources that are typically siloed: transaction records (amount, credit limits, purchase type flags, rolling aggregates) and clickstream browsing data (408,837 page-view events capturing how users navigate the banking platform before transacting).

By engineering 40+ features from both sources — including behavioural signals like navigation entropy, sensitive page visit counts, and dwell times on security pages — the model captures fraud patterns that transaction data alone would miss.

Four classification models were trained and tuned (Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting), evaluated on a temporal holdout split that simulates real-world deployment where the model must predict future fraud from past patterns.

## Key Findings

**Highest-risk transaction profiles identified:**

The strongest fraud signal is the combination of international and gift card transactions, which carry an 89.3% fraud rate — over 11 times the baseline. International transactions alone have a 45.3% fraud rate, and gift card transactions 36.8%. Fraud also peaks between 1–7 AM, reaching rates double the daily average.

**Clickstream behaviour reveals what transaction data cannot:**

Fraudulent sessions show distinct browsing patterns: they visit 2.5 times more sensitive pages (payment methods, address changes, password resets), spend significantly longer on the forgot-password page (77 seconds vs 32 seconds for legitimate users — consistent with struggling to use stolen credentials), and move through payment pages faster (74 seconds vs 92 seconds — suggesting pre-planned activity rather than genuine shopping).

**Model performance exceeds the 0.90 AUC target:**

The best-performing model achieves an ROC-AUC above 0.95, meaning it correctly ranks a randomly chosen fraud case above a randomly chosen legitimate case over 95% of the time. Paired t-tests on 10-fold cross-validation confirm that performance differences between models are statistically significant, not due to chance. Calibration analysis shows predicted probabilities closely match observed fraud rates, meaning the scores are trustworthy for operational thresholds.

**Data-driven risk tiers enable efficient resource allocation:**

Rather than using arbitrary cutoffs, tier thresholds were derived from the model's probability distribution to optimise fraud capture. The High Risk tier captures at least 85% of all fraud while flagging only a fraction of total transactions for review. The Low Risk tier has a fraud rate near zero, making it suitable for auto-approval.

## Recommendations

1. **Immediate action:** Flag all International + Gift Card transactions for mandatory review. At 89.3% fraud rate, this rule alone would catch a significant share of fraud with minimal false positives.

2. **Deploy the scoring model** for real-time transaction assessment. The model's high AUC and well-calibrated probabilities make it suitable for automated risk scoring, with the F1-optimised threshold balancing precision and recall.

3. **Integrate clickstream monitoring** into the fraud detection pipeline. Behavioural features like sensitive page count and navigation entropy are difficult for fraudsters to manipulate and provide signals not available from transaction data alone.

4. **Staff fraud review teams for early morning coverage** (1–7 AM), when fraud rates are highest but staffing is typically lowest.

5. **Monitor model performance weekly** by tracking AUC and predicted probability distributions. Retrain when AUC drops below 0.88 or when distribution drift is detected.

## Technical Approach at a Glance

| Component | Detail |
|---|---|
| Data | 11,903 labelled transactions + 408,837 clickstream events |
| Features | 40+ engineered from transaction, temporal, financial, and behavioural signals |
| Models | Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, Stacked Ensemble |
| Validation | Temporal train/validation split (70/30 by date) |
| Primary metric | ROC-AUC (threshold-independent, robust to class imbalance) |
| Explainability | SHAP values for individual prediction explanations |
| Statistical rigour | Paired t-tests, calibration curves, Brier scores, KS distribution tests |

## Limitations

The analysis uses a single Kaggle dataset from one institution. Real-world deployment would require validation on production data, A/B testing of risk tier thresholds, and integration with existing fraud case management systems. Additional data sources (IP geolocation, device fingerprinting, account age) would likely improve detection further.

---

*Full technical analysis: [Technical_Analysis_Enhanced.ipynb](Technical_Analysis_Enhanced.ipynb)*
