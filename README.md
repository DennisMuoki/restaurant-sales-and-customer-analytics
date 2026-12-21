# Restaurant Sales and Customer Analytics

[![Portfolio Project](https://img.shields.io/badge/Portfolio-Data%20Analytics-17365D?style=for-the-badge)](https://github.com/DennisMuoki)
[![Python](https://img.shields.io/badge/Python-Data%20Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Preparation-150458?style=for-the-badge)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Charts-4C72B0?style=for-the-badge)](https://seaborn.pydata.org/)

An end-to-end restaurant tipping analysis using Python, Pandas, Matplotlib, and Seaborn. The project moves from raw transaction records to data-quality checks, calculated metrics, exploratory analysis, and visual communication.

> **Scope:** This repository is based only on the published source article. The article documents a Python/Jupyter Notebook workflow with five visualizations. It does not publish an Excel PivotTable workbook or a Power BI dashboard. The included Excel file is a documentation companion, not the original notebook or source dataset.

## Table of contents

- [Project overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Data cleaning](#data-cleaning)
- [Analysis](#analysis)
- [Pivot Tables](#pivot-tables)
- [Dashboard](#dashboard)
- [Key insights](#key-insights)
- [Recommendations](#recommendations)
- [Tools used](#tools-used)
- [Repository contents](#repository-contents)
- [Conclusion](#conclusion)
- [Source documentation](#source-documentation)

## Project overview

The project analyzes a restaurant tipping dataset as part of Dennis Muoki’s Datafrik data analytics learning journey. It uses Python in a Jupyter Notebook to examine restaurant transactions, customer spending, tipping behavior, dining patterns, and relationships among customer characteristics.

The workflow covers dataset importation, inspection, cleaning, calculated fields, grouped analysis, and visualizations. The source dataset contained 244 initial transaction records and seven columns.

## Objectives

- Understand restaurant revenue and customer spending patterns.
- Identify the busiest days based on transaction frequency.
- Compare lunch and dinner activity.
- Analyze customer tipping behavior.
- Investigate relationships between bill amounts, tips, and party sizes.
- Explore tipping patterns across customer categories.
- Communicate findings through clear statistical visualizations.

## Dataset

The restaurant tipping dataset was loaded from a CSV file hosted in the `DennisMuoki/Restaurant_Tipping_Analysis` GitHub repository. The initial data contained 244 rows and seven columns.

| Original field | Description |
|---|---|
| `total_bill` | Total bill amount for a restaurant transaction |
| `tip` | Tip amount |
| `sex` | Gender category recorded in the dataset |
| `smoker` | Smoker or non-smoker category |
| `day` | Day of the week |
| `time` | Lunch or dinner |
| `size` | Number of people in the dining party |

For clarity, the documented process renamed `sex` to `gender` and `size` to `party_size`.

## Data cleaning

The published Python workflow used Pandas to inspect, validate, and prepare the data.

1. Import the CSV into a Pandas DataFrame.
2. Inspect the first and last records with `head()` and `tail()`.
3. Check the dataset dimensions with `shape`.
4. Review column names with `columns`.
5. Rename `sex` to `gender` and `size` to `party_size`.
6. Inspect data types with `dtypes` and `info()`.
7. Convert `total_bill` to floating-point format.
8. Check for missing values with `isnull().sum()`.
9. Check for duplicate records with `duplicated().sum()`.
10. Remove the one duplicate row with `drop_duplicates()`.
11. Create `tip_percentage` using `(tip / total_bill) × 100`.
12. Export the prepared dataset to CSV with `to_csv()`.

The quality checks found zero missing values across the seven columns. One duplicate record was identified and removed. The final dataset contained 243 records.

### Preparation screenshots

![Restaurant analytics project overview](Images/01-project-overview.png)

![Python library setup](Images/02-library-setup.png)

![Dataset preview](Images/03-dataset-preview.png)

![Column renaming](Images/04-column-renaming.png)

![Data types](Images/05-data-types.png)

![Dataset information](Images/06-dataset-info.png)

![Descriptive statistics](Images/07-descriptive-statistics.png)

![Missing-value check](Images/08-missing-values.png)

![Duplicate-record check](Images/09-duplicate-record.png)

## Analysis

### Descriptive statistics

The documented summary statistics reported an average total bill of approximately **$19.79**, an average tip of approximately **$3.00**, and an average party size of approximately **2.57 people**.

The highest recorded bill was **$50.81**. The highest recorded tip was **$10.00**, and the smallest recorded bill was **$3.07**.

### Tipping behavior

The average tip across the 243 cleaned records was approximately **$3.00**. The highest tip was **$10.00**, and the lowest tip was **$1.00**.

Sunday recorded the highest average tip amount.

The calculated `tip_percentage` field had an overall average of approximately **16.08%**.

### Day-level comparison

The average tip percentage results were:

| Day | Average tip percentage |
|---|---:|
| Friday | 16.99% |
| Sunday | 16.69% |
| Thursday | 16.14% |
| Saturday | 15.32% |

Friday had the highest average tip percentage. Sunday had the highest average tip amount. These are different metrics and produce different comparisons.

### Lunch and dinner

Dinner transactions had an average tip of approximately **$3.10**, compared with approximately **$2.74** for lunch. The article presents this as an average tip comparison, not a comparison of total restaurant revenue.

### Party size

The documented average tip percentages by party size were:

| Party size | Average tip percentage |
|---:|---:|
| 1 | 21.73% |
| 2 | 16.58% |
| 3 | 15.22% |
| 4 | 14.59% |
| 5 | 14.15% |
| 6 | 15.62% |

Single-person dining parties recorded the highest average tip percentage. The results generally declined as party size increased from one to five, then increased for parties of six.

### Customer categories

The source reports that smokers had a slightly higher average tip amount and percentage than non-smokers. Male customers recorded higher average bills and tip amounts, while female customers recorded a higher average tip percentage.

### Relationship between bill and tip

The scatterplot showed a positive relationship between total bill and tip amount. Higher restaurant bills generally tended to be associated with higher tip amounts. The article also states that this relationship does not mean every higher bill produces a proportionally higher tip.

### Visualization screenshots

![Tip percentage calculation](Images/10-tip-percentage.png)

![Average tip by day](Images/11-average-tip-by-day.png)

![Average tip percentage by day](Images/12-average-tip-percentage-by-day.png)

![Average tip percentage by party size](Images/13-tip-percentage-by-party-size.png)

![Transaction frequency by day and time](Images/14-transaction-frequency.png)

![Tip percentage distribution](Images/15-tip-distribution.png)

![Bill and tip relationship](Images/16-bill-tip-relationship.png)

![Correlation heatmap](Images/17-correlation-heatmap.png)

## Pivot Tables

The source article documents Pandas `groupby()` and aggregation operations rather than Excel PivotTables. The main grouped analyses were:

- Average tip by day.
- Average tip percentage by day.
- Average tip by dining period.
- Average tip percentage by party size.
- Comparisons across smoker and gender categories.

This repository does not label those Pandas groupings as Excel PivotTables. The Excel companion records the documented grouped analyses and results for portfolio reference.

## Dashboard

The source project does not publish an Excel or Power BI dashboard. It uses five Python visualizations created with Seaborn and Matplotlib:

1. Average tip percentage by day — barplot.
2. Restaurant transaction frequency by day and time — countplot.
3. Distribution of tip percentage — histogram with KDE.
4. Relationship between total bill and tip — scatterplot colored by dining time.
5. Correlation heatmap for `total_bill`, `tip`, `party_size`, and `tip_percentage`.

The visualizations were designed to communicate comparisons, distributions, and relationships. The countplot measures dataset transaction frequency and is not presented as a verified count of unique customers.

## Key insights

- The dataset began with 244 records and finished with 243 after one duplicate was removed.
- No missing values were found across the seven original columns.
- The average tip was approximately $3.00.
- The average tip percentage was approximately 16.08%.
- Sunday had the highest average tip amount.
- Friday had the highest average tip percentage at approximately 16.99%.
- Dinner had a higher average tip amount than lunch.
- Single-person parties had the highest average tip percentage at approximately 21.73%.
- Male customers recorded higher average bills and tip amounts, while female customers recorded a higher average tip percentage.
- The scatterplot showed a positive relationship between total bill and tip amount.
- The correlation heatmap compared relationships among total bill, tip, party size, and tip percentage.

## Recommendations

The article’s analysis supports these portfolio-level business considerations:

- Compare tip amount and tip percentage separately because they answer different questions.
- Review service patterns across lunch and dinner when assessing customer behavior.
- Monitor party-size patterns because average tip percentages differed across group sizes.
- Use both numerical summaries and visualizations to communicate customer behavior.
- Treat the transaction-frequency chart as record counts rather than verified unique-customer counts.
- Use correlation to describe linear relationships without treating it as proof of causation.

## Tools used

| Tool | Role |
|---|---|
| Python | Analysis environment |
| Pandas | Data import, inspection, cleaning, transformation, grouping, and export |
| Matplotlib | Plot foundation, labels, titles, and formatting |
| Seaborn | Statistical visualizations |
| Jupyter Notebook | Documented project workflow |

## Repository contents

```text
.
├── ATTRIBUTION.md
├── Images/
│   ├── 01-project-overview.png
│   ├── 02-library-setup.png
│   ├── 03-dataset-preview.png
│   ├── 04-column-renaming.png
│   ├── 05-data-types.png
│   ├── 06-dataset-info.png
│   ├── 07-descriptive-statistics.png
│   ├── 08-missing-values.png
│   ├── 09-duplicate-record.png
│   ├── 10-tip-percentage.png
│   ├── 11-average-tip-by-day.png
│   ├── 12-average-tip-percentage-by-day.png
│   ├── 13-tip-percentage-by-party-size.png
│   ├── 14-transaction-frequency.png
│   ├── 15-tip-distribution.png
│   ├── 16-bill-tip-relationship.png
│   └── 17-correlation-heatmap.png
├── Restaurant_Sales_and_Customer_Analytics.xlsx
└── README.md
```

## Conclusion

This project demonstrates a complete Python analytics workflow. Pandas supported importation, data quality checks, cleaning, calculated fields, and grouped analysis. Matplotlib and Seaborn converted those results into visualizations covering tipping behavior, transaction frequency, distributions, and relationships.

The analysis shows that restaurant data can support different conclusions depending on the metric selected. Sunday led by average tip amount, while Friday led by average tip percentage. Dinner had the higher average tip, and single-person parties had the highest average tip percentage.

## Source documentation

- [From Raw Data to Business Insights: A Practical Guide to Data Analysis and Visualization with Python](https://medium.com/@infolinkmuoki/from-raw-data-to-business-insights-a-practical-guide-to-data-analysis-and-visualization-with-2c304303ba63)
- [Original restaurant tipping dataset repository](https://github.com/DennisMuoki/Restaurant_Tipping_Analysis)
- [Image attribution and provenance](ATTRIBUTION.md)
