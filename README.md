# Retail Banking Customer & Transaction Analysis (SQL Project)

## 📌 Project Overview
This project analyzes a retail banking transaction dataset to extract insights on customer behavior, spending patterns, and fraud detection.

The objective is to simulate real-world data analysis tasks relevant to financial institutions and support data-driven decision-making.

---

## 📊 Dataset Description
The dataset contains customer and transaction-level data including:

- Customer demographics (Age, Gender, Location)
- Transaction details (Amount, Type, Date)
- Merchant information (Category, ID)
- Fraud indicator (`Is_Fraud`)

⚠️ **Note:** Each customer has only one transaction in the dataset, so frequency-based analysis (e.g., repeat customers, churn) is not applicable.

---

## 🎯 Key Analysis Performed

### 1. Overview Metrics
- Total transactions and total revenue
- Total unique customers

### 2. Customer Analysis
- Identified top 10 customers by total spending
- Calculated average transaction value per customer

### 3. Time-Based Analysis
- Monthly transaction trends
- Observed that all transactions occur in a single month (limitation of dataset)

### 4. Fraud Analysis
- Fraud vs non-fraud transaction distribution
- Fraud rate (%)
- Fraud patterns by:
  - Merchant category
  - Transaction type

### 5. Customer Segmentation
- Segmented customers into:
  - High Value
  - Medium Value
  - Low Value
- Analyzed distribution across segments

---

## 🛠️ SQL Concepts Used
- Aggregations (`SUM`, `COUNT`, `AVG`)
- `GROUP BY` and filtering
- Common Table Expressions (CTEs)
- Window Functions (`RANK`)
- Conditional logic (`CASE WHEN`)
- Date transformation (`STR_TO_DATE`, `DATE_FORMAT`)

---

## 📈 Key Insights
- A small segment of customers contributes significantly to total revenue
- Fraudulent transactions are concentrated in specific categories and transaction types
- Customer segmentation helps identify high-value users for targeted strategies
- Dataset limitations highlight the importance of understanding data before analysis

---

## 📁 Project Structure
Banking-SQL-Project/  
│  
├── banking_analysis.sql  
└── README.md  

---

## 🚀 Tools Used
- MySQL
- SQL (for data analysis)

---

## 📌 Conclusion
This project demonstrates the use of SQL for solving real-world business problems in the banking domain, including fraud detection and customer segmentation.

---
