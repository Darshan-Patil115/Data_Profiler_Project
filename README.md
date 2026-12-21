# Customer Churn - Simple Data Analysis

A simple beginner project that cleans customer data and explores it with charts, to understand **why customers leave (churn)**.

## Problem Statement
Predict whether a customer will churn (leave the company) based on purchase behaviour.
`churn = 1` means the customer left, `churn = 0` means the customer stayed.

## Project Files
```
.
├── Customer_Churn_Simple.ipynb   # Notebook with code, results and charts
├── customer_data.csv             # Dataset (500 customers, with some missing values and duplicates)
├── profiling_report.html         # Data profiling report (open in browser)
├── Theory_Concepts.pdf           # Short theory notes
├── README.md                     # This file
└── images/                       # Charts saved from the notebook
    ├── 1_income_distribution.png
    ├── 2_churn_count.png
    ├── 3_gender_purchases.png
    ├── 4_purchases_vs_spent.png
    └── 5_correlation_heatmap.png
```

## Dataset Columns
| Column | Meaning |
|---|---|
| customer_id | Unique customer number |
| age | Age of the customer |
| gender | Male / Female |
| income | Yearly income |
| city | City of the customer |
| purchases | Number of purchases |
| total_spent | Total money spent |
| last_purchase_days | Days since the last purchase |
| churn | 1 = left, 0 = stayed |

> The data is sample (made-up) data created for learning.

## What the Notebook Does
1. **Load** the CSV file with Pandas.
2. **Look at the data:** shape, `head()`, `tail()`, `info()`, `describe()`, missing values and duplicates.
3. **Clean the data:** remove duplicates, fix gender text, fill missing values (median for numbers, most common value for city).
4. **Make 5 charts** and write a short note under each.
5. **Create a data profiling report** with `ydata-profiling` (missing values, statistics, correlations and warnings).

## Charts
| Chart | What it shows |
|---|---|
| Income Distribution | Most customers have a middle income |
| Churn Count | About 30% of customers left |
| Average Purchases by Gender | Female customers buy a little more |
| Purchases vs Total Spent | More purchases means more money spent |
| Correlation Heatmap | `last_purchase_days` has the strongest link with churn |

## Data Profiling Report
The report is saved as `profiling_report.html` (open it in any browser). It shows missing values, descriptive statistics, correlations and warnings.

Warnings found in this data:
- `churn` and `last_purchase_days` are highly correlated.
- `purchases` and `total_spent` are highly correlated.
- `customer_id` has all unique values, so it should not be used as a model feature.

## Key Findings
- Missing values (age, income, city) and 10 duplicate rows were found and cleaned.
- About 30% of customers churned.
- Customers who have not bought for a long time are more likely to leave.
- Customers with lower income and fewer purchases are also more likely to leave.

## How to Run
1. Install the libraries:
   ```bash
   pip install numpy pandas matplotlib seaborn ydata-profiling jupyter
   ```
2. Start Jupyter and open the notebook:
   ```bash
   jupyter notebook Customer_Churn_Simple.ipynb
   ```
3. Run all cells. Keep `customer_data.csv` in the same folder as the notebook.
4. If you see `No module named 'pkg_resources'`, run `pip install setuptools`.

## Libraries Used
NumPy, Pandas, Matplotlib, Seaborn, ydata-profiling (Pandas Profiling)
