# Bitcoin Market Sentiment vs Trader Performance Analysis

## Overview

This project investigates the relationship between Bitcoin market sentiment and trader performance using Hyperliquid trading data combined with the Bitcoin Fear & Greed Index.

The objective is to understand how market sentiment influences profitability, trading behavior, position sizing, and overall trader performance.

---

## Dataset

### Hyperliquid Historical Trader Data

Contains trade-level information including:

* Account
* Coin
* Execution Price
* Size USD
* Direction
* Closed PnL
* Fee
* Timestamp

### Bitcoin Fear & Greed Index

Contains:

* Date
* Sentiment Classification
* Fear & Greed Score

---

## Methodology

1. Cleaned and standardized both datasets.
2. Merged trader activity with daily sentiment data.
3. Engineered performance metrics including:

   * Win rate
   * Return percentage
   * Trade size categories
4. Performed exploratory analysis across sentiment regimes.
5. Analyzed trader behavior and profitability patterns.
6. Built a Random Forest classifier to predict trade profitability.

---

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```

Open:

```text
Bitcoin_Sentiment_Analysis.ipynb
```

and run all cells.

---

## Project Structure

```text
Bitcoin_Sentiment_Analysis.ipynb
Readme.md
charts/
summary.md
data/
merged_cleaned.csv
requirements.txt
```
