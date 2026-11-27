# Portfolio Analytics Engine

Pulls live equity data with yfinance to analyse a single stock and a weighted multi-asset portfolio: returns, volatility, moving averages, cross-asset correlations and an S&P 500 benchmark. Built with pandas and matplotlib.

---

## What it does

**Part 1: Single-stock analysis (Reliance Industries, `RELIANCE.BO`)**

- Downloads 3 years of daily prices
- Plots the daily closing price
- Prints the standard deviation of the closing price
- Computes an annualized return from monthly returns (mean monthly return × 12)
- Plots the closing price against its 20-day moving average

**Part 2: Portfolio analysis**

- Downloads 2 years of daily adjusted closing prices for three stocks
- Builds daily portfolio returns as the weighted sum of each stock's daily returns
- Prints the standard deviation of daily portfolio returns
- Computes the S&P 500's annualized return (mean daily return × 252) as a benchmark
- Prints the pairwise Pearson correlation matrix of daily returns

---

## Portfolio

| Ticker | Company | Exchange | Weight |
|---|---|---|---|
| RELIANCE.BO | Reliance Industries | BSE (INR) | 50% |
| RL | Ralph Lauren Corp. | NYSE (USD) | 25% |
| ROKU | Roku Inc. | NASDAQ (USD) | 25% |

---

## Running it

```bash
git clone https://github.com/RushilJ/portfolio-analytics-engine.git
cd portfolio-analytics-engine
pip install -r requirements.txt
python yfinance_project.py
```

An internet connection is needed to fetch market data. Each chart opens in its own window, and the script continues when you close it.

The script started as a Google Colab notebook, so it also runs cell by cell in Colab or Jupyter.

---

## Known limitations

- **Mixed currencies.** RELIANCE.BO is priced in INR and the other two in USD. Returns are unitless, so the portfolio maths still works, but there's no FX adjustment.
- **Weights are applied by column position.** yfinance returns columns in alphabetical order (RELIANCE.BO, RL, ROKU), which matches the weights list as written. Changing the tickers or weights means checking that order again.
- **Different windows and conventions.** Part 1 uses 3 years and monthly returns; Part 2 uses 2 years and daily returns. Volatility figures are not annualized.
- **yfinance version.** Newer yfinance releases adjust prices by default and don't return an `Adj Close` column. If Part 2 raises a `KeyError: 'Adj Close'`, pass `auto_adjust=False` to the `yf.download` calls.

---

## Author

**Rushil Jain**, BITS Pilani · [LinkedIn](https://www.linkedin.com/in/rushil--jain/) · [GitHub](https://github.com/RushilJ)
