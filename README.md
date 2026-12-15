# Retail-End-to-End Data Preparation & Exploratory Analysis Project

This project looks at one year of sales data from an online gift retailer based in the UK. It cleans the data, checks its quality, and explains what the sales figures show about products, countries, and customers.

## The Business Question
Which products, countries, and customers bring in the most money, and what should the business do about it?

## Results at a Glance
- **Sales:** About £10.6 million before returns, and about £9.75 million after returns.
- **Orders:** 19,960 orders from 4,338 identified customers.
- **Busiest season:** September to November, about a third of the year's sales.
- **Biggest market:** The United Kingdom, about 85% of sales.
- **Typical order:** £303 and 15 products. Large orders pull the average up.
- **Returns:** About 8% of sales were reversed.

For the full findings and recommendations, see the notebook, Section 9.

## Project Contents

| File or folder | What it holds |
| :--- | :--- |
| `Retail_sales_Analysis.ipynb` | The full analysis, step by step, with comments. |
| `Data/Raw_Dataset/` | The original data file. Download it from the link below. |
| `Data/Processed_Dataset/` | Cleaned data, saved as compressed files. |
| `Reports/` | One Excel workbook with the summary tables. |
| `Reports/Figures/` | Charts used in the analysis. |

## Data Source
The data is the Online Retail dataset from the UCI Machine Learning Repository:
https://archive.ics.uci.edu/dataset/352/online+retail

Download the Excel file and place it at `Data/Raw_Dataset/Online Retail.xlsx`.

## How to Run the Project

1. Install Python and the libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `openpyxl`.
2. Download the dataset and place it in the folder shown above.
3. Open the notebook in Jupyter.
4. Choose **Kernel → Restart & Run All**.

The notebook finds its folders automatically, so it works on any computer as long as the folder structure is kept.

## What the Notebook Covers
1. Loading and checking the data.
2. Finding and fixing data-quality issues.
3. Cleaning the data, and keeping returns separate from sales.
4. Exploring sales over time, products, countries, and customers.
5. Scoring customers with RFM (recency, frequency, value).
6. Exporting clean data and a summary workbook.

## Key Decisions
- The raw data is never changed. All cleaning happens on a copy.
- Returns and cancellations are kept, not deleted, so their effect can be measured.
- Postage, bank fees, and adjustments are shown separately from products.
- Rankings use net figures (after returns) wherever possible.

## Limitations
- The data covers about one year.
- About a quarter of sales have no customer ID.
- The data shows what happened, not why.

## Author
Naiya Khalid. Built as a portfolio project in data analysis and Python.

## Repository Structure
```text
Retail-data-preparation-analysis-project/
│
├── Data/
│   ├── Raw_Dataset/
│   └── Processed_Dataset/
│
├── Reports/
│   ├── Business_Analysis_Report.xlsx
│   └── Figures/
│
├── Notebook/
│
└── README.md
```
