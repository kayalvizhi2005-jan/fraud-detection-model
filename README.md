# Fraud Detection Model
### Detecting Credit Card Fraud using Machine Learning
**Author:** Kayalvizhi S | M.S. FinTech, SRM Institute of Science and Technology

---

## Business Problem
Credit card fraud is a critical challenge in FinTech, costing the global economy 
billions annually. Banks must detect fraud in milliseconds without blocking genuine 
customers. This model automates fraud detection to protect cardholders and reduce 
financial losses.

## Dataset
- 284,807 credit card transactions from European cardholders (September 2013)
- Only 492 transactions were fraudulent — just **0.173% fraud rate**
- Extreme class imbalance handled using SMOTE

## Approach
- Explored fraud patterns by time and transaction amount
- Applied SMOTE to balance the extreme class imbalance
- Trained XGBoost classifier and tuned decision threshold
- Evaluated using Precision, Recall and AUC — not just accuracy

## Results
| Metric | Score |
|--------|-------|
| AUC Score | 0.98 |
| Precision | 0.56 |
| Recall | 0.87 |
| F1 Score | 0.68 |
| Best Threshold | 0.80 |

## Key Findings
- Fraudsters often start with small amounts to test stolen cards
- Raising threshold from 0.5 to 0.8 reduced false alarms by half
- Model catches 87 out of every 100 fraudulent transactions

## Tools & Libraries
- **Tools:** Python, VS Code
- **Libraries:** XGBoost, Scikit-learn, SMOTE, Pandas, NumPy, Matplotlib, Seaborn

## Business Interpretation
At threshold 0.8, the model flags high-risk transactions for manual review —
catching 87% of fraud while reducing false alarms on genuine customers.
Threshold is tunable based on the bank's risk appetite.
