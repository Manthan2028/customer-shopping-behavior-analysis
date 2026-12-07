# Customer Shopping Behavior Analysis

An end-to-end data analytics project exploring customer shopping behaviour using Python, MySQL and Power BI.

## Project Overview

This project analyses customer shopping data to understand customer demographics, purchasing patterns, product preferences, discount usage and subscription behaviour.

The objective is to derive meaningful insights from the available data and present them through SQL analysis and an interactive Power BI dashboard.

## Business Problem

A retail company wants to understand how customer demographics, product categories, discounts, subscription status and purchasing habits relate to shopping behaviour.

The goal is to use these insights to improve customer engagement, customer satisfaction and marketing and product strategies.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, preparation and exploratory analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| MySQL | Data storage and querying |
| SQL | Business analysis and data extraction |
| SQLAlchemy | Connecting Python with MySQL |
| PyMySQL | MySQL database driver |
| Power BI | Interactive dashboard development |

## Project Workflow

1. **Data Loading and Inspection:** Loaded the CSV dataset into Python and examined its structure, data types and statistical summaries.
2. **Data Cleaning and Preparation:** Handled missing values, checked duplicates, standardised column names, removed a redundant column and created additional analytical features.
3. **Exploratory Data Analysis:** Analysed customer age, purchase amounts, review ratings, product categories and subscription status.
4. **SQL Analysis:** Imported the prepared dataset into MySQL and answered business questions using SQL queries.
5. **Dashboard Development:** Created an interactive Power BI dashboard with KPI cards, charts and slicers.

## Dataset Overview

- Total records: 3,900
- Original columns: 18
- Unique customer IDs: 3,900
- Missing values: 37 in the Review Rating column
- Duplicate records: None found

**Important:** Each record represents one customer. Therefore, the analysis is performed at the customer-record level, not on a verified transaction-level dataset.

## Data Cleaning and Feature Engineering

The following operations were performed using Python and Pandas:

- Handled 37 missing review ratings using category-wise median imputation.
- Checked for duplicate records.
- Identified identical values in `discount_applied` and `promo_code_used` and removed the redundant column.
- Standardised column names using lowercase and underscores.
- Created an `age_group` feature using quantile-based grouping.
- Standardised purchase frequency categories and mapped them to approximate day intervals.
- Exported the cleaned DataFrame to MySQL using SQLAlchemy and PyMySQL.

## Exploratory Data Analysis

Five analyses were performed:

1. Customer Age Distribution
2. Purchase Amount Distribution
3. Review Rating Distribution
4. Purchase Amount by Product Category
5. Purchase Amount by Subscription Status

## SQL Analysis

Ten business questions were investigated using SQL.

1. Compare total recorded purchase amount by gender.
2. Identify customers who used discounts but spent more than the average purchase amount.
3. Find the five products with the highest average review ratings.
4. Compare average purchase amounts by shipping type.
5. Compare average and total recorded purchase amounts between subscribers and non-subscribers.
6. Identify products with the highest discount application percentages.
7. Segment customers into New, Returning and Loyal categories.
8. Find the top three products within each category.
9. Examine the relationship between repeat-purchase behaviour and subscription status.
10. Analyse recorded purchase amount contribution by age group.

SQL concepts used include:
- Aggregate functions
- GROUP BY and ORDER BY
- Conditional aggregation using CASE
- Subqueries
- Common Table Expressions (CTEs)
- Window functions, including ROW_NUMBER()

## Power BI Dashboard

The interactive dashboard includes three KPI cards:

- Total Customers
- Average Purchase Amount
- Average Review Rating

It also contains five visualisations and four interactive slicers:

- Subscription Status
- Gender
- Category
- Shipping Type

### Dashboard Preview

![Customer Behavior Dashboard](powerbi/customer_behavior_dashboard_preview.png)

## Key Findings

- The average purchase amount across all customer records is approximately **59.76**.
- The average customer review rating is **3.75**.
- Footwear has the highest average purchase amount among the four product categories at **60.26**.
- Outerwear has the lowest average purchase amount at **57.17**.
- Subscribers and non-subscribers show similar average purchase amounts: **59.49** and **59.87**, respectively.
- Spending patterns are relatively similar across the analysed customer groups.

These findings are descriptive and do not establish causal relationships.

## Repository Structure

```text
customer-shopping-behavior-analysis/
│
├── notebooks/
│   └── customer_shopping_behavior_analysis_jupyter.ipynb
│
├── powerbi/
│   ├── customer_behavior_dashboard.pbix
│   └── customer_behavior_dashboard_preview.png
│
├── ppt/
│   └── Customer_Shopping_Behaviour_Analysis_ppt.pdf
│
├── report/
│   └── customer_shopping_behavior_analysis_report.pdf
│
├── sql/
│   └── customer_behavior_analysis.sql
│
├── .gitignore
├── LICENSE
├── LICENSE-DOCUMENTATION
├── README.md
└── requirements.txt
```

## Limitations

- The dataset contains one record per customer rather than complete transaction-level purchase history.
- Missing review ratings were handled using median imputation, which may affect the rating distribution.
- Purchase frequency was converted into approximate day intervals rather than actual observed purchase intervals.
- The analysis is primarily descriptive and does not establish causal relationships.
- Findings are limited to the available dataset.

## Dataset

The dataset used in this project was obtained from the original project repository by Amlan Mohanty.

**Dataset:** customer_shopping_behavior.csv

**Original Dataset Source:** [Customer Shopping Behavior Dataset](https://github.com/amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI)

The dataset contains 3,900 customer records and 18 original columns.

The dataset is referenced from its original source and is not duplicated in this repository.

## Acknowledgements

This project was developed with reference to the tutorial by Amlan Mohanty.

- **YouTube Tutorial:** [Complete Data Analytics Portfolio Project](https://youtu.be/5PrZvPeUw60)

The tutorial served as a learning reference. This project includes independent adaptations.

## License

This repository uses different licences for different types of original work:

- **Source Code:** Licensed under the [MIT License](LICENSE).
- **Documentation and Creative Materials:** Licensed under [CC BY 4.0](LICENSE-DOCUMENTATION).

You are free to use, modify and redistribute the covered materials, subject to the conditions of their respective licences.

Third-party materials and datasets are excluded from these licences unless explicitly stated. Please refer to their original sources for applicable usage rights.

## Author

**Manthan Shinde**  
Computer Engineering Student

[GitHub Profile](https://github.com/Manthan2028)
