# Energy & Carbon Analytics — Open Source Projects

Open-source engineering tools in Python for battery storage optimization, photovoltaic forecasting and sizing, electricity market analytics, carbon accounting, and greenhouse energy management. Each repository includes source code, unit tests, GitHub Actions workflows, and an MIT license.

## Project Portfolio

| Domain | Repository | Core Methods & Stack |
| --- | --- | --- |
| **Battery Storage & Trading** | [bess-arbitrage](https://github.com/LHC-0305/bess-arbitrage) | C&I BESS sizing and dispatch, spot rolling MPC (0–1 MILP), EMC contract cash-flow and VAT modeling, demand response co-optimization, CVaR stochastic bidding, Gaussian Copula tail risk, HiGHS LP/MILP solver, Streamlit |
| | [bess-tou-arbitrage](https://github.com/LHC-0305/bess-tou-arbitrage) | Two-part demand tariff arbitrage, degradation-aware MILP, rolling model predictive control, cross-day continuous dispatch, Streamlit |
| **PV & PV-Storage** | [pv-storage-sizer](https://github.com/LHC-0305/pv-storage-sizer) | PV-storage capacity sizing, NPV evaluation, degradation-aware MILP, CVaR risk metrics, Monte Carlo scenarios, Streamlit |
| | [pv-storage-npv](https://github.com/LHC-0305/pv-storage-npv) | Hourly energy-balance simulation, discrete MILP sizing, rainflow cycle counting and degradation modeling, robust CVaR and rolling MPC, LCOE, Streamlit |
| | [pv-power-forecast](https://github.com/LHC-0305/pv-power-forecast) | PV power forecasting, split-conformal prediction intervals, causal rolling backtesting, ramp-rate early warning, Streamlit |
| **Investment & Markets** | [renewable-investment-eval](https://github.com/LHC-0305/renewable-investment-eval) | Tax depreciation shields, vectorized IRR/NPV evaluation, Gaussian Copula Monte Carlo simulation, Least-Squares Monte Carlo (LSM) real options for investment timing |
| | [power-market-dashboard](https://github.com/LHC-0305/power-market-dashboard) | Newey–West HAC statistical inference, piecewise-linear net-load merit-order curves, trading capture diagnostics, interactive dashboard |
| **Carbon & Built Environment** | [carbon-accounting-toolkit](https://github.com/LHC-0305/carbon-accounting-toolkit) | Carbon accounting under emission-factor uncertainty, Monte Carlo propagation, Sobol sensitivity analysis, budget-constrained abatement portfolio optimization |
| | [carbon-accounting-tool](https://github.com/LHC-0305/carbon-accounting-tool) | Scope 1 / 2 / 3 emissions accounting, traceable grid emission factors, marginal abatement cost curves, carbon-price stress testing, Python / C99 core, Streamlit |
| | [greenhouse-energy-lens](https://github.com/LHC-0305/greenhouse-energy-lens) | Greenhouse energy attribution, anomaly early warning, causal drift diagnostics (Double Machine Learning), physics-baseline residual modeling, counterfactual and change-point analysis |

## Engineering Notes

- **Reproducible numbers**: numerical results in each README are produced by running the repository code on deterministic examples or public datasets with documented provenance.
- **Verification**: see each repository's `tests/` directory and GitHub Actions badge for exact test counts and Python version coverage.
- **Data labeling**: synthetic or demo datasets are explicitly labeled in each repository's documentation.
