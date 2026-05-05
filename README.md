# S&P 500 Stock Performance Analysis

A SQL-first analysis of 3 years of historical S&P 500 data. Price data for ~500 stocks is loaded into a SQLite database and queried with SQL to uncover sector trends, top/bottom performers, and risk-return tradeoffs.

**Tools:** Python, SQL (SQLite), pandas, yfinance, matplotlib, seaborn

---

## Key Findings

**Information Technology dominated the 3-year window**, averaging a 312.5% return — more than double the next best sector (Consumer Discretionary at 124.9%). IT was the top-performing sector in every single year from 2023 to 2026.

**The best individual stock was SNDK (+3,388.5%)**, followed by CVNA (+3,232.3%) and APP (+2,595.8%). The worst performers were concentrated in Consumer Staples and Health Care, with MRNA (-64.1%) and NKE (-64.0%) leading the declines.

**Utilities offered the best risk-adjusted returns** — delivering ~18% annualized return with the lowest volatility of any sector (~25%). Consumer Staples had similarly low volatility but near-zero returns, making Utilities the clear defensive winner.

**Energy was the surprise sector of 2026**, surging 35.0% YoY after modest returns in prior years. Consumer Staples was the only sector to post a negative return in 2023 (-7.1%).

---

## Analyses

### 1. Top & Bottom 10 Stocks — 3-Year Total Return
Compares each stock's first and last recorded closing price using SQL joins to calculate total return.

![Top and Bottom Performers](top_bottom_performers.png)

### 2. Annual Sector Returns Heatmap
Breaks down average sector returns year by year. Information Technology led in all four years; Energy made a notable surge in 2026.

![Sector Annual Heatmap](sector_annual_heatmap.png)

### 3. Risk vs. Return by Sector
Annualized return vs. annualized volatility for all 11 sectors. Information Technology sits top-right (high return, high risk). Utilities stand out as the best risk-adjusted sector.

![Risk vs Return](risk_return_scatter.png)

### 4. Sector Performance Ranking (3-Year Average)
Overall sector ranking by average 3-year total return across all constituent stocks.

![Sector Ranking](sector_3yr_ranking.png)

---

## How It Works

```
Wikipedia (S&P 500 list)  →  yfinance (3yr price data)  →  SQLite DB  →  SQL queries  →  Python visualizations
```

The notebook pulls the live S&P 500 constituent list from Wikipedia, downloads 3 years of daily closing prices via `yfinance`, and stores everything in a local SQLite database. All performance calculations are done using SQL (CTEs, joins, aggregations), with Python used only for volatility math and charting.

---

## Project Structure

```
sp500-analysis/
├── sp500_analysis.ipynb       # Main notebook
├── sp500_analysis.db          # SQLite database (generated on run)
├── top_bottom_performers.png
├── sector_annual_heatmap.png
├── risk_return_scatter.png
└── sector_3yr_ranking.png
```

---

## How to Run

1. Clone the repo and open `sp500_analysis.ipynb` in Jupyter
2. Run all cells — the first cell installs `yfinance` automatically
3. The data download step takes ~3–5 minutes for all 500 stocks

> **Note:** Data is sourced from Yahoo Finance via `yfinance` and reflects market prices at time of download. S&P 500 constituent list pulled from Wikipedia. This project is for educational purposes only and does not constitute financial advice.
