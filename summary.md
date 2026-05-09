# Trader Performance vs Market Sentiment --- Summary Report

## Methodology

The objective of this analysis was to study the relationship between
Bitcoin market sentiment (Fear/Greed Index) and trader behavior on
Hyperliquid.

Two datasets were used:

1.  Bitcoin market sentiment dataset (Fear/Greed classification)
2.  Historical trader execution dataset

The workflow included:

### Data Cleaning

-   Removed duplicate records
-   Checked missing values
-   Standardized timestamp formats
-   Converted timestamps into daily-level granularity

### Data Alignment

Both datasets were aligned using trade dates to associate each trading
day with the corresponding market sentiment classification.

### Feature Engineering

The following key metrics were created:

-   Daily Profit and Loss (PnL)
-   Trade win/loss indicator
-   Win rate per trader
-   Average trade size (USD)
-   Trade frequency
-   Long/Short trade ratio
-   Leverage proxy (estimated using position size and starting position)

### Analysis Performed

The analysis focused on:

-   Comparing trader profitability across Fear and Greed periods
-   Measuring changes in leverage usage
-   Evaluating trade frequency behavior
-   Studying long/short directional bias
-   Segmenting traders into behavioral groups

Trader segments included:

-   High leverage vs low leverage
-   Frequent vs infrequent traders
-   Consistent vs inconsistent traders

Additionally, a basic machine learning model (Random Forest) was
implemented to predict profitable trades using behavioral features.

------------------------------------------------------------------------

## Key Insights

### 1. Profitability differs by market sentiment

Trader profitability showed noticeable variation between Fear and Greed
periods.

Greed periods generally produced stronger average PnL, suggesting better
momentum conditions and stronger trend continuation.

Fear periods showed weaker profitability and higher uncertainty.

------------------------------------------------------------------------

### 2. Risk-taking increases during Greed periods

Leverage proxy values were higher during Greed periods.

This indicates increased trader confidence and willingness to take
larger risks during bullish sentiment.

Higher leverage exposure can amplify returns but also increases
liquidation risk.

------------------------------------------------------------------------

### 3. Trade frequency changes with sentiment

Trading activity increased during Greed periods.

Frequent traders benefited more during positive sentiment conditions but
showed weaker performance during Fear periods.

This suggests that aggressive participation performs better in
momentum-driven markets than uncertain markets.

------------------------------------------------------------------------

## Strategy Recommendations

### Strategy 1 --- Risk Compression During Fear

Rule:

-   Reduce leverage exposure
-   Lower trade size
-   Avoid excessive trade frequency

Reason:

Fear periods showed weaker profitability and increased uncertainty.

Lower risk exposure helps preserve capital.

------------------------------------------------------------------------

### Strategy 2 --- Momentum Participation During Greed

Rule:

-   Increase trade participation selectively
-   Use trend-following setups
-   Increase leverage moderately

Reason:

Greed periods showed stronger profitability and increased market
momentum.

Traders can capitalize on stronger continuation setups while controlling
risk.

------------------------------------------------------------------------

## Conclusion

Market sentiment has a measurable impact on trader behavior and
performance.

Fear periods are associated with defensive behavior and weaker
profitability, while Greed periods encourage aggressive participation
and stronger returns.

Incorporating sentiment-based risk management can improve trading
efficiency and capital preservation.
