# Time-Series Modeling & Quantitative Trading Strategies

## Project Overview
This project investigates the statistical properties of six Fama-French portfolios using monthly return data from July 1926 to January 2026.

## Methodology
- Time-Series Modeling: ARMA, GARCH, and residual diagnostic testing.
- Statistical Arbitrage: Johansen cointegration testing, VECM, and Z-score-based trading signals.
- Mean-Variance Optimization: Maximum Sharpe portfolio optimization and rolling walk-forward backtesting.
- Portfolio Optimization Extensions: Ledoit-Wolf covariance shrinkage and Black-Litterman optimization.

## Key Findings
- GARCH(1,1) captured most volatility clustering across the six portfolios.
- Statistical arbitrage generated an annualized return of approximately 0.2%, highlighting the distinction between statistical significance and economic profitability.
- Rolling mean-variance optimization achieved an annualized geometric return of 13.76%, compared with 12.43% for the equal-weight benchmark, with comparable volatility.

## Limitations
- Mean modeling: More flexible ARMA specifications could be explored to capture the remaining serial dependence identified through residual diagnostic tests.
- Transaction costs: The historical backtests exclude transaction costs, potentially overstating the profitability of the trading strategies.
- Look-ahead bias: The statistical arbitrage strategy may be subject to look-ahead bias, as the cointegrating coefficients were estimated using the full historical sample.
- Cointegration rank selection: Alternative VECM specifications, including a rank-four model, could be evaluated to investigate whether other cointegrating spreads offer stronger risk-adjusted performance.

## Tools
Python, Pandas, NumPy, Statsmodels, SciPy, ARCH, Matplotlib.

## Project Files
- [Full Project Report](Project_Report.pdf)
- [Jupyter Notebook](Financial_Data_Analysis.ipynb)
