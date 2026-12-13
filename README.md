# FX Volatility & Central Bank Catalyst Risk Framework

[![FX Vol CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/discretionary-fx-vol-catalyst-desk/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

An FX volatility research and catalyst-risk framework in Python integrating GARCH(1,1) and LSTM volatility forecasts with central bank event windows (Fed, ECB, SARB) and disciplined risk sizing.

---

## Architecture & Risk Framework

This framework links statistical volatility forecasting with macro-catalyst and risk-limit controls:

1. **Volatility & Mispricing Diagnostic Layer:** Compares GARCH(1,1) and LSTM realized-volatility forecasts against implied volatility across FX pairs to flag dispersion regimes.
2. **Macro & Catalyst Regime Filter:** Maps monetary policy divergence, regime shifts, and scheduled central bank meetings (FOMC, ECB, SARB) onto volatility and liquidity windows.
3. **Risk & Sizing Guardrail Layer:** Scales risk exposure and enforces position limits around thin liquidity and high-impact policy event windows.

---

## Mathematical Specifications

### 1. Implied Volatility Mispricing Spread

$$\Delta \text{IV}_t = \sigma_{t,\text{forecast}} - \sigma_{t,\text{market}}$$

### 2. Catalyst-Adjusted Risk Weight

$$C_t = \tanh\!\left(\frac{\Delta \text{IV}_t}{\text{ATR}_t}\right) \, w_{\text{macro}}$$

Where $w_{\text{macro}}$ scales down risk exposure ahead of high-impact central bank decisions (FOMC, ECB, SARB).

---

## Repository Structure

```text
discretionary-fx-vol-catalyst-desk/
├── .devcontainer/                    # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions automated test workflow
├── core/
│   └── discretionary_macro_vol.py    # FX volatility forecasting & macro catalyst overlay
├── tests/
│   └── test_macro_vol.py             # Automated pytest suite
├── .gitignore
├── LICENSE
├── README.md                         # Framework documentation
├── repo_auditor.py                   # Static AST analysis governance tool
└── requirements.txt                  # Python dependencies
