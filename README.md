# Credit Card Fraud Detection

A reproducible machine-learning study comparing supervised and unsupervised approaches to identifying potentially fraudulent credit-card transactions.

## Models

- Logistic Regression — supervised baseline
- XGBoost — supervised gradient-boosted trees
- Isolation Forest — unsupervised anomaly detection
- One-Class SVM — anomaly detection trained on normal transactions

## Project structure

```text
credit-card-fraud-detection/
├── data/
│   └── creditcard.csv          # Download separately; not committed
├── models/                     # Generated model artifacts
├── fraud_detection.ipynb
├── requirements.txt
└── README.md
```

## Dataset

Download the public Credit Card Fraud Detection dataset (commonly distributed through Kaggle) and place `creditcard.csv` in the `data/` directory. The dataset is not included in this repository.

Expected columns include `Time`, `V1` through `V28`, `Amount`, and `Class`, where `Class=1` indicates fraud.

## Run locally

```bash
git clone https://github.com/ozgurgrbz/credit-card-fraud-detection-ml.git
cd credit-card-fraud-detection-ml

python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
jupyter notebook
```

Open `fraud_detection.ipynb` and run the cells from top to bottom.

## Methodology

- Stratified 60% training, 20% validation, and 20% test split.
- `Amount` is transformed using `log1p` and replaced by `Amount_log`.
- Model thresholds are selected on validation data by maximizing F1.
- Final comparisons use the untouched test set.
- Average precision (PR-AUC), ROC-AUC, precision, recall, F1, and confusion matrices are reported.
- The selected model and threshold metadata are saved under `models/`.

## Limitations

This is an educational portfolio project using an anonymized historical dataset. Its performance does not establish suitability for real financial transactions. The data may not represent current fraud patterns, and deployment would require additional validation, monitoring, privacy controls, security review, and domain expertise.

## Disclaimer

This project is for educational and demonstration purposes only. It is not a production fraud-prevention service or financial advice.
