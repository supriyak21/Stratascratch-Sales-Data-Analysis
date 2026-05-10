## Overview
This project analyzes 50 weeks of timestamped sales transaction data to identify trends, detect regime shifts in daily sales, and evaluate whether customer gender distribution contributed to observed changes.


## Objective
The project focuses on:
- Aggregating and visualizing daily sales trends
- Detecting sudden shifts in sales behavior
- Performing statistical significance testing using t-tests
- Exploring customer gender distribution before and after the shift
- Analyzing sales distribution across different dayparts


## Dataset
The dataset consists of 50 CSV files containing weekly sales transactions.

Each record includes:

| Column | Description |
|---|---|
| `sale_time` | Timestamp of the transaction |
| `purchaser_gender` | Gender of the customer (`male` / `female`) |


## Tools & Libraries
- Python
- Pandas
- NumPy
- SciPy
- Matplotlib


## Key Analysis Performed

### 1. Daily Sales Trend Analysis
- Combined all 50 weekly datasets into a single dataframe
- Converted timestamps into daily aggregates
- Visualized sales trends over time

### 2. Change Point Detection
- Identified a sudden shift in daily sales behavior through trend visualization
- Selected the approximate change date based on visible regime change

### 3. Statistical Significance Testing
- Split sales data into pre-change and post-change periods
- Conducted an independent two-sample t-test using SciPy
- Evaluated whether the shift in average daily sales was statistically significant

### 4. Gender-Based Analysis
- Compared male vs female customer proportions before and after the detected shift
- Used visualizations to assess whether demographic changes contributed to the sales increase

### 5. Daypart Sales Distribution
Sales were categorized into four dayparts:

| Daypart | Time Range |
|---|---|
| Night | 12 AM – 6 AM |
| Morning | 6 AM – 12 PM |
| Afternoon | 12 PM – 6 PM |
| Evening | 6 PM – 12 AM |

Calculated percentage contribution of total sales for each daypart across all 50 weeks.

## Key Insights
- A clear structural shift in daily sales volume was observed during the analysis period.
- Statistical testing confirmed the change was significant based on the calculated p-value.
- Gender distribution remained relatively stable, suggesting the sales increase was likely driven by overall transaction growth rather than demographic changes.
- Afternoon and evening periods contributed the highest percentage of sales.
