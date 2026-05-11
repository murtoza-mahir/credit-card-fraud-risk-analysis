# 💳 Credit Card Fraud Risk Analysis — Power BI Dashboard

![Dashboard Preview](preview.png)

## 📌 Project Overview

This project presents an end-to-end **Credit Card Fraud Risk Analysis** built using **Power BI**. The dashboard analyzes transactional data to identify fraudulent patterns, assess risk levels, and deliver actionable insights that can support fraud prevention strategies in real-time financial operations.

This project was built to simulate the kind of fraud monitoring and detection work done in financial services, fintech, and digital payment companies.

---

## 🎯 Key Metrics

| Metric | Value |
|---|---|
| Fraud Rate | 28.60% |
| Total Fraudulent Transactions | 286 |
| Critical Risk Transactions | 10.70% |
| Fraudulent Transaction Amount | 3M |

---

## 📊 Dashboard Features

- **Total Amount by Fraud Type & Transaction Category**
  Breakdown of fraud across 5 types: Card Not Present, Card Skimming, Identity Theft, Account Takeover, and Phishing — segmented by transaction category (Apparel, E-commerce, Electronics, Food Delivery, Groceries, Transportation)

- **Total Amount by Fraud Risk Level**
  Donut chart showing distribution across Low, Medium, High, and Critical risk levels with percentage breakdown

- **Fraudulent Transactions by State**
  Bar chart identifying top 10 states by fraud volume — Maharashtra leading at 40 fraudulent transactions

- **Fraudulent Transactions by Month**
  Line chart tracking monthly fraud trends throughout the year — with a significant spike in December (34 cases)

- **Interactive Filters**
  Dynamic slicers for Fraud Type, State, and Merchant Name — enabling drill-down analysis

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** — Dashboard design and data visualization
- **Microsoft Excel** — Data cleaning and preprocessing
- **DAX (Data Analysis Expressions)** — Custom measures and KPI calculations
- **Power Query** — Data transformation and modeling

---

## 💡 Key Insights

1. **Card Not Present** fraud accounts for the highest transaction amounts across most categories
2. **Critical risk transactions** make up 42.42% of total fraud amount — the largest risk segment
3. **Maharashtra** records the highest number of fraudulent transactions (40), followed by Karnataka and Rajasthan
4. **December** shows the highest monthly fraud spike (34 cases) — suggesting seasonal fraud patterns
5. **E-commerce and Electronics** are the most targeted transaction categories across all fraud types

---

## 📁 Repository Structure

```
credit-card-fraud-risk-analysis/
│
├── Credit_Card_Fraud_Risk_Analysis.pbix   # Power BI dashboard file
├── preview.png                             # Dashboard screenshot
└── README.md                               # Project documentation
```

---

## 🚀 How to Use

1. Download the `.pbix` file
2. Open it in **Power BI Desktop** (free download from microsoft.com)
3. Use the interactive filters on the right panel to explore fraud by type, state, or merchant
4. All visuals update dynamically based on filter selections

---

## 👤 Author

**Md Murtoza Mahir**
Data Analyst | Power BI | SQL | Python | Excel
📧 murtozamahir.info@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/murtoza-mahir)

---

> *This project was built for analytical and portfolio purposes to demonstrate fraud detection and risk analysis capabilities using Power BI.*
