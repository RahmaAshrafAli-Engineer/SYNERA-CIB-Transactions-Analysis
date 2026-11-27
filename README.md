# 💳 SYNERA | CIB Transactions Analysis

### Bank 1 – CIB-Inspired Synthetic Banking Environment

**Uncovering Transaction Patterns & Customer Financial Behavior**

<p align="center">
  <img src="https://img.shields.io/badge/Project-SYNERA-2563EB?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Bank-01%20%7C%20CIB-0D9488?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Transactions-2.29M%2B-7C3AED?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
</p>

## 📌 Project Overview

This repository presents the Transactions Data Analysis component of **SYNERA**, a Federated Learning-based financial intelligence graduation project designed to enable collaborative intelligence across multiple banking institutions while preserving data privacy.

The analysis focuses on **Bank 1 – CIB (Commercial International Bank)** within a simulated banking environment.

With more than 2.29 million transaction records, this component aims to uncover transaction patterns, understand customer spending behavior, identify financial activity trends, and extract actionable business insights.

**Important:** The dataset is synthetic and CIB-inspired. It does not contain actual CIB customer or banking transaction records, and this project is not officially affiliated with CIB.

## 🎯 Project Objectives

- Analyze large-scale banking transaction data.
- Understand transaction behavior and activity patterns.
- Explore transaction amount distributions.
- Identify spending and financial activity trends.
- Examine transaction frequency and customer engagement.
- Investigate temporal patterns in banking transactions.
- Aggregate transaction-level information into customer-level behavioral indicators.
- Support customer profiling and personalized financial services.
- Prepare transaction-derived features for downstream machine learning applications.

## 📊 Dataset Overview

| Metric | Value |
|---|---:|
| Project | SYNERA |
| Bank | Bank 1 – CIB |
| Dataset | Transactions |
| Transaction Records | 2,296,086 |
| Data Type | Synthetic Banking Transactions |

### Data Scope

The analysis uses the local training data belonging to Bank 1:

`bank_1/train`

The global test dataset is excluded from the local exploratory analysis to preserve the intended separation between local training data and global evaluation data.

## 🔍 Exploratory Data Analysis

### 1. Data Understanding & Quality Assessment

- Dataset structure and dimensions.
- Column names and data types.
- Missing values assessment.
- Duplicate transaction checks.
- Unique customer identification.
- Data consistency and validation.

### 2. Transaction Amount Analysis

Explore the financial distribution of transaction amounts through:

- Descriptive statistics.
- Mean, median, minimum, and maximum.
- Standard deviation and variance.
- Distribution and skewness analysis.
- Outlier detection.
- Transaction amount visualization.

### 3. Transaction Behavior Analysis

Investigate transaction activity through:

- Transaction type distribution.
- Transaction category analysis, where available.
- Frequency of different transaction activities.
- Customer transaction activity.
- Differences in transaction behavior.

### 4. Temporal Analysis

Explore how banking activity changes over time:

- Daily transaction patterns.
- Monthly transaction trends.
- Transaction activity across different time periods.
- Peak transaction periods.
- Changes in transaction volumes and amounts.

### 5. Customer-Level Transaction Analysis

Aggregate transaction-level records to understand individual customer behavior.

Potential analytical indicators include:

| Metric | Description |
|---|---|
| Total Transactions | Number of transactions per customer |
| Total Transaction Amount | Aggregate transaction amount |
| Average Transaction Amount | Average value per transaction |
| Maximum Transaction Amount | Largest transaction value |
| Minimum Transaction Amount | Smallest transaction value |
| Transaction Frequency | Customer transaction activity |
| Total Credit Amount | Aggregated credit activity, where transaction direction is available |
| Total Debit Amount | Aggregated debit activity, where transaction direction is available |

These indicators help transform raw transaction records into meaningful customer-level financial features.

## 🧮 Analytical Calculations

### 1. Average Transaction Amount

**Average Transaction Amount = Total Transaction Amount / Number of Transactions**

### 2. Total Transaction Volume

**Total Transaction Volume = Sum of All Transaction Amounts**

### 3. Transaction Frequency

**Transaction Frequency = Number of Transactions per Customer**

### 4. Customer Average Transaction Value (ATV)

**Customer ATV = Customer Total Transaction Amount / Customer Transaction Count**

### 5. Total Credit Amount

**Total Credit Amount = Sum of All Credit Transactions**

### 6. Total Debit Amount

**Total Debit Amount = Sum of All Debit Transactions**

These calculations help quantify transaction volume, customer activity, and individual spending behavior.



### Notation

| Symbol | Meaning |
|---|---|
| \(N\) | Total number of transactions |
| \(A_i\) | Amount of transaction \(i\) |
| \(C_i\) | Customer ID associated with transaction \(i\) |
| \(j\) | Specific customer identifier |
| \(I(\cdot)\) | Indicator function (1 if true, 0 otherwise) |

These metrics help quantify transaction volume, customer activity, and individual transaction behavior.

## 📈 Key Business Insights

The analysis is designed to answer important banking questions:

- What are the most common transaction patterns?
- How are transaction amounts distributed?
- Which customers demonstrate higher transaction activity?
- How does transaction activity change over time?
- Are there differences between customer spending patterns?
- Can transaction behavior reveal meaningful customer financial profiles?
- How can transaction-derived indicators improve personalized banking recommendations?

## 🔗 Integration with SYNERA

Transaction analysis is an essential component of the broader SYNERA customer intelligence pipeline.

| Component | Purpose |
|---|---|
| Customer Data Analysis | Customer demographics and characteristics |
| Financial Profiles Analysis | Income, expenses, savings, and debt |
| Transactions Analysis | Transaction behavior and financial activity |
| Customer-Level Integration | Combining customer and transaction-derived features |
| Customer Segmentation | Discovering behavioral customer groups |
| Loan Recommendation | Supporting personalized financial recommendations |

The transaction dataset is connected to customer information through the customer identifier, `customer_id`.

## 🤖 Machine Learning & Federated Learning Relevance

Transaction-derived features can contribute to local machine learning models by providing behavioral information beyond static customer attributes.

Within SYNERA:

- Each bank maintains its own local transaction data.
- Raw transaction records remain decentralized.
- Local datasets support bank-specific feature engineering and model development.
- Federated Learning enables collaborative model training without directly exchanging raw banking records.

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive visualizations |
| Jupyter Notebook | Exploratory analysis |

## 🏦 SYNERA – Participating Banks

The project simulates a four-bank Federated Learning environment:

1. Bank 1 – CIB
2. Bank 2 – National Bank of Egypt
3. Bank 3 – Banque Misr
4. Bank 4 – Banque du Caire

This repository represents the local Transactions Analysis for Bank 1.

## 👩‍💻 Project Leadership

**Rahma Ashraf Ali Faragallah**

Team Leader | AI Lead & AI Developer

**Graduation Project:** SYNERA

---

*Turning millions of transactions into meaningful financial intelligence.*
