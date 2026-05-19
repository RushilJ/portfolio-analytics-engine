# Stock Market Analysis — Multi-Asset Portfolio Optimization

Fetches real-time market data for a multi-asset portfolio, computing annualized returns, volatility, cross-asset correlations, and benchmarking performance against the S&P 500. Built using yfinance and pandas — no ML libraries.

---

## What This Project Does

- Fetches 3 years of daily price data for a primary equity (Reliance Industries)
- Plots daily closing price and 20-day moving average
- Computes annualized returns and annualized volatility (std dev of daily returns scaled by √252)
- Constructs a weighted multi-asset portfolio and computes its annualized return and volatility
- Benchmarks the portfolio against the S&P 500
- Computes a pairwise Pearson correlation matrix of daily returns across all assets

---

## Portfolio Composition

| Ticker | Company | Exchange | Weight |
|---|---|---|---|
| RELIANCE.BO | Reliance Industries | BSE (INR) | 50% |
| ROKU | Roku Inc. | NASDAQ (USD) | 25% |
| RL | Ralph Lauren Corp. | NYSE (USD) | 25% |

> **Note:** RELIANCE.BO is priced in INR while ROKU and RL are priced in USD. Cross-currency metrics are indicative only and should not be used for live trading without applying FX conversion.

---

## Project Structure

```
stock-market-analysis/
│
├── portfolio_analysis.ipynb     # Main notebook: analysis + visualizations
├── requirements.txt             # Dependencies
├── .gitignore                   # Python gitignore
└── README.md
```

---

## Getting Started

**Clone the repo**

```bash
git clone https://github.com/rushil--jain/stock-market-analysis.git
cd stock-market-analysis
```

**Install dependencies**

```bash
pip install -r requirements.txt
```

**Run the notebook**

Open `portfolio_analysis.ipynb` in Jupyter or VS Code and run all cells. A live internet connection is required to fetch market data.

---

## Key Metrics

| Metric | Formula |
|---|---|
| Annualized Returns | Mean daily return × 252 |
| Annualized Volatility | Std dev of daily returns × √252 |
| Portfolio Returns | Weighted sum of individual daily returns |
| Correlation | Pearson correlation of daily returns |

---

## Implementation Notes

- **Modern NumPy RNG not required** — no synthetic data; all data is fetched live via yfinance
- **Weights mapped by ticker name** — avoids silent misassignment due to alphabetical column ordering from yfinance
- **MultiIndex handling** — flattens yfinance >= 0.2.x MultiIndex columns for single-ticker downloads
- **Consistent time window** — both primary and portfolio analysis use a 3-year window
- **Consistent annualization** — daily returns × 252 used throughout; no mixing of monthly and daily conventions
- **Input validation** — weights-sum check, empty DataFrame guards, and missing ticker detection

---

## Dependencies

```
yfinance
pandas
numpy
matplotlib
```

---

## Author

**Rushil Jain**  
[LinkedIn](https://www.linkedin.com/in/rushil--jain/)
