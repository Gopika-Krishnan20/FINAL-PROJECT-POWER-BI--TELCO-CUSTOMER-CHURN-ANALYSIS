# 📉 Telco Customer Churn Analysis (Power BI)

## Project Overview
Analysis of telco customer churn to find why customers leave.

An interactive Power BI dashboard that analyses why telecom customers leave. It shows total customers, churned customers and churn rate, and breaks churn down by contract type, gender, internet service, payment method and tenure.

![Dashboard preview](https://github.com/Gopika-Krishnan20/FINAL-PROJECT-POWER-BI--TELCO-CUSTOMER-CHURN-ANALYSIS/blob/main/Screenshot%202026-12-17%20140012.png)

## Tools Used
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

## 🎯 Objective
Find out which customers are most likely to churn and give practical recommendations to improve retention.

## 📌 Key Metrics
| Metric | Value |
|---|---|
| Total Customers | ≈ 7K |
| Churned Customers | ≈ 2K |
| Churn Rate | 26.5% |

## 🛠️ Tools & Features Used
- Power BI Desktop
- Data cleaning and transformation (Power Query)
- KPI cards, bar charts, donut chart, pie chart and line chart
- Slicers for Gender, Contract, Internet Service, Payment Method and Tenure Group
- Page navigation buttons (Cards and Slicers, Charts)

## 📈 Dashboard Contents
| Visual | What it shows |
|---|---|
| Churned Customers by Contract | Churn across month-to-month, one-year and two-year contracts |
| Churned Customers by Gender | Female vs male churn |
| Churned Customers by Internet Service | Fiber optic, DSL and no internet service |
| Churned Customers by Tenure Group | Churn from new to long-term customers |
| Churned Customers by Payment Method | Electronic check, mailed check, bank transfer, credit card |

## 🔍 Key Insights
1. **Churn is high:** about 2K of 7K customers left, a **26.5% churn rate**, or roughly 1 in 4 customers.
2. **Contract type is the biggest driver:** month-to-month customers make up most of the churn, while one-year and two-year contracts barely churn.
3. **New customers leave the most:** churn is highest in the 0–1 year tenure group and drops sharply afterwards.
4. **Fiber optic customers** are about 69% of churned customers, followed by DSL (≈ 25%) and no internet service (≈ 6%).
5. **Electronic check users churn the most**, while customers on automatic payments churn the least.
6. **Gender makes no real difference:** female (≈ 50.2%) and male (≈ 49.8%) churn are almost equal.

## 💡 Recommendations
1. Offer discounts or perks to move customers from month-to-month to one- or two-year contracts.
2. Build an onboarding and early-support program to reduce first-year churn.
3. Investigate fiber optic pricing, speed, reliability and support issues.
4. Encourage automatic payments with a small discount or cashback.
5. Target the highest-risk group first: month-to-month, fiber optic, first-year, electronic check customers.
6. Avoid gender-based campaigns and focus on contract, tenure and payment-based targeting.
7. Track churn monthly with this dashboard to measure whether the actions work.

## 📁 Repository Structure
```
telco-churn-power-bi-dashboard/
├── powerbi/
│   └── Telco_Churn_Dashboard.pbix
├── README.md
└── .gitignore
├── images/
│   └── dashboard-preview.png
```

## ▶️ How to Use
1. Download `powerbi/Telco_Churn_Dashboard.pbix`.
2. Open it in **Power BI Desktop** (free to download from Microsoft).
3. Use the slicers to filter by gender, contract, internet service, payment method and tenure group.
4. Use the navigation buttons to move between pages.

## 🚀 Future Improvements
- Compare churn *rate* (not just counts) within each group
- Add monthly charges and customer lifetime value analysis
- Build a churn prediction model

## 👤 Author
**Gopika-Krishnan20** · [GitHub](https://github.com/Gopika-Krishnan20)

*This was my first Power BI project.Feedback is welcome!*

