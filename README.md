# Credit Card Fraud Detection

Comparing anomaly detection and supervised learning on a highly imbalanced dataset (473 frauds in 283,726 transactions after removing duplicates, 0.17%).
**[Open the interactive dashboard](https://ozgurgrbz.github.io/credit-card-fraud-detection-ml/)**

## Results (held-out test set)

| Model | Precision | Recall | F1 | PR-AUC |
|---|---|---|---|---|
| XGBoost (threshold chosen on validation) | 0.960 | 0.758 | 0.847 | 0.821 |
| Logistic Regression (threshold 0.5) | 0.055 | 0.874 | 0.104 | 0.677 |
| One-Class SVM | 0.043 | 0.800 | 0.082 | 0.288 |
| Isolation Forest | 0.214 | 0.221 | 0.218 | 0.127 |

XGBoost clearly outperforms the anomaly detectors because it learns from labeled fraud cases. SHAP is used to explain its predictions.

## Run it

1. Download `creditcard.csv` from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) into this folder.
2. `pip install -r requirements.txt`
3. Open `fraud_detection.ipynb` and run all cells.

## Limitations

- The train/test split is random, not chronological, so results are likely optimistic.
- There are only 95 frauds in the test set, so metrics vary between splits.
- Features `V1`–`V28` are anonymized PCA components.
