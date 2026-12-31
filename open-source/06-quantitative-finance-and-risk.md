# Quantitative Finance and Risk — Open-Source Catalogue

These repositories are useful for understanding financial mathematics, data pipelines, portfolio research and backtesting architecture. They are not trading signals and do not establish that a strategy is profitable.

## Financial mathematics and risk analytics

| Project | Upstream | What to study |
|---|---|---|
| QuantLib | [lballabio/QuantLib](https://github.com/lballabio/QuantLib) | Pricing, term structures, fixed income and derivatives analytics |
| Riskfolio-Lib | [dcajasn/Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) | Portfolio optimization and risk measures |
| OpenBB | [OpenBB-finance/OpenBB](https://github.com/OpenBB-finance/OpenBB) | Financial research workflows and data interfaces |

## Quantitative research and backtesting

| Project | Upstream | What to study | Notes |
|---|---|---|---|
| LEAN | [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | Algorithmic trading engine and backtest architecture | Broad research platform |
| Qlib | [microsoft/qlib](https://github.com/microsoft/qlib) | AI-oriented quantitative investment research | Study data/validation assumptions |
| vectorbt | [polakowo/vectorbt](https://github.com/polakowo/vectorbt) | Vectorized portfolio and strategy research | Verify current licensing and edition terms |
| Backtrader | [mementum/backtrader](https://github.com/mementum/backtrader) | Event-driven backtesting concepts | Review maintenance status before choosing |
| FinRL | [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) | Reinforcement learning research in finance | Research/education, not turnkey execution |
| Freqtrade | [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | Strategy research and crypto automation architecture | Check exchange, jurisdiction and API rules |

## Suggested finance learning order

1. Financial statements, probability, statistics and time-series foundations.
2. Returns, compounding, volatility, drawdown, correlation and portfolio mathematics.
3. Bond mathematics, yield curves, duration, convexity and derivatives pricing.
4. Risk measures, stress testing, scenario analysis and portfolio constraints.
5. Backtesting design: event timing, point-in-time data and execution assumptions.
6. Only then study ML signals or reinforcement-learning examples.

## Suggested projects aligned to finance and risk

### 1. Fixed-income and derivatives notebook
Use QuantLib to explore bond cash flows, yield-to-maturity, duration, convexity and selected option-pricing examples. Compare numerical output with independently calculated examples.

### 2. Portfolio risk dashboard
Use Riskfolio-Lib with public or synthetic return series to compare volatility, drawdown, correlation and portfolio risk under clearly stated assumptions.

### 3. Research-grade backtesting study
Use LEAN or one selected backtesting engine. Separate signal generation from execution; include brokerage costs, taxes where relevant, bid-ask spread, slippage, latency, liquidity and position sizing. Keep a final out-of-sample period untouched.

### 4. Regime research
Use a transparent statistical baseline before attempting complex ML or reinforcement learning. Report stability across time periods, instruments and market regimes.

## Non-negotiable research controls

- Use data that you are licensed and permitted to access.
- Prevent look-ahead, survivorship and selection bias.
- Avoid tuning repeatedly against the final test period.
- Include transaction costs, slippage, liquidity, market impact and realistic fills.
- Report risk-adjusted results, drawdowns and tail scenarios, not only total return.
- Paper-trade and independently validate before any live deployment.
- Do not store broker keys, exchange secrets or account information in Git.

Financial backtests are hypothetical and can differ materially from live results.
