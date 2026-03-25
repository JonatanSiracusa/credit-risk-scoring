# Credit Risk & Client Scoring

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/status-90%25%20complete-green?style=for-the-badge"/>
</p>

Credit risk management system that calculates **Probability of Default (PD)** using logistic regression, generates a **client scoring model**, and applies **business rules** to assign credit segments — updating dynamically as client behavior evolves month by month.

---

## Overview

Credit risk assessment is one of the most critical and highest-value applications of data science in financial institutions. This project implements a complete credit risk pipeline — from raw transaction history to actionable credit decisions — following industry-standard methodology used by banks, fintechs, and consumer lending companies.

The model calculates the probability that each client will default, assigns a score, and classifies clients into three segments with associated business rules for credit assignment. Scores update monthly as client behavior changes.

---

## What this project does

**Probability of Default (PD) modeling**
- Trains a **logistic regression** model on historical client transaction data
- Calculates individual PD for each client
- Validates model performance with standard credit risk metrics (Gini, KS statistic, AUC-ROC)

**Client scoring**
- Transforms PD into an interpretable credit score
- Scores update month by month as client behavior evolves

**Credit segmentation**
- Classifies clients into three segments based on score and business rules:

| Segment | Risk profile | Credit assignment |
|---|---|---|
| **Prime** | Low risk | Full credit access |
| **Standard** | Medium risk | Conditional access |
| **Subprime** | High risk | Restricted or denied |

**Business rules engine**
- Applies configurable rules on top of the model score
- Enables non-model overrides based on operational criteria

---

## Dataset

This project uses the **German Credit Dataset** from the UCI Machine Learning Repository — a widely used benchmark dataset for credit risk modeling containing 1,000 clients with 20 features including financial history, loan purpose, employment status, and demographic data.

```bash
# Dataset source
https://archive.ics.uci.edu/ml/datasets/statlog+(german+credit+data)
```

---

## Roadmap

- **Automated monthly retraining** — schedule model retraining as new client data becomes available
- **Alternative models** — compare logistic regression against Random Forest, XGBoost, and neural networks
- **Explainability (XAI)** — add SHAP values to explain individual credit decisions
- **Scorecard format** — implement a traditional points-based scorecard for regulatory compliance
- **Monitoring dashboard** — track model performance drift over time

---

## Results & outputs

- 📊 **Interactive charts** (Plotly):
  - Score distribution by segment
  - PD distribution across the client portfolio
  - Model performance curves (ROC, KS)
- 📋 **Monthly scoring table** showing each client, their PD, score, segment, and credit assignment
- 📈 **Model validation report** with Gini coefficient, KS statistic, and AUC-ROC

---

## Tech stack

| Tool | Purpose |
|---|---|
| `Python` | Core language |
| `scikit-learn` | Logistic regression, model validation |
| `pandas` / `NumPy` | Data manipulation |
| `statsmodels` | Statistical analysis |
| `scipy` | Probability distributions |
| `Plotly` | Interactive visualizations |
| `Jupyter Notebook` | Development and presentation environment |

---

## Project structure

```
credit-risk-scoring/
│
├── notebooks/
│   └── credit_risk_scoring.ipynb  # Main analysis notebook
│
├── src/
│   └── (core Python modules and helper functions)
│
├── data/
│   └── (downloaded from UCI repository)
│
├── images/
│   └── (exported chart previews)
│
└── README.md
```

---

## How to run

```bash
# Clone the repository
git clone https://github.com/JonatanSiracusa/credit-risk-scoring.git
cd credit-risk-scoring

# Install dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook notebooks/credit_risk_scoring.ipynb
```

---

## Status

🟢 **90% complete** — PD model, scoring, and segmentation fully functional. Automated retraining and explainability features in roadmap.

---

## Author

**Jonatan Siracusa**
[LinkedIn](https://www.linkedin.com/in/ajsiracusa) · [GitHub](https://github.com/JonatanSiracusa) · [Medium](https://jonatansiracusa.medium.com)
