# Mastroke Learning Notes — backtesting.py

Studied while building [agentic-quant-lab](https://github.com/mastroke/agentic-quant-lab).

## Why this repo

Minimal, readable backtest API with first-class commission and spread parameters.

## Patterns worth adopting

| Pattern | Location | Maps to agentic-quant-lab |
| --- | --- | --- |
| `commission` on `Backtest(...)` | `backtesting/backtesting.py` | `CostAssumptions` in `costs.py` |
| Per-trade friction | broker simulation | `trade_cost` in `backtest.py` |
| Walk-forward ML examples | `doc/examples/Trading with Machine Learning.py` | `walk_forward.py` fold splits |

## Out of scope

- Strategy class inheritance model
- Margin and short-selling broker paths
- Interactive Bokeh plotting

## Next adapter idea

Wrap `Backtest` for benchmark comparison against our deterministic MA baseline.
