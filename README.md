# Olist E-Commerce — Approval & Processing Time Analysis

## Project Overview

This project explores order processing time in the Olist Brazilian E-Commerce dataset. The analysis focuses on the duration between order approval and handover to the carrier, differences in processing time across payment methods, and the relationship between processing time and customer review scores.

Through this analysis, I aim to understand how efficiently orders move from approval to carrier handover, identify differences in processing time across payment methods, and examine whether longer processing durations are associated with lower customer satisfaction.

## Business Objectives

This project covers three business cases to evaluate order processing efficiency and its relationship with payment methods and customer satisfaction:

### Business Case 1: Processing Time Distribution

**Objective:** Analyze the average processing time from order approval to carrier handover and examine its distribution across different time intervals.

### Business Case 2: Processing Time by Payment Type

**Objective:** Examine whether average processing time differs across payment methods and identify payment categories with longer processing durations.

### Business Case 3: Processing Time vs Customer Review Score

**Objective:** Identify whether longer processing times are associated with lower customer review scores.

## Dataset

This project uses the Olist Brazilian E-Commerce Public Dataset from Kaggle.

**Main Tables Used:**

- `orders_dataset` — Provides order timestamps used to calculate processing time from order approval to carrier handover.
- `order_payments_dataset` — Provides payment information used to compare processing time across payment methods.
- `order_reviews_dataset` — Provides customer review scores used to examine the relationship between processing time and customer satisfaction.

**Data Scope:**

- Processing Time is defined as the duration between `order_approved_at` and `order_delivered_carrier_date`.
- The analysis uses orders with valid timestamps required to calculate processing time.
- A total of 1,359 orders with negative processing time are excluded because their timestamps do not follow the expected business process sequence.
- A total of 5,487 orders identified as outliers using the IQR method are retained because their timestamps were verified as valid.
- One order without payment type information is excluded from the second business case.
- A total of 722 orders without review score information are excluded from the third business case.
- Processing Time is different from Approval Time, which measures the duration between order purchase and order approval.

## Tools & Technologies

- **Python** — Main programming language for data analysis.
- **Pandas** — Data cleaning, transformation, merging, and aggregation.
- **NumPy** — Numerical operations and data processing.
- **Matplotlib** — Data visualization.
- **Seaborn** — Statistical data visualization.
- **Matplotlib Ticker** — Chart axis formatting.
- **Jupyter Notebook** — Interactive environment for analysis and documentation.
- **Tableau** — Dashboard development and data visualization.

## Analysis Workflow

1. **Import Libraries** — Import the required Python libraries for data processing, analysis, and visualization.
2. **Data Gathering** — Load the orders, order payments, and order reviews datasets.
3. **Data Understanding** — Review dataset structures, columns, data types, and sample records to understand the available information.
4. **Data Quality Assessment & Cleaning** — Check missing values, invalid timestamps, and potential outliers in processing time.
5. **Data Preparation** — Calculate processing time, remove records with negative processing durations, and prepare datasets for payment and review score analysis.
6. **Exploratory Data Analysis (EDA)** — Analyze processing time distribution, compare average processing time by payment method, and examine its correlation with customer review scores.
7. **Key Insights** — Summarize the main findings from each business case.
8. **Business Implications** — Translate the findings into considerations for fulfillment monitoring, payment process evaluation, and customer experience improvement.

## Key Findings

### Business Case 1: Processing Time Distribution

- The analysis covers **96,285 orders** with valid and non-negative processing time.
- The average processing time is **2.86 days**, while the median is **1.85 days**.
- **65,517 orders (68.04%)** have a processing time of less than 3 days.
- **89,632 orders (93.09%)** have a processing time of less than 7 days.
- A total of 5,487 orders are identified as outliers using the IQR method. These records are retained because their timestamps are valid and represent unusually long processing durations.

### Business Case 2: Processing Time by Payment Type

- **Credit Card + Voucher** has the longest average processing time at **2.99 days**, covering 2,170 orders.
- **Credit Card** has an average processing time of **2.87 days**, covering 72,034 orders.
- **Credit Card + Debit Card** has the shortest average processing time at **0.75 days**, but this category contains only one order and is not representative of a broader pattern.
- The differences in average processing time should be interpreted alongside the number of orders in each payment category.

### Business Case 3: Processing Time vs Customer Review Score

- The correlation between processing time and review score is **-0.1561**.
- This indicates a weak negative correlation, meaning longer processing times tend to be associated with lower customer review scores.
- The relationship is relatively weak, suggesting that processing time is not the only factor associated with customer satisfaction.

## Dashboard Preview

The dashboard presents an overview of order processing time distribution, compares average processing time across payment methods, and examines the relationship between processing time and customer review scores.

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/DashboardApprovalandProcessingTimeAnalysis/DashboardApprovalandProcessingTimeAnalysis)**

### Dashboard Screenshot

![Approval and Processing Time Dashboard](Dashboard/Dashboard_Approval_and_Processing_Time_Analysis.png)

## Business Implications

- **Maintain processing efficiency:** Since 93.09% of orders have a processing time of less than 7 days, the business can continue monitoring existing fulfillment performance while maintaining operational consistency.
- **Monitor unusually long processing times:** Orders with extended processing durations should receive additional attention to identify potential bottlenecks before they affect subsequent delivery stages.
- **Evaluate payment-related differences:** The differences in average processing time across payment categories can be investigated further, particularly for categories with longer processing durations. However, differences in order volume should be considered before making operational changes.
- **Consider other customer satisfaction factors:** The weak negative correlation between processing time and review scores suggests that improving processing speed alone may not significantly improve customer satisfaction. Other factors, such as delivery speed, product condition, and service quality, should also be considered.

## Repository Structure

```text
Approval-and-Processing-Time-Analysis-Olist-Dataset/
│
├── Approval & Processing Time.ipynb
│
└── Dashboard/
    └── Dashboard_Approval_and_Processing_Time_Analysis.png
```

## Conclusion

This analysis shows that most orders are processed within a relatively short period, with 93.09% completed in less than 7 days. However, some orders experience considerably longer processing durations, making them important to monitor as part of fulfillment operations.

The analysis also identifies differences in average processing time across payment methods, while the relationship between processing time and customer review scores is relatively weak and negative. These findings highlight the importance of monitoring processing efficiency while considering other factors that contribute to the overall customer experience.

## Project Category

**Data Analysis | E-Commerce | Order Processing & Operational Efficiency Analysis**

**Dataset:** Olist Brazilian E-Commerce Public Dataset
