# German Credit Risk Analysis Dashboard

## 📌 Project Overview

This project analyzes the **German Credit dataset** to uncover patterns in loan applications, borrower profiles, and risk indicators.
The goal is to identify **high-risk borrower segments** and provide insights that financial institutions can use to reduce defaults and improve lending strategies.

---

## 🛠 Tools & Technologies

* **Python (Google Colab)** → Data cleaning & feature engineering
* **Power BI Desktop (Free)** → Dashboard creation & visualization
* **GitHub** → Portfolio publishing

---

## 📂 Dataset

* Source: German Credit Data (Kaggle / UCI repository)
* Size: \~1000 records
* Key fields: `age`, `sex`, `housing`, `saving_accounts`, `checking_account`, `credit_amount`, `duration`, `purpose`

Derived Features (engineered in Python):

* **Credit per Month** = `credit_amount / duration`
* **Debt-to-Age Ratio** = `credit_amount / age`

---

## 📊 Dashboard Features

### KPIs

* **Total Applicants**
* **Average Loan Amount**
* **Average Loan Duration**
* **Average Credit per Month**
* **Average Debt-to-Age Ratio**

### Visuals

1. Borrower Age Distribution
2. Average Loan Amount by Housing Type
3. Average Loan Amount by Saving Accounts
4. Credit Amount vs Duration (Scatterplot)
5. Average Debt-to-Age Ratio by Job Type
6. Loan Purpose Analysis (Average Loan Amount)
7. Interactive Slicers → Age, Housing, Savings, Job

---

## 💡 Business Insights

* Borrowers with **little or no savings** tend to take **larger, riskier loans**.
* **Renters** have a higher debt-to-age ratio compared to homeowners.
* Loan purposes such as **car and business loans** dominate the portfolio.
* Longer loan durations are strongly correlated with higher credit amounts.

---

## 🚀 How to Use

1. Clone this repo.
2. Open the Power BI `.pbix` file to explore the dashboard.
3. Use slicers to filter applicants by Age, Housing, Savings, or Job type.

---

## 📸 Dashboard Preview

<img width="1302" height="730" alt="Credit Risk Dashboard screenshot" src="https://github.com/user-attachments/assets/49df0605-9c8e-4522-b9ef-7044f22018ae" />

---

## 📌 Outcome

This project demonstrates **credit risk analytics** by combining Python-based data preparation with **Power BI visualization**, making it a strong portfolio project for **Data Analyst / Business Intelligence roles**.
