# CLUB 91 — Product Blueprint
Version: 1.0
Date: 2026-12-15
Status: Research and architecture baseline

## 1. Product thesis

CLUB 91 should become a crypto-first market intelligence and trading-practice workstation: one place to inspect price structure, liquidity, derivatives positioning, market regime, strategy evidence, and simulated execution.

The product must not claim to predict markets with certainty. Its differentiator is evidence quality: every setup explains what supports it, what contradicts it, what invalidates it, which data sources were used, and how comparable historical setups performed.

Working concept: **CLUB 91 Decision Engine**.

## 2. Competitive landscape and lessons

| Product | Strength to learn from | CLUB 91 adaptation |
|---|---|---|
| TradingView | Charts, alerts, screeners, scripts, paper trading | Multi-timeframe chart workspace, alert rules, watchlists, replay |
| TrendSpider | Automated technical analysis, multi-timeframe patterns, strategy testing | Transparent structure detection and repeatable setup tests |
| Trade Ideas | Streaming scans, ranked ideas, AI-assisted scan building | Explainable crypto scanner with filter presets |
| Bookmap | Liquidity heatmap, volume bubbles, order-book context, replay | Liquidity map and order-flow context when data is available |
| ATAS | Footprint, DOM, tape, market profile, replay and journal | Order-flow panel and structured trade journal |
| CoinGlass | Open interest, funding, liquidations, derivatives aggregation | Derivatives context and cross-exchange comparison |
| CryptoQuant | Exchange flows, reserves, whale/miner metrics, alerts | On-chain context as a separate evidence layer |
| Glassnode | On-chain + spot + derivatives dashboards, historical analysis | Configurable research workspaces |
| QuantConnect | Quant research, data, backtesting and optimization | Proper backtest engine and out-of-sample validation |
| LSEG Workspace | Governed data, news, analytics, source traceability | Source citations, freshness and data-quality labels |

The goal is not to clone any one vendor. Combine the useful workflows while keeping the interface understandable for a developing trader.

## 3. Product principles

1. **Evidence before signal.** Show the facts and conflicting evidence before LONG / SHORT / WAIT.
2. **WAIT is a valid result.** No-trade is not a failure state.
3. **No fake probability.** A setup score is not a win probability. Probability claims require calibration on out-of-sample results and a sufficient sample.
4. **Data provenance.** Every metric has source, timestamp, interval, and freshness status.
5. **Risk before entry.** Show estimated loss, fees, slippage assumptions, exposure and invalidation before a simulated order.
6. **Replayable decisions.** Store the market snapshot and rule version behind every signal.
7. **Demo-first.** Keep real order routing disabled; do not collect exchange trading credentials in this stage.
8. **Mobile is a first-class layout.** Dense desktop workspaces must collapse into clear, touch-friendly mobile panels.

## 4. Proposed information architecture

- **Overview:** market regime, key circular gauges, watchlist, active alerts, latest evidence-backed setups.
- **Terminal:** large chart, symbol/timeframe controls, chart overlays, order book, trade tape and volume.
- **Decision Engine:** setup score breakdown, bullish evidence, bearish evidence, invalidation, entry zone, stop, targets and data quality.
- **Scanner:** ranked symbols and saved filters, with reasons for every match.
- **Derivatives:** open interest, funding, long/short ratios, liquidations and cross-exchange differences.
- **Liquidity / Order Flow:** depth, imbalance, CVD, footprint and heatmap where feeds support them.
- **Portfolio Simulator:** virtual positions, automatic stop/target handling, fees, slippage, funding and equity curve.
- **Backtesting Lab:** reproducible tests, out-of-sample periods, walk-forward tests and parameter sensitivity.
- **Journal & Performance:** screenshots/snapshots, tags, mistakes, expectancy, drawdown, profit factor and setup-level results.
- **Academy:** explain indicators, market structure and risk using the same data displayed in the terminal.
- **Settings / Data Health:** feed status, source selection, refresh rate, units and privacy.

## 5. Decision Engine: the signature feature

Each candidate setup gets a transparent evidence card:

- Market regime: trend, range, volatility expansion or compression.
- Structure: swing highs/lows, breaks, retests and invalidation.
- Momentum: RSI, MACD, rate of change and divergence checks.
- Trend: EMA structure and higher-timeframe alignment.
- Volume: relative volume, volume profile and CVD when available.
- Liquidity: nearby depth concentrations, imbalance and liquidity changes.
- Derivatives: open-interest change, funding and liquidation context.
- Cross-market context: BTC dominance / BTC direction and correlation where relevant.
- Data quality: freshness, missing fields, exchange disagreement and sample size.

Output:
- Direction: LONG / SHORT / WAIT.
- Setup quality score with a visible component breakdown.
- Supporting evidence and opposing evidence.
- Entry zone, invalidation level, target scenarios and estimated reward/risk.
- Historical analogues and measured outcomes only when a valid dataset exists.
- Clear explanation of why the setup is rejected or downgraded.

Do not label the score as "AI confidence" or "probability of profit" until it has been calibrated and validated.

## 6. Data architecture

### Stage A — public market data
- Bootstrap historical candles with REST.
- Maintain current candles, trades and tickers through WebSocket streams.
- Normalize exchange timestamps, symbol names, intervals and precision.
- Use at least two exchange feeds for cross-checking critical prices.
- Show a stale-data state instead of silently reusing old values.

### Stage B — market microstructure
- Order-book snapshots plus ordered deltas.
- Rebuild local depth only according to each exchange's documented snapshot/delta rules.
- Calculate spread, depth imbalance, large resting liquidity changes, taker buy/sell flow and CVD.
- Treat displayed liquidity as cancellable, not guaranteed support/resistance.

### Stage C — derivatives and on-chain
- Add funding, open interest, liquidation data and basis.
- Add exchange flows, reserves and labeled wallet metrics only when a licensed/reliable source is available.
- Keep provider-specific metrics tagged with provider, timestamp and methodology.

### Stage D — news and macro
- Add a curated news/calendar feed with original source links.
- Separate factual event data from model interpretation.
- Avoid generating claims from headlines without source attribution.

## 7. Validation and simulation requirements

A backtest must include:
- Fees, spread, slippage and funding assumptions.
- No look-ahead bias and no use of future candle values.
- Train / validation / untouched test periods.
- Walk-forward validation and parameter sensitivity.
- Trade count, expectancy, profit factor, max drawdown, average win/loss, exposure and time in market.
- Comparison against a simple baseline.
- Exportable trade list and reproducible settings.

The paper simulator must:
- Open at a defined executable price model, not an idealized candle close by default.
- Monitor stop and target levels on incoming price updates.
- Define what happens when both stop and target are crossed inside one candle (use lower-resolution data or conservative stop-first handling).
- Apply fees, slippage and funding where applicable.
- Prevent opening positions beyond available virtual capital.
- Preserve immutable event history for every open, partial close, stop, target and manual close.

## 8. Current repository audit

Current files reviewed: index.html, styles.css, app.js.

Implemented:
- Black/gold responsive shell and six sections.
- Lightweight Charts candle display.
- Binance REST candle and 24-hour ticker polling.
- Five-symbol watchlist.
- EMA20/EMA50, RSI, ATR and a simplified MACD-like momentum calculation.
- LocalStorage demo account and manual virtual positions.
- Four circular overview gauges.

Gaps and correctness risks:
- The current "AI Core" is a small rule-based filter, not a trained AI model.
- The MACD-like value is not a standard MACD histogram because its signal line is a simple average, not the EMA signal line.
- Market data is polled; live WebSocket updates are not implemented.
- There is no Bybit/second-source reconciliation or stale-data health panel.
- Open positions are not automatically closed when stop or target is reached.
- Simulated fills do not include fees, spread, slippage or funding.
- The open-position check can allow total reserved position size to exceed free virtual capital.
- No chart Entry / Stop / Target overlays.
- No real backtest engine, scanner, order-flow, derivatives or on-chain integration yet.
- Current rings use a fixed 10,000 denominator for capital/exposure, which should be replaced with account-equity-relative calculations.
- WAIT currently still produces directional stop/target values; the UI should not imply a trade plan when no setup exists.

These are product and correctness gaps, not cosmetic details.

## 9. Visual system

Direction: **Royal Obsidian** — preserve the existing black/gold identity, but improve hierarchy and reduce decorative noise.

Suggested tokens:
- Background: #090A09
- Raised surface: #121310
- Elevated surface: #191811
- Border: #302B20
- Primary gold: #D8B45B
- Highlight gold: #F3DDA0
- Text: #F2EEE4
- Muted: #929087
- Positive: #68C99A
- Negative: #E47777

Layout:
- Desktop: 12-column workspace, chart as the dominant surface, decision panel beside it, order-flow and market context below.
- Mobile: stacked cards, sticky compact market header, bottom navigation or collapsible navigation, minimum 44px touch targets.
- Use circular gauges for a small set of high-value dimensions; avoid turning every number into a dial.
- Every chart must have clear axes, units, timeframe, source and update state.
- Use typography scale and spacing consistently; reserve glow for active/important states.

## 10. Delivery sequence

### P0 — Trust and correctness
1. Fix demo capital reservation and position validation.
2. Add automatic stop/target monitoring.
3. Add fees/slippage/funding model and execution assumptions.
4. Correct indicator calculations and WAIT behavior.
5. Add Entry / SL / TP chart overlays.
6. Add data freshness and error states.

### P1 — Live market intelligence
1. WebSocket candles and trades.
2. Multi-exchange market-data normalization.
3. Order book and liquidity imbalance.
4. Cross-timeframe regime and structure engine.
5. Scanner with explainable filters.

### P2 — Measurable strategy quality
1. Backtest engine with realistic costs.
2. Walk-forward and out-of-sample validation.
3. Strategy comparison and sensitivity.
4. Journal, equity curve and performance attribution.

### P3 — Advanced context
1. Derivatives aggregation.
2. On-chain metrics.
3. News and macro context.
4. Alert automation and saved workspaces.

### P4 — Product maturity
1. Accessibility and keyboard/touch QA.
2. Performance budgets and mobile profiling.
3. Automated unit and integration tests.
4. Privacy, security and data-provider licensing review.
5. Public product documentation and transparent limitations.

## 11. Research sources

- TradingView: https://www.tradingview.com/features/
- TrendSpider: https://trendspider.com/
- Trade Ideas: https://www.trade-ideas.com/stock-charts-ai-analysis-screener/
- Bookmap: https://bookmap.com/ru/features
- ATAS: https://atas.net/features/
- CoinGlass API: https://docs.coinglass.com/reference/getting-started-with-your-api
- CryptoQuant: https://www.cryptoquant.com/
- Glassnode Studio: https://glassnode.com/products/studio
- QuantConnect: https://www.quantconnect.com/docs/v2/cloud-platform/backtesting
- LSEG Workspace: https://www.lseg.com/en/data-analytics/products/workspace
- Binance market data streams: https://developers.binance.com/docs/binance-spot-api-docs/web-socket-streams
- Bybit public order book: https://bybit-exchange.github.io/docs/v5/websocket/public/orderbook
- Bybit public kline: https://bybit-exchange.github.io/docs/v5/websocket/public/kline

---
This document is a research-backed product plan, not a claim that the listed integrations or features are already implemented.
