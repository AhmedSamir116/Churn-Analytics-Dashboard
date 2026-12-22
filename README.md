# Churn Analytics Overview Dashboard

An interactive Power BI dashboard that analyzes telecom customer churn: who is leaving, why they leave, and where retention efforts should focus.

![Dashboard Preview](<img width="907" height="513" alt="Dashboard" src="https://github.com/user-attachments/assets/3432d638-d2c8-49ce-a4a3-4dd004755b12" />
)

## Project Overview

Customer churn directly hurts revenue, and keeping an existing customer is usually cheaper than acquiring a new one. This dashboard gives a clear view of churn risk, retention, and the main drivers behind customers leaving, so the business can act on the biggest problems first.

**Business questions answered**
- How many customers have churned, and what is the overall churn rate?
- What are the main reasons and categories behind churn?
- Which customer groups (age, state, contract type) are most at risk?
- How does customer service contact relate to churn?

## Key Metrics

| Metric | Value |
|---|---|
| Total Customers | 6,687 |
| Churned Customers | 1,796 |
| Retained Customers | 4,891 |
| Total Charge | ~$7M |
| Avg Monthly Charge | ~$31 |
| **Churn Rate** | **26.9%** |

## Key Insights

- **Competitors are the biggest driver:** about 45% of churned customers left for a competitor, followed by Attitude (~16%), Dissatisfaction (~16%), and Price (~11%).
- **Top individual reasons:** Price too high (74), Product dissatisfaction (73), Network reliability (69), Long distance charges (61), and Service dissatisfaction (60).
- **Customer service calls are a strong warning sign:** churn rate rises from 9% with no calls to 88% at 3 calls and 100% at 4+ calls.
- **Age matters:** churn rate climbs noticeably after age 60.

> Note: the Top 10 reasons chart is intentionally limited to the 10 largest individual reasons. Competitor-related reasons are split across many small reason names, so the Category view (donut) shows the combined picture.

## Dashboard Features

- KPI cards for customers, churn, retention, revenue, and churn rate
- Churn rate by number of customer service calls
- Churned customers by churn category
- Top 10 churn reasons
- Churned customers and churn rate by age group (combo chart)
- Geographic view by state
- Slicers: Contract Type, State, Group

## Tools & Techniques

- **Power BI Desktop**: data modeling, DAX measures, visuals, and layout
- **DAX**: KPI and churn rate measures
- **Power Query**: data cleaning and transformation
- **Design**: custom theme, background, and icon set

## Repository Structure

```
├── README.md
├── churn_dashboard.pbix      # Power BI file
├── data/
│   └── churn_data.csv        # Dataset (or link below)
└── images/
    └── dashboard.png         # Dashboard screenshot
```

## How to Use

1. Download `Databel.pbix`.
2. Open it with **Power BI Desktop** (free from Microsoft).
3. If prompted, update the data source path to the dataset in the `data/` folder.
4. Use the slicers to filter by contract type, state, or group.

## Dataset

- **Source:** [add dataset name / link here]
- **Records:** 6,687 customers
- **Fields include:** customer demographics, contract type, monthly charges, customer service calls, churn status, churn category, and churn reason.

## Author

**Ahmed**
[LinkedIn](#) | [Email](#)
