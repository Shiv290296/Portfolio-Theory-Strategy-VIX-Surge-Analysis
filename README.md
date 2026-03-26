Breaking the Portfolio Optimization Paradox: When Bonds Stop Hedging Stocks
Accepted at IBAC 2026 — SUNY Fredonia
A quantitative framework for portfolio optimization under correlation regime shifts, combining Markowitz mean-variance optimization with Black-Litterman capital market assumptions to construct portfolios that remain robust across volatility regimes.

Overview
When VIX surged to 52.87 in November 2025 — the highest level since 2008 — traditional stock-bond diversification broke down. This paper develops a generalizable framework for navigating these correlation breakdowns.
Key finding: Stock-bond correlation shifted to +0.31 (positive), invalidating conventional diversification theory. Our optimized approach achieved a Sharpe ratio of 0.76 vs. 0.58 for traditional 60/40 — a 31% improvement in risk-adjusted returns.
Methodology

Data: 8 asset classes over 730 trading days (2023–2025), analyzed in Google Colab
Models: Markowitz Mean-Variance Optimization, Black-Litterman Model, Risk Parity
Comparison: Traditional 60/40, Risk Parity, and dynamically optimized portfolios
Validation: Out-of-sample testing confirms a 0.68 Sharpe ratio on holdout data

Results Summary
StrategySharpe RatioNotesDynamic Optimized0.7628% long-term Treasuries, 22% GoldTraditional 60/400.58BaselineRisk Parity0.52Leverage amplified losses during correlation shift
Optimal allocation required substantial defensive positioning in the only assets maintaining negative correlation with equities: long-term Treasuries (−0.22) and Gold (−0.18).
Repository Structure
├── README.md
├── portfolio_optimization.ipynb   # Google Colab notebook with full analysis
├── data/                          # Historical price data (8 asset classes)
└── figures/                       # Correlation heatmaps, efficient frontiers, allocation charts
Key Contributions

Integrated framework synthesizing correlation regime monitoring, Black-Litterman optimization, and VIX-based rebalancing triggers into a single decision-support system
Empirical evidence on stock-bond correlation breakdown during the November 2025 VIX surge
Practical decision rules for dynamic rebalancing based on volatility signals
Generalizable methodology applicable beyond equity-bond correlations to any multi-asset portfolio facing regime shifts

Limitations

Reliance on historical return estimates for forward-looking optimization
Single-period optimization vs. multi-period reality
No transaction cost modeling
Future work: regime-switching models and stochastic volatility forecasting

Author
Shivangi Rajat Gaur
MS in Quantitative Finance (FinTech Specialization), University at Buffalo School of Management
sgaur4@buffalo.edu
Advisors: Professor Cristian Tiu · Professor Raj Sharman
References

Black & Litterman (1992). Global Portfolio Optimization. Financial Analysts Journal.
Brixton et al. (2023). A Changing Stock-Bond Correlation. Journal of Portfolio Management.
Molenaar et al. (2024). Empirical Evidence on the Stock-Bond Correlation. Financial Analysts Journal.
Hood & Malik (2013). Is Gold the Best Hedge and a Safe Haven? Review of Financial Economics.
Idzorek (2004). A Step-by-Step Guide to the Black-Litterman Model. Ibbotson Associates.

License
This work is shared for academic and educational purposes. Please cite appropriately if referencing this research.