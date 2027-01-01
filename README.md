# ⚡ Options Strategy Radar

**A free, local options advisor that reads the live NSE market and tells you which strategy fits right now.**

![Dashboard](docs/screenshot.png)

## What is this?

Most traders know the strategies — Bull Call Spread, Iron Condor, Long Straddle — but freeze on *which one to use today*. This tool watches the live option chain, detects the market view automatically, and suggests the right strategy with **exact strikes, premiums, breakevens and risk/reward**.

## Why you need it

- **No guessing** — market view (Bullish / Bearish / Neutral / Volatile) is computed from live data, not feelings
- **Actionable setups** — every suggestion comes with real strikes from the current chain, not textbook definitions
- **Risk first** — max profit, max loss, breakeven, POP and Greeks shown before you enter
- **100% local & free** — runs on your machine, your data, no subscriptions

## How it decides

| Signal | Source |
|---|---|
| Trend | 20/50 EMA, RSI-14 (daily) |
| Positioning | PCR, call/put OI walls, OI buildup labels |
| Volatility | ATM IV vs monthly IV (term structure), expected move |
| Event risk | days-to-expiry, IV spike detection |

## Features

- 🎯 12 strategies ranked: RECOMMENDED / VIABLE / CAUTION / AVOID with reasons
- 📈 Live payoff diagrams (P&L at expiry, breakevens, spot marker)
- 🔢 Greeks per strategy: Delta, Gamma, Theta (₹/day), Vega
- 📊 Option-chain OI chart with Long/Short Buildup & Covering tags
- 📊 F&O Screener — scan 20 symbols, rank best setups by confidence
- 📅 Any expiry selector (weekly → yearly)
- 🔔 Desktop alerts when the market view flips or event risk appears
- 📒 Paper-position tracker with live P&L
- 📄 One-click PDF export of the strategy plan

## Quick start

```bash
pip install flask requests
python app.py
# open http://127.0.0.1:8642
```

Works with NIFTY (default on load), BANKNIFTY, FINNIFTY, SENSEX and any F&O stock — pick from the dropdown or type any symbol. The expiry selector labels **Weekly** vs **Monthly** (last listed date in that calendar month) with days-to-expiry.

### Lot sizes

P&L figures use a hardcoded `LOT_FALLBACK` in `app.py` (editable in the header). Index defaults follow NSE circular **NSE/FAOP/70616** (3 Oct 2025) / live `fo_mktlots.csv`: NIFTY **65**, BANKNIFTY **30**, FINNIFTY **60**, MIDCPNIFTY **120**, NIFTYNXT50 **25**. SENSEX defaults to **20** (BSE Notice **20260930-58** — Jan 2027+ contracts use **25**). Stock lots in the dropdown were checked against NSE `fo_mktlots.csv` (Dec 2026 near series) and can differ by expiry month — confirm with your broker before sizing.

> ⚠️ Educational tool only — not investment advice. Options involve substantial risk.
