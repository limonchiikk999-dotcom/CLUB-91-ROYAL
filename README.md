# CLUB 91 ROYAL

Royal Obsidian crypto market workstation for learning, technical analysis and simulated trading.

## Workspace

- **Overview:** demo balance, market chart, watchlist, system bias and account snapshot.
- **Trading Terminal:** candlestick chart, selectable asset/timeframe, live public price stream, technical indicators and virtual positions.
- **Full Analysis:** animated gold crown loader, separate report page, annotated candlestick chart, EMA 20/50, support/resistance, conditional Entry/Stop/Target levels, bullish and bearish evidence, and a written explanation.
- **Market Watch:** public Binance Spot tickers for a curated watchlist.
- **Market Scanner:** basic 1-hour EMA/RSI/MACD rule scan across the watchlist.
- **Demo Portfolio:** locally stored virtual balance, open positions, trade history and simulated stop/target monitoring.
- **Royal Academy:** educational lessons about structure, risk, indicators, execution costs and strategy validation.

## Data and calculation notes

- Candle history: Binance public REST API, with OKX candle fallback.
- Live price/candle updates: Binance public WebSocket.
- Indicators: EMA 20/50, Wilder RSI 14, Wilder ATR 14 and MACD histogram.
- The decision logic is transparent rule-based code. It is **not a trained AI model**, and its accuracy has not been validated.
- Support/resistance are recent-window extrema, not order-book liquidity zones.
- Scanner output is a basic technical filter, not a statistically validated signal.

## Demo simulator

- Initial virtual balance: $10,000.
- Positions are stored in this browser's local storage.
- The simulator reserves position notional against free virtual capital.
- Model assumptions: 0.05% fee and 0.02% slippage per execution.
- Stop/target checks run against incoming public trade prices while the page is open and connected.
- No real orders are sent. No exchange trading keys or deposits are used.

## Publish with GitHub Pages

1. Open **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**.
4. Save and wait for the Pages deployment to finish.

Published URL: https://limonchiikk999-dotcom.github.io/CLUB-91-ROYAL/

## Important limitations

This is an educational demo, not financial advice or a promise of performance. Public exchange APIs can be rate-limited or unavailable. The browser must remain open and connected for live updates and automatic demo stop/target monitoring. The simulator is not an exchange execution engine. Backtesting, order-book reconstruction, derivatives aggregation, calibrated probabilities and a trained AI model are not implemented.
