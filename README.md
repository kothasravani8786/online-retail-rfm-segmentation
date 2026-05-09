# Online Retail Customer Analysis using RFM Segmentation

## Project Overview

This project analyzes online retail transaction data to understand customer purchasing behavior, identify high-value customers, detect inactive customers, and generate business recommendations.

The project applies RFM (Recency, Frequency, Monetary) customer segmentation and predictive analytics techniques to improve customer retention and business decision-making.

---

## Problem Statement

Businesses often struggle to:
- Identify valuable customers
- Detect customers likely to churn
- Understand purchasing behavior
- Improve customer retention strategies

The objective of this project is to use data analytics and customer segmentation techniques to identify customer groups and analyze inactivity risk.

---

## Dataset Information

### Dataset Source
UCI Machine Learning Repository / Kaggle

### Dataset Description
The dataset contains over 541,000 retail transactions across multiple countries.

Variables include:
- Invoice Number
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

---

## Technologies Used

- R
- dplyr
- ggplot2
- lubridate
- corrplot
- scales

---

## Data Cleaning & Preparation

The following preprocessing steps were performed:
- Removed missing Customer IDs
- Removed cancelled/invalid transactions
- Removed negative quantities and prices
- Created TotalAmount variable
- Formatted invoice dates

---

## Exploratory Data Analysis

The analysis includes:
- Monthly Revenue Trends
- Top Countries by Revenue
- Top Customers by Spending
- Customer Segmentation
- Correlation Analysis

---

## Customer Segmentation using RFM

RFM stands for:
- Recency
- Frequency
- Monetary Value

Customers were segmented into:
- VIP
- Loyal
- Regular
- At Risk

---

## Predictive Modeling

A Logistic Regression model was used to analyze customer inactivity risk.

Key finding:
Customers with higher purchase frequency and spending are less likely to become inactive.

---

## Key Insights

- Revenue shows strong seasonality during September–November.
- The United Kingdom contributes the highest revenue.
- A small group of customers generates a large share of total sales.
- Customer engagement strongly impacts retention.

---

## Business Recommendations

- Implement loyalty programs for VIP customers
- Launch re-engagement campaigns for inactive customers
- Expand marketing outside the UK
- Increase promotions during seasonal peaks

---

## Limitations

- Dataset lacks customer demographic information
- Historical transaction data only
- Customer inactivity defined using business rules

---

## Conclusion

This project successfully demonstrates how customer analytics and RFM segmentation can help businesses improve customer retention, identify high-value customers, and make data-driven marketing decisions.

---

## Repository Structure

```text
data/           -> Dataset files
notebooks/      -> R Markdown analysis
visuals/        -> Graphs and visualizations
outputs/        -> Processed outputs and predictions
references/     -> Dataset references

---

Author

Sravani Kotha
Master's in Computer Science
University of Houston