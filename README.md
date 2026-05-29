<h1 align="center">liuli-spec</h1>

<p align="center">
  Building trading systems, automation tools, and market research workflows.
</p>

<p align="center">
  <a href="https://github.com/liuli-spec/combo-bot"><img alt="combo-bot" src="https://img.shields.io/badge/current-combo--bot-2f6fed"></a>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11%2B-3776AB">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-2021-B7410E">
  <img alt="Focus" src="https://img.shields.io/badge/focus-futures%20systems-111827">
</p>

## Current Focus

I am working on high-risk, high-reward crypto futures infrastructure with a simple bias:

**make the engine explicit, make the risk visible, and make every assumption testable.**

```mermaid
flowchart LR
    A["Market data"] --> B["Regime detection"]
    B --> C["Grid + trend engine"]
    C --> D["Layered risk controls"]
    D --> E["Backtest / live execution"]
    E --> F["Review, measure, iterate"]
```

## Featured Project

### [combo-bot](https://github.com/liuli-spec/combo-bot)

A futures trading bot that explores how Passivbot-style grid execution and Freqtrade-style strategy callbacks can live inside one decision engine.

Core ideas:

- Source-isolated grid and trend position buckets
- Per-source PnL, drawdown, and circuit breakers
- Regime-driven grid modes and trend overlay
- Backtesting, optimization, and live-execution safety checks
- Python strategy layer with a Rust performance core in progress

## What I Care About

| Principle | What it means in code |
| --- | --- |
| Risk is first-class | Drawdown, exposure, liquidation, and unstuck logic should be visible and tested. |
| Strategies should be honest | No hidden lookahead, no fake fills, no silent safety bypasses. |
| Backtest and live must agree | A strategy that works in simulation must have the same semantics in execution. |
| Tests are part of the system | Trading code without regression tests is just a story with leverage. |

## Stack

`Python` / `Rust` / `ccxt` / `numpy` / `pandas` / `Optuna` / `PyO3` / `GitHub Actions`

## Now

- Hardening `combo-bot` around source-isolated accounting
- Studying how Passivbot and Freqtrade concepts should be fused instead of merely glued together
- Building toward a safer research loop for futures strategies
