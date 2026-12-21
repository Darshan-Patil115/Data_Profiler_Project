# 📊 Customer Churn Analysis & Data Profiling

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A beginner-friendly exploratory data analysis (EDA) project that inspects, cleans, and visualizes customer data to understand **why customers churn** and to prepare the dataset for machine learning.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Visualizations & Insights](#-visualizations--insights)
- [Key Findings](#-key-findings)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Automated Profiling Report](#-automated-profiling-report)
- [Next Steps](#-next-steps)
- [Author](#-author)

---

## 🔍 Overview

Customer churn, when customers stop doing business with a company, directly impacts revenue. This project walks through a complete, simple EDA pipeline:

1. Inspect the raw data
2. Clean missing values and duplicates
3. Visualize patterns related to churn
4. Generate an automated profiling report

The end result is a clean dataset that is ready for building a churn prediction model.

## 🗂 Dataset

The analysis uses `customer_data.csv`, which contains customer demographics and purchase behavior:

| Column | Description |
|---|---|
| `customer_id` | Unique customer identifier |
| `age` | Customer age |
| `gender` | Customer gender |
| `city` | Customer city |
| `income` | Customer income |
| `purchases` | Number of purchases made |
| `total_spent` | Total amount spent |
| `last_purchase_days` | Days since the customer's last purchase |
| `churn` | Target variable: `0` = Stayed, `1` = Left |

## ⚙️ Project Workflow

### 1. Data Inspection
- Checked shape, head/tail, data types (`df.info()`), and summary statistics (`df.describe()`)
- Identified **missing values** in `age`, `income`, and `city`
- Detected **duplicate rows**

### 2. Data Cleaning
- Removed duplicate rows
- Standardized the `gender` column (capitalization)
- Filled missing `age` and `income` with the **median**
- Filled missing `city` with the **mode**
- Verified that no missing values or duplicates remain

### 3. Exploratory Visualization
Five charts were created to explore distributions and relationships (shown below).

---

## 📈 Visualizations & Insights

### 1. Income Distribution
Most customers fall in a middle-income range, while very high or very low incomes are rare.

<p align="center">
  <img src="images/1_income_distribution.png" alt="Income Distribution" width="600">
</p>

### 2. Churn Count
Roughly **30% of customers left** (churn = 1) and about **70% stayed**.

<p align="center">
  <img src="images/2_churn_count.png" alt="Churn Count" width="600">
</p>

### 3. Average Purchases by Gender
Female customers make slightly more purchases than male customers on average.

<p align="center">
  <img src="images/3_gender_purchases.png" alt="Average Purchases by Gender" width="600">
</p>

### 4. Purchases vs Total Spent
Customers who make more purchases also tend to spend more money overall.

<p align="center">
  <img src="images/4_purchases_vs_spent.png" alt="Purchases vs Total Spent" width="600">
</p>

### 5. Correlation Heatmap
`last_purchase_days` is the strongest indicator of churn: the longer a customer goes without buying, the more likely they are to leave.

<p align="center">
  <img src="images/5_correlation_heatmap.png" alt="Correlation Heatmap" width="650">
</p>

---

## 💡 Key Findings

- **~30% churn rate**: a notable share of customers are leaving.
- **Recency matters most**: customers who haven't purchased recently are the highest churn risk.
- **Engagement drives revenue**: more purchases correlate with higher total spending.
- **The cleaned dataset is ready** for machine learning to predict churn.

## 🛠 Tech Stack

- **Python**
- **NumPy**, **Pandas**: data manipulation
- **Matplotlib**, **Seaborn**: visualization
- **ydata-profiling**: automated data profiling
- **Jupyter Notebook**

## 📁 Project Structure

```
Data_Profiler_Project/
├── images/
│   ├── 1_income_distribution.png
│   ├── 2_churn_count.png
│   ├── 3_gender_purchases.png
│   ├── 4_purchases_vs_spent.png
│   └── 5_correlation_heatmap.png
├── Customer_Churn_Simple.ipynb
├── customer_data.csv
├── profiling_report.html
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation

```bash
# Clone the repository
git clone https://github.com/Darshan-Patil115/Data_Profiler_Project.git
cd Data_Profiler_Project

# Install dependencies
pip install numpy pandas matplotlib seaborn ydata-profiling jupyter
```

### Run the Notebook

```bash
jupyter notebook Customer_Churn_Simple.ipynb
```

> Make sure `customer_data.csv` is in the project root and an `images/` folder exists, since the notebook saves charts there.

## 🧾 Automated Profiling Report

The notebook also generates a full interactive report with [ydata-profiling](https://github.com/ydataai/ydata-profiling):

```python
from ydata_profiling import ProfileReport

report = ProfileReport(df, title="Customer Data Profiling Report")
report.to_file("profiling_report.html")
```

Open `profiling_report.html` in your browser to explore distributions, correlations, missing values, and alerts for every column.

## 🔮 Next Steps

- Build and compare churn prediction models (Logistic Regression, Random Forest, XGBoost)
- Engineer features such as purchase frequency and average order value
- Handle class imbalance and evaluate with precision, recall, and ROC-AUC
- Deploy the best model as a simple dashboard or API

## 👤 Author

**Darshan Patil**
GitHub: [@Darshan-Patil115](https://github.com/Darshan-Patil115)

---

⭐ If you found this project useful, consider giving it a star!
