# 🛡️ Fraud Detection & Risk Scoring — Finlora Finance Flow

Supervised machine learning (**Random Forest**) that gives every transaction a **fraud probability**, turning a flat list of alerts into a ranked, explainable review queue. 🎯

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20wrangling-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)

### 🚀 [Open the live app](https://finlora-finance-fraud-detection.streamlit.app/)

![Finlora fraud review queue](app_queue.png)

---

## 📌 Overview

**Finlora Finance Flow** is a fintech platform that brings payments, budgeting and compliance together for individuals and businesses. Its core markets are Nigeria, the United States and the United Kingdom.

This project takes 126,000 transactions through cleaning, exploration, modelling and evaluation, and delivers the result as a Streamlit app for fraud analysts.

**Main result:** on 31,500 unseen transactions, the model caught **83% of fraud while flagging about 7% of transactions** for review.

## 🎯 Business Problem

Finlora monitors transactions with fixed rules on amount, velocity and geography. As volume grows, these rules cause three problems:

- 🚨 **Missed fraud** — subtle cases pass under fixed limits
- ⛔ **Blocked customers** — genuine payroll, wire and P2P transfers are delayed
- 📥 **No priorities** — every alert looks equally urgent, so analysts lose time on low-risk ones

The goal is a score that ranks transactions by risk, shows why each one was flagged, and can be adjusted to the team's review capacity.

## 🗂️ Dataset

| File | Rows | Contents |
|---|---:|---|
| `finlora_transactions.csv` | 126,000 | Amount, channel, merchant, device, location, time and fraud label |
| `finlora_accounts.csv` | 7,200 | Account type, country, KYC tier and creation date |
| `finlora_merged_clean.csv` | 126,000 | Both tables cleaned and merged (28 columns) |

Only **2.66%** of transactions (3,352) are fraud. A model that called everything legitimate would be 97% accurate and catch nothing, so this project uses recall, precision, F1 and ROC-AUC instead of accuracy.

## 🔄 Project Workflow

```mermaid
flowchart LR
    A[Raw data<br/>2 tables] --> B[Cleaning<br/>and merge]
    B --> C[EDA]
    C --> D[Feature<br/>engineering]
    D --> E[Model<br/>training]
    E --> F[Evaluation and<br/>thresholds]
    F --> G[Streamlit<br/>app]
```

1. **Clean:** correct negative amounts, treat missing values by cause and merge the two tables.
2. **Explore:** compare fraud and legitimate transactions across behaviour, device, channel and merchant.
3. **Build features:** 12 inputs become 30 model columns. IDs, names, free text and transaction status are left out to avoid leakage.
4. **Train:** Logistic Regression as the baseline and Random Forest as the main model, both weighted for class imbalance.
5. **Evaluate:** a stratified 75/25 split, then score thresholds for 70%, 80% and 90% recall.
6. **Deploy:** save the model and serve it in Streamlit.

## 🔍 What Signals Fraud?

| Signal | What the data shows |
|---|---|
| **Bursts of activity** | With another transaction in the past hour, about 92% are fraud. Without one, 1.7% |
| **Unusual amount** | The median fraud is 6 times the account's 30-day average, against about 1 times for legitimate payments |
| **Merchant category** | Wire transfers (7.6%), payroll transfers (5.6%) and crypto exchanges (5.2%) have the highest fraud rates |
| **New device** | Fraud rate of 5.9%, against 2.6% otherwise |
| **Account type** | Business accounts 3.9%, individual accounts 2.0% |

## 📈 Model Results

Performance on the test set at the default threshold of 0.5:

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.385 | 0.800 | 0.519 | 0.934 |
| **Random Forest** (used in the app) | 0.317 | **0.828** | 0.459 | 0.933 |

The two models rank transactions almost equally well. Random Forest was chosen because it catches slightly more fraud, at the cost of more false alarms.

The threshold lets the team choose that balance:

| Target recall | Score threshold | Precision | In plain words |
|---:|---:|---:|---|
| 70% | 0.734 | 0.570 | More than half of alerts are real fraud |
| 80% | 0.595 | 0.385 | About 2 in 5 alerts are real fraud |
| 90% | 0.240 | 0.134 | Catches most fraud, but about 1 in 7 alerts is real |

## 📱 App

| Tab | What it does |
|---|---|
| **Review Queue** | Ranks transactions by risk, with recall presets, a threshold slider and CSV download |
| **Score a Transaction** | Gives one transaction a fraud probability and the reasons behind it |
| **Model Insights** | Shows test results, thresholds and the most important features |

![Scoring a single transaction](app_score.png)

Run it on your computer:

```bash
git clone https://github.com/MarcNtjam/Finlora_finance.git
cd Finlora_finance
pip install -r requirements.txt
streamlit run App/fraud_review_app.py
```

The trained model is included. To retrain it, run `python Model/train_and_save_model.py`.

> ⚠️ Keep the scikit-learn version in `requirements.txt`. The saved model may not open with a different one.

## 💡 Recommendations

1. **Replace equal-urgency alerts with the ranked queue**, so analysts see the riskiest transactions first.
2. **Start at the 80% recall setting**, then adjust the threshold to the number of cases the team can review each day.
3. **Check bursts of activity and unusual amounts first.** They are the two strongest signals.
4. **Add a verification step for high-risk wire, payroll and crypto transfers** instead of blocking them outright.
5. **Record each analyst decision** (fraud or false alarm) and use it to retrain the model regularly.
6. **Compare the model with the current rules** on the same transactions before replacing them.

## ⚠️ Limitations

- The burst signal is very strong. Check it for data leakage before using the model on live payments.
- The recall thresholds were set on the test set, so confirm them on new data.
- The app's review queue samples the full dataset, including training data. Use the results above to judge performance.
- This is a prototype. It is not connected to live payments and does not block transactions.

## 👤 Author

**Marc Ntjam**

[![GitHub](https://img.shields.io/badge/GitHub-MarcNtjam-181717?logo=github&logoColor=white)](https://github.com/MarcNtjam)
