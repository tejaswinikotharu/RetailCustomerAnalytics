# Retail Customer Behavior Analytics Platform

An end-to-end data analytics project that analyzes retail customer shopping behavior using **Python**, **PostgreSQL**, **SQL**, and **Power BI**. The project demonstrates the complete analytics workflow—from data preprocessing and database integration to business analysis and interactive dashboard development.

---

## Project Overview

Retail businesses generate large amounts of customer transaction data every day. This project transforms raw retail customer data into meaningful business insights by:

- Cleaning and preprocessing the dataset using Python
- Performing feature engineering to improve analysis
- Loading the processed data into PostgreSQL
- Writing SQL queries to answer business questions
- Creating an interactive Power BI dashboard for visualization

---

## Tech Stack

- **Python**
  - Pandas
  - NumPy
- **PostgreSQL**
- **SQL**
- **Power BI**
- **Jupyter Notebook**

---

## Dataset

The project uses a retail customer shopping dataset containing approximately **3,900 customer records** with information such as:

- Customer ID
- Age
- Gender
- Category
- Item Purchased
- Purchase Amount
- Review Rating
- Location
- Size
- Color
- Season
- Subscription Status
- Shipping Type
- Discount Applied
- Previous Purchases
- Payment Method
- Frequency of Purchases

---

## Project Workflow

```
Raw Dataset
        │
        ▼
Data Cleaning & Preprocessing (Python)
        │
        ▼
Feature Engineering
        │
        ▼
PostgreSQL Database
        │
        ▼
Business Analysis using SQL
        │
        ▼
Interactive Power BI Dashboard
```

---

## Data Preprocessing

The dataset was cleaned and transformed using Python.

### Data Cleaning

- Checked for missing values
- Filled missing review ratings using the median review rating within each product category
- Removed redundant columns
- Standardized column names
- Verified data consistency

### Feature Engineering

Created new features to improve business analysis:

- **Age Group**
  - Young Adult
  - Adult
  - Middle-aged
  - Senior

- **Purchase Frequency (Days)**
  - Converted purchase frequency categories into numeric day values for easier analysis.

---

## PostgreSQL Integration

The cleaned dataset was loaded into PostgreSQL using SQLAlchemy, enabling efficient querying and business analysis.

---

## SQL Analysis

Developed **15 business SQL queries** to analyze customer purchasing behavior.

### Business Questions

- Total revenue by gender
- Customers purchasing above average using discounts
- Highest-rated products
- Average purchase amount by shipping type
- Subscription vs non-subscription spending
- Discount purchase analysis
- Customer segmentation
- Top-selling products
- Repeat customer analysis
- Revenue by age group
- Revenue by category
- Revenue by season
- Revenue by location
- Preferred payment methods
- Average review rating by category

### SQL Concepts Used

- Aggregate Functions
- GROUP BY
- ORDER BY
- CASE Statements
- Common Table Expressions (CTEs)
- Window Functions
- Subqueries

---

## Power BI Dashboard

The Power BI dashboard provides interactive business insights through:

### KPI Cards

- Total Customers
- Total Revenue
- Average Purchase Amount
- Average Review Rating

### Visualizations

- Revenue by Category
- Revenue by Age Group
- Revenue by Season
- Customer Subscription Distribution

### Interactive Filters

- Category
- Gender
- Subscription Status
- Shipping Type

---

## Dashboard Preview

> Add a screenshot of your Power BI dashboard here.

Example:

```
images/dashboard.png
```

---

## Key Business Insights

- Clothing generated the highest revenue among all product categories.
- Young Adult customers contributed significantly to overall revenue.
- The average customer purchase amount is approximately **$59.76**.
- The average customer review rating is **3.75**.
- Most customers are non-subscribers.
- Customer spending varies across different seasons.

---

## Project Structure

```
RetailCustomerAnalytics/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── retail_customer_analysis.ipynb
│
├── sql/
│   └── retail_queries.sql
│
├── powerbi/
│   └── Retail_Customer_Behavior_Dashboard.pbix
│
├── presentation/
│   └── Retail_Customer_Analytics_Presentation.pptx
│
├── images/
│   └── dashboard.png
│
├── README.md
│
└── .gitignore
```

---

## Future Enhancements

- Customer segmentation using Machine Learning
- Customer purchase prediction
- Product recommendation system
- Real-time dashboard integration
- Cloud database deployment
- Automated data pipeline

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- PostgreSQL Database Integration
- SQL Query Development
- Business Analytics
- Dashboard Development using Power BI
- Data Visualization

---

## Author

**Tejaswini Kotharu**

B.Tech – Computer Science Engineering(DS)

---

## License

This project is developed for educational and portfolio purposes.