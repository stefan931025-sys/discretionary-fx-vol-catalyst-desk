# Discretionary FX Volatility Catalyst Desk

[![Discretionary FX Volatility Catalyst Desk CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/discretionary-fx-vol-catalyst-desk/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A discretionary FX volatility research and decision-support framework integrating GARCH(1,1) and LSTM volatility forecasts with central bank catalyst windows (Fed, ECB, SARB) and risk-sizing discipline.

---

## Architecture & Strategy

This framework connects quantitative volatility estimation with discretionary macro risk framing:

1. **Volatility & Mispricing Signal Layer:** Evaluates GARCH(1,1) and LSTM volatility estimates to measure implied-versus-forecasted volatility spreads across FX pairs.
2. **Macro & Catalyst Filter:** Reviews monetary policy divergence, regime shifts, and scheduled central bank event windows to frame candidate option structures (straddles, strangles, calendar spreads, or tactical passes).
3. **Risk & Sizing Control:** Applies regime-aware conviction scaling and position limits to manage exposure around liquidity thinness and event/regime transitions.

---

## Mathematical Specifications

### 1. Implied Volatility Mispricing Spread

$$\Delta \text{IV}_t = \sigma_{t,\text{forecast}} - \sigma_{t,\text{market}}$$

### 2. Catalyst-Adjusted Conviction Score

$$C_t = \tanh\!\left(\frac{\Delta \text{IV}_t}{\text{ATR}_t}\right) \cdot w_{\text{macro}}$$

Where $w_{\text{macro}}$ scales down position conviction ahead of high-impact central bank decisions (FOMC, ECB, SARB).

---

## Repository Structure

```text
discretionary-fx-vol-catalyst-desk/
├── .devcontainer/              # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml              # GitHub Actions automated test workflow
├── core/
│   └── discretionary_macro_vol.py  # FX volatility & macro overlay module
├── tests/
│   └── test_macro_vol.py       # Automated pytest suite
├── .gitignore
├── README.md                   # System documentation
└── repo_auditor.py             # Static AST analysis governance tool
