# Credit Risk Analytics Engine: LendingClub Scorecard

An end-to-end **credit risk modeling and scorecard development pipeline** built in Python using **Pandas**, **Scikit-Learn**, and **OptBinning** on **2.26 million** historical LendingClub loan records.

The project translates raw consumer lending data into a production-ready, interpretable, **PDO-scaled credit scorecard**—demonstrating industry-standard banking practices including data leakage prevention, Weight of Evidence (WoE) encoding, Information Value (IV) feature selection, multicollinearity diagnostics, and monotonic risk tiering.

---

## Project Overview

* **Dataset:** LendingClub Loan Data (~2.26M raw rows, 151 columns)
* **Resolved Portfolio:** **1,348,099** completed loans (`"Fully Paid"` = `0` vs. `"Charged Off"` / `"Default"` = `1`)
* **Portfolio Default Rate:** **19.98%** (80.02% non-default)
* **Final Deliverable:** A clean, 7-feature Logistic Regression scorecard with **100% negative, monotonic coefficients** and a **16.7-point average score separation** between paid and defaulted borrowers on unseen test data.

---

## Pipeline Architecture

```text
Raw LendingClub Data (2.26M rows, 151 cols)
        │
        ▼  Phase 1: EDA & Data Cleaning (`01_eda_portfolio_health.ipynb`)
Streamlined Dataset (16 core features, missing values handled)
        │
        ▼  Phase 2: Feature Engineering & WoE Binning (`02_feature_engineering_and_scorecard.ipynb`)
Resolved Loans (1.34M) → Credit Ratios → 75/25 Stratified Split → OptBinning (Train-Only)
        │
        ▼  Phase 3: Modeling, Diagnostics & PDO Scorecard (`02_feature_engineering_and_scorecard.ipynb`)
12-Feature Baseline → Multicollinearity Audit → 7-Feature Clean Model → Points-Based Scorecard

--
# Repository structure
--

credit-risk-analytics-engine/
├── data/
│   └── processed/
│       ├── cleaned_loans_streamlined.csv   # Phase 1 cleaned output (gitignored if large)
│       └── lendingclub_scorecard.csv       # Final bin-level points scorecard table
├── notebooks/
│   ├── 01_eda_portfolio_health.ipynb       # Phase 1: EDA & data cleaning
│   └── 02_feature_engineering_and_scorecard.ipynb  # Phases 2 & 3: WoE, modeling & PDO scorecard
├── .gitignore
└── README.md

--
## Tech Stack
-- 

Language: Python 3

Data Manipulation: pandas, numpy

Credit Risk & Binning: optbinning (BinningProcess, WoE, IV)

Modeling & Evaluation: scikit-learn (train_test_split, LogisticRegression, roc_auc_score, roc_curve)

--
How to run locally
--
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/credit-risk-analytics-engine.git
cd credit-risk-analytics-engine

# 2. Create & activate a virtual environment
python -m venv .venv
.venv\Scripts\activate   # Windows

# 3. Install dependencies
pip install pandas numpy scikit-learn optbinning jupyter