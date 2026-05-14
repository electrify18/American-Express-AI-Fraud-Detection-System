# American Express AI Fraud Detection System

A full-stack credit card fraud detection project built with Python, XGBoost, and Flask. The system includes an end-to-end ML pipeline (EDA → preprocessing → modeling → evaluation) and a premium web interface for real-time transaction scoring.

---

## Overview

Credit card fraud detection on the [Kaggle Credit Card Fraud dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud). The dataset contains 284,807 transactions with 492 frauds (0.17% — highly imbalanced). The pipeline uses SMOTE oversampling and XGBoost to achieve high recall on the minority class.

The Flask app exposes an American Express–styled interface where analysts can score individual transactions using 8 key PCA-derived signals.

---

## Features

- End-to-end Jupyter notebooks: EDA, feature engineering, model training, evaluation
- XGBoost classifier with SMOTE oversampling and threshold tuning
- ROC-AUC, Precision-Recall, and cost-optimized decision threshold analysis
- SHAP feature importance explanations
- Flask web app with American Express–inspired UI (Tailwind CSS)
- Live input preview, confidence bar, and fraud probability score
- One-click sample inputs for legitimate and fraud transactions

---

## Project Structure

```
.
├── 01_EDA.ipynb                        # Exploratory data analysis
├── 02_Preprocessing_and_Modeling.ipynb # Feature engineering, SMOTE, XGBoost training
├── 03_Evaluation_and_Deployment.ipynb  # Evaluation metrics, threshold tuning, model export
├── app.py                              # Flask app — routes and prediction logic
├── credit.pkl                          # Pre-trained model (pickle)
├── requirements.txt
├── Procfile                            # For Heroku/cloud deployment
├── templates/
│   ├── index.html                      # Main UI with form and result display
│   └── result.html
├── static/
│   ├── css/style.css                   # Custom premium styling
│   ├── fraud.jpg / fraud1.jpg / legit.jpg
│   └── tailwind.css / w3.css
└── DEMO.md                             # Step-by-step demo and usage guide
```

---

## Setup

**1. Clone the repo**

```bash
git clone https://github.com/electrify18/American-Express-AI-Fraud-Detection-System.git
cd American-Express-AI-Fraud-Detection-System
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the app**

```bash
python app.py
```

Open **http://localhost:5000** in your browser.

---

## ML Pipeline

| Stage | Details |
|---|---|
| Dataset | Kaggle Credit Card Fraud (284,807 rows, 30 features) |
| Class imbalance | SMOTE oversampling on training set |
| Model | XGBoost (`XGBClassifier`) |
| Threshold tuning | Optimized for F1 and cost-minimizing thresholds |
| Evaluation | ROC-AUC, Precision-Recall AUC, confusion matrix, SHAP |

To retrain from scratch, run the three notebooks in order. The dataset (`creditcard.csv`) must be placed in `data/` — download from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).

---

## Web App

The form captures 8 transaction signals: **Time**, **Amount**, **V1**, **V2**, **V3**, **V4**, **V10**, **V14**. The remaining 22 PCA features default to zero. The model returns:

- **Prediction** — Legitimate or Fraud
- **Confidence** — How certain the model is
- **Fraud Probability** — Raw score (0–100%)

See [DEMO.md](DEMO.md) for a full walkthrough and sample inputs.

---

## Notes

- Replace `app.secret_key` before any production deployment.
- `creditcard.csv` is excluded from the repo due to GitHub file size limits.
- The pre-trained `credit.pkl` is included so the Flask app works without retraining.
