# Demo Guide — American Express AI Fraud Detection System

## Prerequisites

- Python 3.9+
- Git

---

## 1. Clone and Set Up

```bash
git clone https://github.com/electrify18/American-Express-AI-Fraud-Detection-System.git
cd American-Express-AI-Fraud-Detection-System
python -m venv venv
```

Activate the virtual environment:

- **Windows:** `venv\Scripts\activate`
- **macOS/Linux:** `source venv/bin/activate`

```bash
pip install -r requirements.txt
```

---

## 2. Run the App

```bash
python app.py
```

Open **http://localhost:5000** in your browser.

---

## 3. Using the Interface

The form accepts 8 key transaction signals derived from PCA-transformed credit card data:

| Field  | Description                          | Example (Legit) | Example (Fraud) |
|--------|--------------------------------------|-----------------|-----------------|
| Time   | Seconds elapsed since first record   | 50000           | 80000           |
| Amount | Transaction amount in USD            | 150.75          | 1200.50         |
| V1     | PCA component 1                      | 0.8             | -3.5            |
| V2     | PCA component 2                      | -0.3            | 2.8             |
| V3     | PCA component 3                      | 1.2             | -4.1            |
| V4     | PCA component 4                      | -0.5            | 3.2             |
| V10    | PCA component 10                     | 0.6             | -2.9            |
| V14    | PCA component 14                     | -0.4            | 4.5             |

### Quick Sample Buttons

- **Load Legitimate Sample** — fills in a typical non-fraud transaction
- **Load Fraud Sample** — fills in a transaction with fraud-like signals

Click **Predict Fraud Risk** to run inference.

---

## 4. Reading the Result

| Output           | Meaning                                              |
|------------------|------------------------------------------------------|
| **Legitimate**   | Model predicts a normal transaction                  |
| **Fraud**        | Model flags the transaction as likely fraudulent     |
| Confidence       | How certain the model is about its prediction        |
| Fraud Probability| Raw probability score (0–100%) of fraud              |

A confidence bar shows risk level visually. High fraud probability + high confidence = strong flag for manual review.

---

## 5. Notebooks

The `notebooks/` folder contains the full ML pipeline:

| Notebook                          | Contents                                      |
|-----------------------------------|-----------------------------------------------|
| `01_EDA.ipynb`                    | Exploratory data analysis, class imbalance    |
| `02_Preprocessing_and_Modeling.ipynb` | Feature engineering, SMOTE, XGBoost training |
| `03_Evaluation_and_Deployment.ipynb` | ROC/PR curves, threshold tuning, model export |

Run notebooks in order to reproduce the trained model.

---

## 6. Notes

- The model uses all 30 features internally. The UI exposes 8 key signals; the remaining 22 default to zero.
- The dataset (`creditcard.csv`) is not included due to size. Download it from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).
- Do not use `app.secret_key = "change-me-in-production"` in a real deployment — replace it with a secure random key.
