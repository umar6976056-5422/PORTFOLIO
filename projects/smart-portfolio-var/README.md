# Smart Portfolio Risk Analysis & VaR Simulator

A Streamlit dashboard for quantitative portfolio-risk analysis. It includes a portfolio builder, historical statistics, risk contributions, correlated Geometric Brownian Motion, Monte Carlo simulation, three VaR/Expected Shortfall methods, stress testing, backtesting and downloadable reports.

## Main capabilities
- Historical, Parametric and Monte Carlo VaR / Expected Shortfall at 95% and 99%.
- Correlated GBM using Cholesky decomposition and 1,000–50,000 simulation paths.
- Portfolio allocation, covariance/correlation, rolling volatility and Euler risk contributions.
- Stress scenarios, Kupiec backtesting, CSV exports and a multi-page PDF report.
- Mathematics guide with Brownian-motion and Cholesky demonstrations.

## Run locally
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Data note
Bundled offline sample prices are synthetic and are not real market prices. Live prices require the optional online data source. This is an educational project, not investment advice.

**Original project archive was supplied for this portfolio update.** The portfolio entry documents the project; the complete application source remains in the supplied project archive until it is uploaded as a standalone repository.
