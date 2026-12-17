# Retail Sales Analysis: Data Cleaning and Exploration (Python)

This project looks at one year of sales from an online gift shop based in the UK. It cleans the data, checks its quality, and explains what the sales show about products, countries and customers.

## The business question

Which products, countries and customers bring in the most money, and what should the business do about it?

## Results at a glance

- **Sales:** £10.64 million before returns. About £9.75 million after returns and cancellations.
- **Orders:** 19,960 orders from 4,338 identified customers.
- **Busiest season:** September to November, about 35% of the year's sales. November was the busiest month.
- **Biggest market:** the United Kingdom, about 85% of gross sales.
- **Typical order:** about £303 and 15 products. A small number of very large orders pull the average up to £533.
- **Returns:** about 8.4% of gross sales were reversed.
- **Customers:** the top group of loyal customers (18% of identified customers) brings in about 61% of revenue.
- **Products:** 60 physical products were bought only once during the year.

For the full findings and recommendations, see Section 10 of the notebook.

## Project contents

| File or folder | What it holds |
|---|---|
| Notebooks/Retail_sales_Analysis.ipynb | The full analysis, step by step, with comments. |
| Data/Raw_Dataset/ | Where the original Excel file goes (see Data source below). |
| Data/Processed_Dataset/ | Cleaned data, saved as compressed files. |
| Reports/Business_Analysis_Report.xlsx | One Excel workbook with the summary tables. |
| Reports/Figures/ | The charts used in the analysis. |

## Data source

The data is the **Online Retail** dataset from the UCI Machine Learning Repository:
https://archive.ics.uci.edu/dataset/352/online+retail

Download the Excel file and save it as:
Data/Raw_Dataset/Online Retail.xlsx

## How to run the project

1. Install Python and these libraries: pandas, numpy, matplotlib, seaborn and openpyxl.
2. Download the dataset and place it in the folder shown above.
3. Open the notebook in Jupyter.
4. Choose **Kernel → Restart & Run All**.

The notebook finds its folders by itself, as long as the folder structure stays the same and the notebook is inside the Notebooks folder.

## What the notebook covers

1. Loading the data and checking it.
2. Finding and fixing data-quality problems.
3. Cleaning the data, and keeping returns and cancellations separate from sales.
4. Looking at sales over time, products, countries and customers.
5. Grouping customers with RFM scores (how recently, how often and how much they buy).
6. Saving the clean data and a summary Excel workbook.

## Key decisions

- The raw data is never changed. All cleaning happens on a copy.
- Returns and cancellations are kept, not deleted, so their effect can be measured.
- Postage, bank fees and adjustments are shown separately from products.
- Rankings use net figures (after returns) wherever possible.

## Limitations

- The data covers only about one year.
- About a quarter (24.9%) of transaction lines have no customer ID, so the customer findings cover identified customers only.
- The data shows what happened, not why it happened.

## Files not included in this repository

The notebook also saves two large uncompressed CSV files. They are not uploaded here because they are too large. The compressed versions (.csv.gz) hold the same data and can be read directly with pandas.

## Author

Naiya Khalid. Built as a portfolio project in data analysis and Python.
