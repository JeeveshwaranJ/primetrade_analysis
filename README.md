# Trader Performance vs Market Sentiment Analysis

## Overview

This project analyzes the relationship between Bitcoin market sentiment
(Fear/Greed) and trader behavior/performance on Hyperliquid.

The objective is to identify patterns in trader profitability, leverage
behavior, trade frequency, and directional bias under different market
sentiment conditions.

This analysis aims to generate actionable trading insights based on
behavioral and sentiment-driven market conditions.

------------------------------------------------------------------------

## Dataset Information

### 1. Bitcoin Market Sentiment Dataset

Contains:

-   Date
-   Classification (Fear / Greed)

Purpose: Used to identify market sentiment for each trading day.

------------------------------------------------------------------------

### 2. Historical Trader Data (Hyperliquid)

Contains:

-   Account
-   Coin
-   Execution Price
-   Size Tokens
-   Size USD
-   Side
-   Start Position
-   Closed PnL
-   Fee
-   Timestamp

Purpose: Used to analyze trader performance and trading behavior.

------------------------------------------------------------------------

## Methodology

### Part A --- Data Preparation

-   Loaded datasets
-   Checked missing values and duplicates
-   Converted timestamps into daily format
-   Merged datasets by date

Created metrics:

-   Daily PnL
-   Win rate
-   Average trade size
-   Leverage proxy
-   Trade frequency
-   Long/Short ratio

------------------------------------------------------------------------

### Part B --- Analysis

Analyzed:

-   PnL under Fear vs Greed
-   Win rate differences
-   Trading frequency
-   Leverage behavior
-   Long/Short bias

Segments:

-   High vs Low leverage
-   Frequent vs Infrequent
-   Consistent vs Inconsistent

------------------------------------------------------------------------

### Part C --- Strategy Recommendations

Generated actionable trading rules based on findings.

------------------------------------------------------------------------

## Key Insights

1.  Trader profitability varies significantly between Fear and Greed
    periods.
2.  Leverage usage increases during Greed periods.
3.  Frequent traders perform better in Greed but worse in Fear.

------------------------------------------------------------------------

## Strategy Recommendations

### Strategy 1 --- Reduce Risk During Fear

-   Lower leverage
-   Reduce position size
-   Avoid overtrading

### Strategy 2 --- Momentum Trading During Greed

-   Follow trend continuation
-   Increase frequency selectively
-   Use controlled leverage

------------------------------------------------------------------------

## Bonus Model

Random Forest classifier to predict profitable vs loss-making trades.

Features:

-   Leverage proxy
-   Trade size

------------------------------------------------------------------------

## How to Run

Install:

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Run:

``` bash
jupyter notebook
```

Open:

`analysis.ipynb`

Run all cells.

------------------------------------------------------------------------

## Conclusion

Market sentiment directly impacts trader behavior, profitability, and
risk-taking.

Understanding sentiment improves decision-making and risk management.
