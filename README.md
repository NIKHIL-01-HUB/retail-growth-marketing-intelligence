# Retail Growth Marketing Intelligence

## Executive Summary

Retail Growth Marketing Intelligence is an end-to-end business analytics project designed to transform raw retail transaction data into actionable business insights.

The project combines customer analytics, KPI engineering, customer segmentation, cohort retention analysis, market basket analysis, and executive dashboarding to provide a comprehensive view of retail performance and customer behavior.

Using Python for analytics and Power BI for visualization, the project demonstrates how data can be leveraged to improve customer retention, optimize marketing strategies, and support executive decision-making.

---

## Business Problem

Retail organizations generate large volumes of transactional data but often struggle to translate that information into strategic business decisions.

Key challenges include:

* Understanding customer purchasing behavior
* Identifying high-value customer segments
* Measuring customer retention and churn risk
* Monitoring business performance through KPIs
* Converting analytical findings into executive-level insights

This project addresses these challenges through a structured analytics framework and an interactive Power BI dashboard.

---

## Project Objectives

* Build a scalable retail analytics workflow
* Develop customer value models using RFM analysis
* Segment customers using machine learning techniques
* Analyze customer retention through cohort analysis
* Generate business-focused KPIs
* Create executive dashboards for decision support
* Deliver actionable recommendations for growth and retention

---

## Dataset Overview

**Data Source

Retail sales dataset inspired by the Kaggle dataset:

Retail Sales Data with Seasonal Trends and Marketing

The original dataset was enhanced through:

* Data validation
* Data cleaning
* Feature engineering
* KPI generation
* Customer value modeling
* Customer segmentation
* Retention analysis

---

## Key Project Metrics

| Metric              |                 Value |
| ------------------- | --------------------: |
| Total Revenue       |         $1,099,197.18 |
| Total Orders        |                10,000 |
| Total Customers     |                 1,986 |
| Average Order Value |               $109.92 |
| Dashboard Size      | 1.49 MB Power BI File |

---

## Analytics Workflow

### 1. Data Acquisition & Validation

* Dataset ingestion
* Data quality assessment
* Missing value analysis
* Duplicate detection
* Validation reporting

### 2. Exploratory Data Analysis

* Revenue analysis
* Customer analysis
* Product analysis
* Regional analysis
* Business composition assessment

### 3. Customer Value Modeling

Implemented an RFM framework:

* Recency
* Frequency
* Monetary Value

Generated:

* Customer Value Index
* Customer Value Bands
* RFM Scores
* RFM Codes

### 4. Customer Segmentation

Applied K-Means clustering using:

* Recency
* Frequency
* Monetary

Model evaluation included:

* Silhouette Score
* Davies-Bouldin Index
* PCA-based visualization

Generated business-oriented customer segments for marketing strategy development.

### 5. Cohort Retention Analysis

Built customer retention cohorts to:

* Measure retention trends
* Identify churn patterns
* Evaluate customer lifecycle performance
* Support retention strategy planning

### 6. KPI Engineering

Generated business KPIs including:

* Revenue
* Orders
* Customers
* AOV
* Revenue per Customer
* Repeat Customer Rate
* Retention Rate
* Churn Rate
* Category Performance
* Regional Performance

### 7. Dashboard Development

Created a multi-page Power BI dashboard designed for executive decision-making.

---

## Power BI Dashboard Overview

### Page 1 — Executive Overview

Provides a high-level business performance summary.

Key features:

* Revenue KPIs
* Customer KPIs
* Monthly Revenue Trends
* Regional Performance
* Product Performance

---

### Page 2 — Customer Intelligence

Focuses on customer behavior and value analysis.

Key features:

* RFM Segmentation
* Customer Value Bands
* Customer Distribution
* Customer Revenue Contribution
* Customer Retention Metrics

---

### Page 3 — Product Portfolio

Analyzes product and category performance.

Key features:

* Category Revenue
* Product Performance
* SKU Analysis
* Product Contribution Analysis

---

### Page 4 — Executive Strategy

Supports strategic decision-making through insights and recommendations.

Key features:

* Customer Segment Insights
* Cohort Retention Analysis
* Growth Opportunities
* Strategic Recommendations

---

## Dashboard Screenshots

### Executive Overview

![Executive Overview](images/executive_overview.png)

### Customer Intelligence

![Customer Intelligence](images/customer_intelligence.png)

### Product Portfolio

![Product Portfolio](images/product_portfolio.png)

### Executive Strategy

![Executive Strategy](images/executive_strategy.png)

---

## Key Business Insights

### Customer Analytics

* Identified high-value customer segments using RFM modeling
* Quantified customer value through a Customer Value Index
* Segmented customers based on purchasing behavior

### Retention Intelligence

* Built cohort-based retention analysis
* Identified retention opportunities and churn risk areas
* Provided actionable recommendations for customer lifecycle management

### Revenue Intelligence

* Measured revenue contribution across categories and regions
* Identified high-performing product segments
* Highlighted growth opportunities through KPI analysis

### Executive Reporting

* Consolidated business metrics into an executive dashboard
* Enabled rapid decision-making through interactive reporting
* Connected analytics outputs to business strategy

---

## Technology Stack

### Programming

* Python
* Jupyter Notebook

### Data Analysis

* Pandas
* NumPy

### Data Visualization

* Matplotlib
* Seaborn
* Plotly

### Machine Learning

* Scikit-Learn

  * K-Means Clustering
  * PCA
  * StandardScaler
  * Silhouette Score
  * Davies-Bouldin Index

### Market Basket Analysis

* Mlxtend

  * Apriori
  * Association Rules

### Business Intelligence

* Power BI

### Version Control

* Git
* GitHub

---

## Skills Demonstrated

### Business Analytics

* KPI Design
* Executive Reporting
* Customer Analytics
* Retention Analysis

### Data Science

* Customer Segmentation
* Clustering
* Feature Engineering
* Data Profiling

### Visualization

* Power BI Dashboard Design
* Interactive Analytics
* Business Storytelling

### Data Engineering

* Data Cleaning
* Data Validation
* Pipeline Development

---

## Repository Structure

```
retail-growth-marketing-intelligence/
│
├── dashboard/
│   └── retail_growth_marketing_intelligence.pbix
│
├── data/
│   ├── raw/
│   └── processed/
│
├── docs/
│   └── data_dictionary.csv
│
├── images/
│   ├── executive_overview.png
│   ├── customer_intelligence.png
│   ├── product_portfolio.png
│   └── executive_strategy.png
│
├── notebook/
│   └── retail_growth_marketing_intelligence.ipynb
│
├── outputs/
│   ├── figures/
│   └── reports/
│
├── README.md
├── requirements.txt
└── LICENSE
```

## How to Run

```bash
git clone https://github.com/NIKHIL-01-HUB/retail-growth-marketing-intelligence.git
cd retail-growth-marketing-intelligence
pip install -r requirements.txt
jupyter notebook
```

Open:
notebook/retail-growth-marketing-intelligence.ipynb

Run all cells to reproduce:

* Data Cleaning
* Exploratory Data Analysis
* RFM Customer Segmentation
* Cohort Analysis
* KPI Generation

Power BI dashboard:
dashboard/retail_growth_marketing_intelligence.pbix

Open the .pbix file in Microsoft Power BI Desktop to explore the interactive dashboard

---

## Business Impact

This project demonstrates how retail transaction data can be transformed into a decision-support system capable of:

* Improving customer retention
* Supporting marketing strategy
* Identifying revenue opportunities
* Monitoring business performance
* Enabling executive decision-making

---

## Future Enhancements

* Predictive Customer Lifetime Value Modeling
* Churn Prediction Models
* Demand Forecasting
* Marketing Attribution Analysis
* Real-Time Dashboard Integration
* Automated Reporting Pipelines

---

## Author

**Name: Nikhil Ghodake 

**GitHub: https://github.com/NIKHIL-01-HUB

---
