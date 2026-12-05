# Equity Risk Analysis: Crompton Greaves vs Havells India

A short equity analysis of two Indian consumer electricals companies: risk and return measures from daily prices, a fundamentals comparison, and weekly investment notes. Coursework, 2025.

## What's in the repo

| File | Contents |
|---|---|
| `havells data.csv`, `Nifty 100 Historical Data (2).csv` | Daily closing prices for Havells and the Nifty 100 index |
| `calculations havells crompton.xlsx` | Daily returns, beta, Jensen's alpha, Sharpe ratio and standard deviation for both stocks |
| `Company 2 comparison.xlsx` | Side-by-side financial ratios |
| `Cromptons vs Havells.docx` | Fundamentals comparison: P/E, market cap, revenue, EBITDA, profit, dividend payout, profitability ratios |
| `FM report - week 6.docx` | Weekly investment note: price moves, news and a short-term price call for each stock |
| `Chart of the Week (*.docx)` | Weekly chart commentaries |

## Method

- Daily returns for each stock and for the Nifty 100 (market proxy), using closing prices from 9 to 29 January 2025
- **Beta:** covariance of stock and market returns divided by market variance
- **Jensen's alpha:** actual return minus the CAPM expected return, with a 6.68% risk-free rate
- **Sharpe ratio:** excess return divided by the standard deviation of returns

## Results (January 2025 window)

| Measure | Crompton | Havells |
|---|---|---|
| Beta | 0.67 | 1.15 |
| Jensen's alpha | −0.022 | 0.010 |
| Sharpe ratio | −2.65 | −2.61 |
| Daily standard deviation | 2.5% | 2.6% |

- Havells moves more than the market (beta above 1); Crompton is more defensive.
- Both Sharpe ratios are negative because the market fell over this short window.
- On fundamentals, Havells grew its market cap much faster from 2020 to 2024 (about 26% a year against about 6% for Crompton). Crompton had slightly higher PBDIT and net profit margins.

**Limitation:** the risk measures come from about three weeks of daily data, so they are illustrative. A reliable beta needs one to three years of data.

## Tools

Excel
