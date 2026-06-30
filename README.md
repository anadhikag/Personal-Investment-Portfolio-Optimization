## Objective: 
Construct and backtest a diversified portfolio for a moderate risk investor.
## Dataset: 
Historical ETF prices (SPY, AGG, VEA, VNQ, GLD, IYR)
## Source: 
Yahoo Finance (via yfinance Python library)

## Part A – Data Collection & Return Calculations (Investment Analyst Focus)
Download daily adjusted close for 2018–2023. Calculate daily returns, then annualized return and annualized volatility for each ETF. Create correlation matrix. Identify which asset pairs are most/least correlated.

## Part B – Efficient Frontier & MVP (Portfolio Analyst Focus)
Generate 10,000 random portfolios (vary weights). Plot efficient frontier. Mark:
Minimum Variance Portfolio (MVP)
Maximum Sharpe Ratio Portfolio (Tangency)
Assume risk-free rate = 2%. Extract weights, expected return, volatility for both.

## Part C – Backtesting & Rebalancing (Quant Analyst Focus)
Backtest tangency portfolio over 2021–2023. Rebalance quarterly. Calculate:
CAGR
Max drawdown
Sharpe ratio
Compare vs. 60/40 benchmark (60% SPY / 40% AGG). Export tracking error.

## Part D – Tax-Aware Asset Location (Wealth Manager Focus)
Given:
$50k taxable
$200k tax-deferred (IRA)
Assign tangency portfolio assets to accounts to minimize taxes. Explain preference (bonds in tax-deferred, high-growth in taxable).
Compute after-tax return estimate using:
15% capital gains tax
24% ordinary income rate
