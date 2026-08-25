# E-Commerce Customer Churn Analysis

Python • Tableau • Machine Learning • Customer Analytics

![Churn Rate](images/churn_rate.png)

## Project overview

This project analyzes customer behavior to understand churn risk in an e-commerce business. The work combines data
cleaning, exploratory analysis, a Tableau dashboard, and a classification model to identify customer characteristics
associated with churn.

## Business questions

- What proportion of customers are churning?
- Which behaviors and customer characteristics are associated with higher churn?
- How do complaints and tenure relate to churn?
- Can customer churn be predicted from behavioral and transactional attributes?
- How can the findings be communicated through an interactive dashboard?

## Dataset

- **5,630 customers**
- **20 source columns**
- Customer attributes include tenure, login device, payment method, satisfaction, complaints, order activity,
  days since last order, and cashback.

See [DATA_SOURCE.md](DATA_SOURCE.md) for attribution and license details.

## Key findings

- Overall churn rate: **16.8%**.
- Customers who made a complaint had a churn rate of **31.7%**, compared with
  **10.9%** among customers without a complaint.
- Average tenure was approximately **3.4** for churned customers versus
  **11.5** for retained customers.
- A refreshed Random Forest model achieved **97.5% test accuracy** and a
  **0.92 F1-score for the churn class**.
- In the refreshed model, tenure was the strongest predictive feature, followed by variables such as cashback,
  warehouse distance, complaints, and days since last order.

![Complaint Analysis](images/churn_by_complaint.png)

![Feature Importance](images/feature_importance.png)

## Tableau dashboard

The original Tableau packaged workbook is available in:

`tableau/Churn_Visualization.twbx`

For a recruiter-facing portfolio, publish the workbook to Tableau Public and replace this line with your public URL:

**Tableau Public:** `ADD_YOUR_TABLEAU_PUBLIC_LINK_HERE`

## Repository structure

```text
01_ecommerce_customer_churn/
├── README.md
├── DATA_SOURCE.md
├── requirements.txt
├── data/
│   ├── E-Commerce Churn Data.csv
│   └── new_churn_dataset.csv
├── images/
│   ├── churn_rate.png
│   ├── churn_by_complaint.png
│   └── feature_importance.png
├── notebooks/
│   └── ecommerce_churn_analysis.ipynb
└── tableau/
    └── Churn_Visualization.twbx
```

## Skills demonstrated

- Python / pandas
- Data cleaning and validation
- Exploratory data analysis
- Customer churn analysis
- Tableau dashboard development
- Random Forest classification
- Feature importance analysis
- Data visualization
- Business interpretation and storytelling

## Academic project context

This project originated as a team assignment in the Data Analytics for Business program at St. Clair College.
The original team included Jatin Saini, Asbin Ghimire, and Chetan Jivanbhai Yadav.

This repository is a portfolio refresh curated by Jatin Saini. The code structure, documentation, and presentation
have been reorganized for recruiter-facing use. Original team credit is retained, and student ID numbers have been removed.
