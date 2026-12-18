# CLUB 91 ROYAL

Royal Obsidian crypto market workstation for learning, technical analysis and simulated trading.

## Workspace

- **Overview:** demo balance, market chart, watchlist, system bias and account snapshot.
- **Trading Terminal:** candlestick chart, selectable Bybit USDT linear perpetual contract, 14 native Bybit timeframes, live public price stream, technical overlays and virtual positions.
- **Full Analysis:** animated report, annotated candlestick chart, EMA 20/50, support/resistance, conditional Entry/Stop/Target levels, bullish and bearish evidence, and written explanation.
- **Market Watch:** Bybit Linear perpetual tickers, ranked by 24-hour turnover.
- **Market Scanner:** basic EMA/RSI/MACD rule scan of up to 20 highest-turnover available contracts on the selected timeframe.
- **Demo Portfolio:** locally stored virtual balance, open positions, trade history and simulated stop/target monitoring.
- **Royal Academy:** educational lessons about structure, risk, indicators, execution costs and strategy validation.

## Market data

- **Venue/product:** Bybit public market data, Linear USDT perpetual contracts.
- **Historical candles:** Bybit V5 /v5/market/kline, up to 1,000 candles per request.
- **Live data:** Bybit V5 public Linear WebSocket, kline and publicTrade topics. The client sends periodic WebSocket heartbeats and reconnects after disconnects.
- **Contract universe:** active USDT-settled Linear perpetual instruments, loaded from the paginated instruments-info endpoint.
- **Price precision:** read from each contract's priceFilter.tickSize, not a hard-coded symbol list.
- **Native chart intervals:** 1m, 3m, 5m, 15m, 30m, 1h, 2h, 4h, 6h, 8h, 12h, 1d, 1w and 1M.
- **Chart overlays:** MA 7/25/99, EMA 7/25/99, Bollinger Bands (20, 2), Parabolic SAR dots, Supertrend (10, 3), rolling VWAP (14) and volume.
- **Analysis indicators:** EMA 20/50, Wilder RSI 14, Wilder ATR 14 and MACD histogram.

The decision logic is transparent rule-based code. It is **not a trained AI model**, and its accuracy has not been validated. Support/resistance are recent-window extrema, not order-book liquidity zones. Scanner output is a basic technical filter, not a statistically validated signal.

## Demo simulator

- Initial virtual balance: $10,000.
- Positions are stored in this browser's local storage.
- The simulator reserves position notional against free virtual capital.
- Model assumptions: 0.05% fee and 0.02% slippage per execution.
- Stop/target checks run against incoming public trade prices while the page is open and connected. Candle-based recovery avoids using price movement that occurred before a position was opened.
- No real orders are sent. No exchange trading keys or deposits are used.

## Publish with GitHub Pages

1. Open **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**.
4. Save and wait for the Pages deployment to finish.

Published URL: https://limonchiikk999-dotcom.github.io/CLUB-91-ROYAL/

## Important limitations

This is an educational demo, not financial advice or a promise of performance. Public exchange APIs can be rate-limited or unavailable. The browser must remain open and connected for live updates and automatic demo stop/target monitoring. The simulator is not an exchange execution engine. The order-book depth panel, backtesting engine, derivatives aggregation beyond Bybit Linear USDT perpetuals, calibrated probabilities and a trained AI model are not implemented. Market data is Bybit Linear public data, so it is designed to match Bybit USDT perpetuals rather than spot markets or other exchanges. Small differences from the Bybit app can still occur because of data timing, mark/last/index price selection and rendering latency.

analysis.js is a legacy prototype and is not loaded by the current page; the active application and report flow are in app.js.
