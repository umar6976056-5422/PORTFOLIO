# RiskVision AI — Portfolio Risk & VaR Simulator

Educational Streamlit application for portfolio-risk analysis using stochastic modelling and Monte Carlo simulation.

## Main capabilities
- Correlated Geometric Brownian Motion with Cholesky factorization.
- Historical, Parametric and Monte Carlo VaR and Expected Shortfall.
- Portfolio allocation by amounts or weights, multiple confidence levels and risk horizons.
- Synthetic mode for five illustrative tickers and CSV upload mode.
- Scenario outputs and downloadable CSV summaries.

## Run locally
```bash
python -m venv .venv
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## Data and limitations
The bundled PSX-labelled example dataset is synthetic, not real PSX market data. The model uses simplifying assumptions such as constant drift and volatility and does not include transaction costs or liquidity constraints. This is an educational tool, not investment advice.

**Original project archive was supplied for this portfolio update.** The portfolio entry documents the project; the complete application source remains in the supplied project archive until it is uploaded as a standalone repository.
