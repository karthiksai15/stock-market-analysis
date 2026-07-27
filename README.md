# Stock Market Analysis

## Overview

This project analyzes stock market data from multiple companies to understand price movements, trading activity, and market trends. The project follows a complete data analysis workflow including data cleaning, feature engineering, exploratory data analysis, and data visualization using Python.

---

## Objectives

- Understand the structure of the stock market dataset.
- Clean and prepare the data for analysis.
- Create useful features from the existing data.
- Perform exploratory data analysis (EDA).
- Visualize important patterns and relationships.
- Build a project that can be extended for machine learning in the future.

---

## Dataset

The dataset contains daily stock prices of multiple companies from different sectors and industries.

It includes information such as:

- Date
- Company Name
- Ticker
- Sector
- Industry
- Open Price
- High Price
- Low Price
- Close Price
- Adjusted Close
- Trading Volume

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Structure

```
stock-market-analysis/
│
├── data/
│   ├── raw/
│   ├── cleaned/
│   └── processed/
│
├── notebooks/
│
├── images/
│
├── powerbi/
│
├── reports/
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

## Project Workflow

1. Dataset Understanding
2. Data Cleaning
3. Feature Engineering
4. Exploratory Data Analysis
5. Data Visualization
6. Project Summary

---

## Key Findings

- The dataset contains stock data from 120 companies.
- Companies belong to 9 sectors and 53 industries.
- Most stock prices are below 300, while only a few companies have very high prices.
- Trading volume is highly skewed because only a few companies have very large trading activity.
- Daily returns are centered around zero, showing that most daily price changes are relatively small.
- Moving averages follow the overall price trend closely.
- Most stocks have low volatility.
- Stock price features are strongly positively correlated.

---

## Future Improvements

- Build machine learning models for stock prediction.
- Develop an interactive Power BI dashboard.
- Perform time series forecasting.
- Create a web dashboard for visualization.

