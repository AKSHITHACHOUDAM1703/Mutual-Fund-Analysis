# 📊 Mutual Fund Analysis & Recommendation System

## 📌 Project Overview

This project analyses **814 mutual fund schemes** to identify funds with strong risk-adjusted characteristics using Python, Excel, and Power BI.

Python was used for data cleaning, scoring, and ranking. Excel contains the formatted Top-30 recommendation list, while Power BI provides an interactive dashboard for exploring mutual fund performance and characteristics.

## 🎯 Project Objectives

- Analyse 814 mutual fund schemes.
- Clean and prepare the mutual fund dataset.
- Develop a weighted scoring methodology.
- Identify the Top 30 mutual fund recommendations.
- Build an interactive Power BI dashboard.
- Explore fund performance, expenses, AUM, and risk.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data cleaning and analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Jupyter Notebook | Analysis and implementation |
| Microsoft Excel | Top-30 recommendations |
| Power BI | Interactive dashboard |
| Data Visualization | Insights and comparisons |

## 📂 Project Structure

```text
Mutual-Fund-Analysis/
│
├── Mutual_Fund_Analysis.ipynb
│
├── Top_30_Mutual_Funds.xlsx
│
├── MutualFund_Dashboard.pbix
│
├── Mutual_Fund_PowerBI_Data.csv
│
├── Mutual_Fund_Project_Writeup.docx
│
├── screenshots/
│   ├── dashboard_overview.png
│   ├── fund_performance.png
│   └── category_analysis.png
│
└── README.md
```

## 🔍 Data Preparation

- Original dataset contained 814 mutual fund schemes.
- Standardised column names.
- Converted numerical fields into numeric format.
- Cleaned text fields.
- Checked duplicate records.
- Used funds with available 3-year returns, leaving 793 funds for scoring.

## 📈 Scoring Methodology

A weighted scoring model using Min-Max normalisation was developed.

| Parameter | Weight |
|---|---:|
| 3-Year Return | 35% |
| Lower Expense Ratio | 20% |
| Fund Age | 15% |
| Positive 1-Year Return | 15% |
| Lower Risk Level | 15% |
| **Total** | **100%** |

The final scores were used to rank eligible funds and select the Top 30 recommendations.

## 🧹 Data Quality Treatment

Repeated 1-year and 3-year return pairs were checked across different fund sub-categories.

- 24 funds were flagged for repeated return values.
- These funds were retained in the Power BI dashboard.
- They were excluded from the recommendation ranking.
- This precaution does not establish that the reported values are incorrect.

## 📊 Power BI Dashboard

The interactive dashboard includes all 814 mutual fund schemes.

### Dashboard Features

- Fund Type
- Category
- Sub-category
- Risk Level
- Rating
- Asset Management Company (AMC)
- AUM analysis
- Fund manager comparison

### Dashboard Screenshots

The following screenshots showcase the Power BI dashboard and its visual insights.

![Dashboard Overview](screenshots/Screenshot(2383))




## 📌 Key Insights

| Metric | Result |
|---|---:|
| Total Mutual Fund Schemes | 814 |
| Funds Used for Scoring | 793 |
| Average 3-Year Return | 18.53% |
| Average Expense Ratio | 0.71% |
| Average Minimum SIP | ₹557 |
| Median Minimum Lumpsum | ₹5,000 |
| Flagged Funds | 24 |
| Total Reported AUM | Approximately 3,103,663 |

### Important Findings

- Equity and Debt funds account for the largest AUM totals.
- The dashboard compares AUM across AMCs and fund managers.
- Interactive filters enable detailed fund-level analysis.
- The weighted scoring model supports systematic fund comparisons.

## 📁 Project Deliverables

1. **Jupyter Notebook:** `Mutual_Fund_Analysis.ipynb`
2. **Top-30 Excel Shortlist:** `Top_30_Mutual_Funds.xlsx`
3. **Power BI Dashboard:** `MutualFund_Dashboard.pbix`
4. **Dashboard Dataset:** `Mutual_Fund_PowerBI_Data.csv`
5. **Project Documentation:** `Mutual_Fund_Project_Writeup.docx`

## 🏁 Conclusion

This project provides a reproducible approach to comparing mutual funds using returns, expenses, fund age, short-term performance, and risk.

The Top-30 recommendation list is an analytical shortlist for research and comparison, not personal investment advice. Investors should conduct further research before making investment decisions.

## 👩‍💻 Author

**Akshitha Choudam**

GitHub: [AKSHITHACHOUDAM1703](https://github.com/AKSHITHACHOUDAM1703)

---

⭐ If you find this project useful, feel free to explore the repository!
