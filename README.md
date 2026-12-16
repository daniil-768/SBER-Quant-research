# SBER Quantitative Research

## Project Overview

This project is an independent high school quantitative finance research project focused on the historical performance and risk characteristics of Sberbank (MOEX: SBER).

The research applies mathematical, statistical, and computational methods to investigate financial market behavior using historical market data.

## Research Objectives

- Analyze historical stock price movements.
- Evaluate historical returns and volatility.
- Investigate downside risk and maximum drawdowns.
- Measure risk-adjusted performance.
- Examine the statistical distribution of daily returns.
- Identify changes in market behavior over time.
- Compare stock performance against a market benchmark.
- Evaluate simple quantitative investment strategies.

## Dataset

- **Asset:** Sberbank ordinary shares
- **Ticker:** SBER
- **Exchange:** Moscow Exchange (MOEX)
- **Data source:** MOEX ISS API
- **Requested period:** January 1, 2022 – November 17, 2026
- **Frequency:** Daily
- **Currency:** RUB

## Research Methodology

The research is divided into several stages:

1. Data collection and preprocessing.
2. Exploratory data analysis.
3. Return and risk measurement.
4. Statistical analysis.
5. Risk-adjusted performance evaluation.
6. Benchmark comparison.
7. Market regime analysis.
8. Quantitative strategy backtesting.
9. Interpretation and discussion of results.

## Key Financial Metrics

- Daily and logarithmic returns
- Cumulative return
- Annualized return
- Annualized volatility
- Maximum drawdown
- Sharpe ratio
- Sortino ratio
- Calmar ratio
- Value at Risk (VaR)
- Conditional Value at Risk (CVaR)
- Beta and correlation
- Skewness and excess kurtosis

## Technologies

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- SciPy
- Requests
- APIMOEX

## Project Status

In development.

## Limitations

Historical performance does not guarantee future results. Price-based returns may exclude dividends and other corporate actions. Backtesting results may be affected by transaction costs, liquidity constraints, and market disruptions.

## Disclaimer

This project is intended exclusively for educational and academic research purposes. It does not constitute investment advice.

## Notebook workflow

Run notebooks 01 to 03 in order using the same Jupyter kernel. Each step uses variables created by the previous step. Restarting the kernel clears those variables.

| Notebook | Contents |
| --- | --- |
| 01_data_collection | Imports, MOEX candles, cleaning and date sorting |
| 02_return_analysis | Daily and cumulative price returns, closing price chart |
| 03_risk_analysis | Annualized volatility, drawdown chart and summary |
| 04_statistical_analysis | Planned |
| 05_benchmark_analysis | Planned |
| 06_rolling_analysis | Planned |
| 07_volume_analysis | Planned |
| 08_strategy_backtesting | Planned |

The [preliminary report](reports/research_report.pdf) and [figures](figures/) reflect saved notebook outputs. Running the notebooks does not refresh these files or save datasets to disk.

