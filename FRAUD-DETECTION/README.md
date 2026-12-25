# Fraud detection with a time-based split

Random Forest on 1.75M simulated card transactions (0.84% fraud).

## Method
- Train on the earliest transactions, tune the threshold on a later validation period, test on the last 4 weeks, with 7-day gaps between periods.
- Customer features use only current and earlier transactions.
- Terminal risk uses only fraud labels at least 7 days old.

## Test results
| Metric | Value |
|---|---|
| ROC-AUC | 0.901 |
| Average precision | 0.759 |
| Recall | 0.701 |
| Precision | 0.926 |

The data is simulated, so real-world performance would differ.

Run: `pip install -r requirements.txt`, then run `FRAUD_DETECTION.ipynb`.
