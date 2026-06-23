# E-Commerce Analysis

Exploratory data analysis of the [UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail), a real transaction log from a UK-based online store with 500,000+ rows. The goal is to clean a messy, realistic dataset and derive a basic business metric: revenue by country.

This project is based on the ["E-Commerce Analysis" project on roadmap.sh](https://roadmap.sh/projects/ecommerce-data-analysis).

## Overview

Raw e-commerce transaction data is rarely analysis-ready — it contains nulls, returns (negative quantities), and free items (zero price) that need to be handled before any meaningful metrics can be computed. This notebook works through that cleanup process and then answers a simple business question: **which countries generate the most revenue?**

## What's inside

- `Ecommerce_Analysis.ipynb` — the full analysis notebook

## Approach

1. **Load the data** — sample 10% of rows from the full dataset to keep things manageable.
2. **Clean it up**:
   - Remove rows with null values
   - Fix data types
   - Filter out returns (negative `Quantity`)
   - Filter out free items (`UnitPrice` of 0)
   - Convert `InvoiceDate` to a proper datetime object
3. **Engineer a metric** — create a `Revenue` column as `Quantity × UnitPrice`.
4. **Analyze** — find the top 10 countries by total revenue.
5. **Visualize** — plot the result.

## Dataset

The data comes from the UCI Online Retail Dataset, available via the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail) or [Kaggle](https://www.kaggle.com/datasets/carrie1/ecommerce-data). It is not included in this repo — download it separately and place it in the project directory before running the notebook.

## Tech stack

- Python
- Pandas
- Matplotlib / Seaborn
- Jupyter Notebook

## Getting started

```bash
git clone https://github.com/jasminelem/ecommerce-analysis.git
cd ecommerce-analysis
pip install pandas matplotlib seaborn jupyter
jupyter notebook Ecommerce_Analysis.ipynb
```

You'll also need to download the dataset (see [Dataset](#dataset) above) and update the file path in the notebook to point to it.

## Key takeaways

Real transaction data needs careful handling before it's useful — negative quantities and zero prices aren't errors to delete outright, they're returns and promotions that need to be understood and filtered deliberately. This project is a practical exercise in that kind of judgment, alongside basic revenue aggregation and visualization.
