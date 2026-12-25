# Liver cirrhosis stage classification

Random Forest predicting stage 1-3. The file has 25,000 rows, of which 15,361 are exact duplicates; these are removed before splitting.

| Features | Test accuracy | Macro F1 |
|---|---|---|
| All | 85.1% | 0.851 |
| Without `N_Days` and `Status` (known only after follow-up) | 86.0% | 0.860 |

Majority-class baseline: 34.3%. A learning project, not for medical use.
