# International Debt Statistics Analysis

## Project Overview
This project analyzes international debt data collected by The World Bank to evaluate financial metrics across developing countries. The analysis answers core macroeconomic questions regarding debt volumes, regional distributions, and repayment characteristics.

*Credit: This project was originally hosted as a guided analytics project on [DataCamp](https://projects.datacamp.com/projects/1906).*

## Core Questions Answered
*   What is the total number of distinct countries present in the database?
*   Which country holds the highest absolute amount of debt?
*   Which country has the lowest recorded amount of principal repayments?

## The Data Source
The dataset consists of international debt metrics compiled by The World Bank, including:
*   **Country Name & Code**: Categorical identifiers for emerging and developing economies.
*   **Indicator Code & Name**: Standardized designations tracking specific financial instruments (e.g., long-term external debt, principal repayments, interest metrics).
*   **Debt (USD)**: The exact monetary valuation of the outstanding financial liabilities.

## Methodology & Technical Tools
*   **Environment**: Jupyter Notebook (`notebook.ipynb`)
*   **Core Concepts**: Data aggregation (`SUM`, `AVG`), structural deduplication (`DISTINCT`), sorting, ranking, and categorical grouping.

## Strategic Insights
*   **Debt Concentration**: A minute cluster of developing economies accounts for a massive percentage of global outstanding debt liabilities.
*   **Risk Indicators**: Isolating countries with low repayment ratios relative to total outstanding debt highlights systemic regional liquidity vulnerabilities.
