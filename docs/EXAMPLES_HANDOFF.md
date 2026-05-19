# OpenAlgo Examples — Implementation Handoff

This document is a deep walkthrough of every implementation in `examples/python/`
and `strategies/examples/`. It exists so a fresh contributor (human or agent) can
pick up any example, understand what it teaches, what SDK surface it uses, and
which patterns are reusable elsewhere.

Source of truth: the `openalgo` Python SDK is published on PyPI
([`openalgo`](https://pypi.org/project/openalgo/)) and pinned in
`pyproject.toml`. All examples connect to a **locally running** OpenAlgo server
(`http://127.0.0.1:5000` REST, `ws://127.0.0.1:8765` WebSocket). The API key is
generated from `/apikey` in the OpenAlgo UI and is **per-deployment** — every
example here has a placeholder key that must be swapped.

---

## 0. SDK surface at a glance

Every example begins with the same pattern:

```python
from openalgo import api
client = api(
    api_key="...",
    host="http://127.0.0.1:5000",
    ws_url="ws://127.0.0.1:8765",  # only needed for WebSocket examples
)
```

The `api` object exposes three categories of methods. Cross-referencing each
method with the examples that demonstrate it:

### REST — Market data
| Method | Demonstrated in |
| --- | --- |
| `client.quotes(symbol, exchange)` | `quote_example.py`, `placing ATM order.py`, `straddle_scheduler.py`, `whatsapp_quote_alert.ipynb` |
| `client.multiquotes(symbols=[...])` | `multiquotes_example.py`, `heatmap.py` |
| `client.history(symbol, exchange, interval, start_date, end_date, source="db")` | `ema_crossover.py`, `supertrend.py`, `backtesting_vectorbt.py`, `plotting candles.py`, `william vix fix.py`, `seasonality.py`, `cagr_heatmap.py`, `ytd_gainers_losers.py`, `ytd_heatmap.py`, `data.ipynb` |
| `client.interval()` | `data.ipynb` (lists supported intervals) |
| `client.expiry(symbol, exchange, instrumenttype, strike_count?)` | `expiry_dates.py`, `optionchain_example.py`, `flask_optionchain.py` |
| `client.optionchain(underlying, exchange, expiry_date, strike_count)` | `optionchain_example.py`, `flask_optionchain.py`, `Nifty OI Charts.py` |
| `client.margin(positions=[...])` | `margin_example.ipynb` |

### REST — Orders & account
| Method | Demonstrated in |
| --- | --- |
| `client.placeorder(strategy, symbol, exchange, action, price_type, product, quantity, price?, trigger_price?)` | `stoploss_example.py`, `stoploss_target_example.py`, `straddle_with_stops.py`, `emacrossover_strategy_python.py`, `strategies/examples/simple_ema_strategy.py` |
| `client.placesmartorder(strategy, symbol, action, exchange, price_type, product, quantity, position_size)` | `ema_crossover.py`, `supertrend.py`, `strategies/examples/simple_ema_strategy.py` |
| `client.optionsorder(strategy, underlying, exchange, expiry_date, offset, option_type, action, quantity, pricetype, product, splitsize)` | `placing ATM order.py` |
| `client.optionsmultiorder(strategy, underlying, exchange, legs=[...])` | `straddle_scheduler.py`, `straddle_with_stops.py` |
| `client.orderstatus(order_id, strategy)` | `stoploss_example.py`, `stoploss_target_example.py`, `straddle_with_stops.py`, `emacrossover_strategy_python.py` |

### WebSocket — Streaming
| Method | Demonstrated in |
| --- | --- |
| `client.connect()` / `client.disconnect()` | every WebSocket example |
| `client.subscribe_quote(instruments, on_data_received)` / `get_quotes()` / `unsubscribe_quote` | `quote_example.py` |
| `client.subscribe_ltp(instruments, on_data_received)` / `get_ltp()` / `unsubscribe_ltp` | `ltp_example.py`, `stoploss_example.py`, `stoploss_target_example.py`, `emacrossover_strategy_python.py`, `test_2340_symbols.py` |
| `client.subscribe_depth(instruments, on_data_received)` / `get_depth()` / `unsubscribe_depth` | `depth_example.py` (5-level), `depth_20_example.py` (`:20` suffix), `depth_50_example.py` (`:50` TBT suffix) |

### Notifications & strategy webhooks
| Method | Demonstrated in |
| --- | --- |
| `client.whatsapp(text, to=?)` | `whatsapp_quote_alert.ipynb` |
| `Strategy(host_url, webhook_id).strategyorder(symbol, action, qty?)` | `webhook.ipynb` |

### Indicator library
The SDK ships `openalgo.ta`:
| Function | Demonstrated in |
| --- | --- |
| `ta.rsi(close, period)` | `plotting candles.py` |
| `ta.bbands(close, period, std_dev)` → `(upper, middle, lower)` | `plotting candles.py` |
| `ta.sma(series, period)` | `william vix fix.py` |
| `ta.stdev(series, period)` | `william vix fix.py` |
| `ta.highest(series, lookback)` / `ta.lowest(series, lookback)` | `william vix fix.py` |

---

## 1. Streaming examples (WebSocket)

### `quote_example.py` — Full quote feed
Subscribes to NIFTY index, INFY, TCS via `subscribe_quote`. Demonstrates the
**callback + polling** dual pattern: the same data is delivered to
`on_data_received(data)` _and_ buffered for `client.get_quotes()` polling. The
script polls every 0.5s for 100 iterations, then `unsubscribe_quote` and
`disconnect`. Pattern used by every other WebSocket example.

### `ltp_example.py` — LTP-only feed
Like quote but only Last Traded Price. The instrument list shows a Python
gotcha: the dict literal `{"exchange": "NSE", "symbol": "TCS", "exchange": "NSE", "symbol": "INFY"}`
only keeps INFY because duplicate keys overwrite — this is a bug in the example,
real code should use a list of separate dicts.

### `depth_example.py` / `depth_20_example.py` / `depth_50_example.py` — Market depth
Three tiers of depth, gated by broker support:
- **5-level** (default): `{"exchange": "NSE", "symbol": "TCS"}`
- **20-level** (Dhan NSE/NFO): suffix the symbol with `:20` → `"TCS:20"`
- **50-level TBT** (Fyers): suffix with `:50` → `"TCS:50"`

The 20/50 examples add a `time.sleep(3)` after subscribe — TBT feeds take longer
to handshake. They also enable `logging.INFO` to surface the underlying socket
trace, useful when a broker doesn't support a depth tier.

### `test_2340_symbols.py` — Connection-pool stress test
Subscribes to 2,340 NSE symbols (loaded from `NSE_SYMBOLS.csv`) in batches of
100, sleeping 0.3s between batches. The script proves all subscriptions reuse a
**single** WebSocket connection by comparing `id(client.ws)` before and after.
The 100-symbol batch size matches the OpenAlgo websocket proxy's per-symbol
throttle, and the `MAX_SYMBOLS_PER_WEBSOCKET × MAX_WEBSOCKET_CONNECTIONS` limit
(default 1000×3 = 3000) is large enough for this 2,340-symbol case.
Tracks `stats["updates"]` and `stats["symbols_with_data"]` behind a lock to
report fan-out rate after 30s.

### `multiquotes_example.py` — Batch REST quotes
Synchronous alternative for when you need a snapshot of many symbols without
opening a WebSocket. Returns `response["results"]` — a list of
`{symbol, exchange, data: {ltp, prev_close, ...}}` entries.

---

## 2. Historical data & analytics

### `data.ipynb` — Foundational history call
Two cells: `interval="1m"` (returns ~2,625 rows for 10 days) and `interval="D"`
(daily, 7 rows). `client.history()` returns a `pandas.DataFrame` directly with
`timestamp` as the index, columns `open/high/low/close/volume/oi`, timezone
`Asia/Kolkata`. Third cell shows `client.interval()` listing every supported
interval string: seconds, `1m..60m`, `1h..4h`, `D`, `W`, `M`.

### `seasonality.py` — TradingView-style monthly returns heatmap
Pulls daily history for ICICIBANK from 2015, resamples to month-end close
(`monthly = df["close"].resample("ME").last()`), drops the incomplete current
month, then builds a `year × month` matrix of monthly % returns. Renders a
Plotly `go.Table` with custom cell colors:
- `calc_cell_color(value, cutoff=10)` — opacity [0.1, 0.5] interpolated by
  `|value| / cutoff`, green for positive, red for negative (TradingView's
  `#089981` / `#F23745`).
- `calc_pos_pct_color(value, cutoff=50)` — same gradient but centered at 50%
  for the "% of positive months" footer row.
Adds Avgs / StDev / Pos% summary rows beneath the year grid.

### `cagr_heatmap.py` — 1Y / 3Y / 5Y CAGR for NIFTY 50
Trading-day-aware CAGR matching TradingView: uses
`get_price_by_trading_days(df, bars_back)` with `TRADING_DAYS_PER_YEAR = 252`
to avoid calendar-day skew (weekends/holidays). For each of 50 symbols:
1. `client.history(..., interval="D")` for 6 years (1-year buffer).
2. Compute `price_now`, `price_1y` (252 bars back), `price_3y`, `price_5y`.
3. `calc_cagr(start, end, years) = ((end/start)^(1/years) - 1) * 100`.
4. Plot three separate 10×5 heatmaps via `px.imshow` with
   `color_continuous_scale="RdYlGn"`, sorted gainers→losers.

### `heatmap.py` — Live intraday % change heatmap
Same 10×5 grid as `cagr_heatmap.py` but for *today's* % change. Uses
`client.multiquotes()` for a single batched REST call, computes
`(ltp - prev_close) / prev_close * 100`, sorts gainers→losers, writes to PNG
via `fig.write_image("nifty50_heatmap.png", scale=2)`. Templates: `plotly_dark`.

### `ytd_gainers_losers.py` / `ytd_heatmap.py` — Year-to-date returns
Both lock the baseline to `2025-12-31` close (calendar year boundary) and
compute returns vs latest close. The critical difference from `heatmap.py` is
**`source="db"`** in the `client.history()` call — this hits the local
Historify DuckDB at `db/historify.duckdb` instead of going to the broker,
which is faster, free of rate limits, and works after market hours. Symbols
without a 2025-12-31 close are reported as skipped.

### `plotting candles.py` — RELIANCE candlestick + Bollinger Bands + RSI
20-day, 5-minute chart. Pattern is generic and reused across other plot
examples:
1. Fetch via `client.history(...)`.
2. Compute indicators via `openalgo.ta` (`ta.rsi`, `ta.bbands`).
3. Convert datetime index to **category x-axis** strings (`"%d-%b<br>%H:%M"`)
   — Plotly requirement to avoid gaps for non-trading hours.
4. `make_subplots(rows=2, cols=1, row_heights=[0.75, 0.25])` with shared x-axis.
5. Candles green `#26a69a` / red `#ef5350`; BB filled translucent band; RSI
   with horizontal lines at 30/50/70.
6. Save HTML + show.

### `william vix fix.py` — CM Williams VIX Fix indicator
NIFTY daily, 200 days. Implements the Pine Script v3 indicator faithfully:
- `wvf = (highest(close, 22) - low) / highest(close, 22) * 100`
- Bollinger Band on WVF with `BB_LENGTH=20`, `BB_MULT=2.0`.
- Percentile range: `range_high = highest(wvf, 50) * 0.85`,
  `range_low = lowest(wvf, 50) * 1.01`.
- Color signal: `wvf >= upper_band OR wvf >= range_high` → lime (volatility
  spike, contrarian buy), else gray.

Renders candlestick on top, WVF histogram on bottom with band + percentile
overlay.

### `backtesting_vectorbt.py` — Full EMA-crossover backtest
Uses **VectorBT** for vectorized backtesting of a 10/20 EMA crossover on SBIN
15m bars over 1 year, with `source="db"`:
1. `vbt.MA.run(close, FAST_EMA, ewm=True)` for both EMAs.
2. `fast_ema.ma_crossed_above(slow_ema)` / `ma_crossed_below()` for signals.
3. `vbt.Portfolio.from_signals(close, entries, exits, direction="longonly",
   size=0.5, size_type="percent", fees=0.0011, init_cash=100_000, freq="5min")`.
4. `portfolio.stats()` for the Sharpe/drawdown/win-rate summary.
5. `portfolio.trades.records_readable` for trade ledger.
6. Three-row Plotly: candles+EMAs+signal markers, equity curve, drawdown.

Important `freq="5min"` argument is what VectorBT uses to annualize
return/Sharpe — must match the candle interval.

---

## 3. Strategies (live trading bots)

### `ema_crossover.py` — Polling EMA crossover (minimal)
Loops every 15s:
1. `client.history(BHEL 1m, last 7 days)` — refetched every cycle, simplest possible.
2. Compute EMAs via `close.ewm(span=N, adjust=False).mean()`.
3. Check crossover on `iloc[-2]` (the **last completed** candle — never
   `iloc[-1]` which is a partial in-progress candle).
4. `placesmartorder(... position_size=position)` — `position_size` is the
   **desired net position** (signed). The smart-order engine computes the
   delta vs current position and only sends the difference, so a flip from
   `+1` to `-1` becomes a single SELL 2 order, not SELL 1 then SELL 1 again.

### `supertrend.py` — Polling Supertrend
Same skeleton as `ema_crossover.py`, but with hand-rolled Supertrend
(ATR via EWM, alternating between final upper/lower band tracking based on
previous trend direction). `longentry` and `shortentry` are calculated as
`(is_uptrend.iloc[-2] AND NOT is_uptrend.iloc[-3])` to detect the flip on
the last-completed candle. Trade RELIANCE 1m / MIS.

### `emacrossover_strategy_python.py` — Production EMA bot
The reference implementation for a *real* bot:
- **Env-driven config**: every parameter (`SYMBOL`, `EXCHANGE`, `STOPLOSS`,
  `TARGET`, `LOOKBACK_DAYS`, `TRADE_DIRECTION`, ...) read from env vars with
  sensible defaults. When launched via OpenAlgo's `/python` runner,
  `OPENALGO_API_KEY` is injected per-strategy, `OPENALGO_STRATEGY_EXCHANGE`
  comes from the strategy's exchange config, and `STRATEGY_ID` / `STRATEGY_NAME`
  are populated for log/order tagging. `HOST_SERVER` and `WEBSOCKET_URL`
  inherit from OpenAlgo's `.env`.
- **Two-thread architecture**: `ConfigurableEMABot` runs `websocket_thread`
  (LTP monitor → immediate SL/Target exit) and `strategy_thread` (signal
  detection on historical bars) concurrently. SL/Target exits run in a
  third spawned thread so the WebSocket callback never blocks.
- **`exit_in_progress` flag** prevents double-exits when a tick races between
  threads.
- **`get_executed_price(order_id)`** polls `orderstatus` up to 5 times with
  2s sleep until the order is `complete`, then reads `average_price`.
- **`TRADE_DIRECTION = "LONG" | "SHORT" | "BOTH"`** filters which signals
  actually fire orders.
- On `KeyboardInterrupt`, closes any open position before joining threads.

### `strategies/examples/simple_ema_strategy.py` — Platform-runner stub
Stripped-down `ema_crossover.py` that reads `OPENALGO_API_KEY`, `HOST_SERVER`,
and `WEBSOCKET_URL` from environment (set by OpenAlgo's `/python` runner per
strategy). Trades NHPC. Demonstrates the **minimum** changes needed to take
a local script and make it run under the platform's strategy host with
APScheduler/process isolation.

### `stoploss_example.py` — Single-trigger LTP-based SL
1. Place market BUY on `GOLDPETAL30JUN25FUT` MCX.
2. Poll `orderstatus` for up to 20s until `order_status == "complete"`,
   read `price` (the fill).
3. Compute `stoploss_price = entry - STOPLOSS_BUFFER`.
4. `subscribe_ltp` and exit when `ltp <= stoploss_price`. `ltp_hit` flag
   guards against multiple exits.

### `stoploss_target_example.py` — SL + Target with WebSocket
CRUDEOIL MCX. Buy entry → fetch `average_price` from order status → compute
both SL (`entry - 3`) and Target (`entry + 3`) → WebSocket LTP monitor exits
on either side. Status line uses `\r` carriage return to update in place.
Note `position_active = False` is set after exit so the `while position_active`
main loop terminates.

### `straddle_scheduler.py` — Scheduled short straddle
**APScheduler** `BackgroundScheduler(timezone=Asia/Kolkata)` cron-triggered
at 09:20 IST Mon-Sun. Uses `client.optionsmultiorder(...)` with two legs:
- `offset="ATM", option_type="CE", action="SELL"`
- `offset="ATM", option_type="PE", action="SELL"`

`offset` is the relative strike spec — `ATM`, `OTM1..OTMn`, `ITM1..ITMn`.
The OpenAlgo backend resolves it to a concrete strike at execution time
using current spot. `placing ATM order.py` uses the single-leg variant
`client.optionsorder(..., offset="OTM2")`.

### `straddle_with_stops.py` — Straddle + per-leg SL-LIMIT
Builds on `straddle_scheduler.py`:
1. Same `optionsmultiorder` entry. Extract `entry["results"][0/1]` for CE/PE
   leg IDs and concrete symbols (the backend resolved them).
2. `time.sleep(5)`, then `orderstatus` each leg → `average_price`.
3. Compute 30% SL trigger per leg (`average_price * 1.30` for short).
4. `placeorder(price_type="SL", price=trigger+2, trigger_price=trigger)` —
   that's stop-loss LIMIT (broker holds the trigger; on touch, sends a LIMIT
   at `price`). Use `"SL-M"` for stop-loss MARKET.

### `placing ATM order.py` — Single-leg options entry
Reference for `client.optionsorder()` — note `offset="OTM2"` (not ATM despite
the filename) and the `splitsize=0` parameter (positive int splits the order
into multiple smaller child orders to avoid freeze quantity).

---

## 4. Options analytics

### `expiry_dates.py` — Categorize NIFTY expiries
Calls `client.expiry(symbol="NIFTY", exchange="NFO", instrumenttype="options")`,
which returns `data: [list of expiry strings]`. Parses each via multiple
`strptime` format candidates (`%d-%b-%y`, `%d%b%y`, etc.), sorts chronologically,
then bins:
- For `expirytype="weekly"`: `current_week` (idx 0), `next_week` (idx 1),
  `current_month` (last expiry in current calendar month), `next_month`.
- For `expirytype="monthly"`: `current_month`, `next_month`, `far_month`.

This logic mirrors AlgoMirror's Strategy Executor — reusable as-is in any
options strategy that needs symbolic expiry references like "always trade
next-week expiry".

### `optionchain_example.py` — Print formatted chain
Fetches expiry list, then `client.optionchain(underlying, exchange,
expiry_date, strike_count=5)`. Returns:
```python
{
  "status": "success",
  "underlying_ltp": 25287.30,
  "atm_strike": 25300,
  "chain": [
    {"strike": 25200, "ce": {"ltp": 145.6, "label": "ITM2", ...}, "pe": {...}},
    ...
  ]
}
```
The `label` field is `ATM | ITM1..N | OTM1..N`, useful for display formatting.

### `flask_optionchain.py` — Web UI for option chain
Standalone Flask app (port 5001) wrapping `client.optionchain()` with a
DaisyUI + Tailwind dark theme. `option_color(label)` maps the label to CSS
classes (yellow for ATM, green-tint for ITM, red-tint for OTM). Two query
params control the view: `?expiry=...&count=N`. Demonstrates how to embed
OpenAlgo data into a custom dashboard without modifying the platform itself.

### `Nifty OI Charts.py` — OI histogram, side-by-side bars
Pulls NIFTY 27JAN26 chain with `strike_count=40`, filters to 100-point
strikes only (`int(strike) % 100 == 0`), converts OI from contracts to lots
(`oi // 75`). Renders side-by-side green CE bars and red PE bars
(`barmode="group"`), dashed vertical line at ATM, PCR (Put/Call Ratio)
annotation, prints top-5 CE (resistance) and top-5 PE (support) strikes to
console. White background variant — most other plot examples use `plotly_dark`.

### `NiftyOI.ipynb` — Async batched OI fetcher
Older approach (the option chain endpoint didn't exist when this was written):
**simulate** a chain by quoting `RADIUS * 2 + 1` strikes × 2 (CE+PE) one
symbol at a time via `client.quotes()`. Uses `asyncio.gather` with
`asyncio.to_thread` to parallelize, batched at `BATCH_SIZE=10` per second to
respect the broker rate limit, with 1.2s backoff on 429s. Notebook detects
Jupyter via `IPython.get_ipython()` and uses `await _main()` directly there,
`asyncio.run(_main())` as a script. **Today, prefer
`client.optionchain()`** — the manual version is preserved here mostly as a
reference for the rate-limit batching pattern.

### `margin_example.ipynb` — Margin calculator
`client.margin(positions=[{symbol, exchange, action, product, pricetype,
quantity}, ...])` returns `total_margin_required`, `span_margin`,
`exposure_margin`. The notebook walks through six scenarios:
1. Single-leg long call.
2. Bull call spread (multi-leg — exposure-only since both legs are options).
3. Hedged futures (long FUT + protective long PE) — full SPAN+Exposure.
4. Iron condor (4 legs) — biggest margin example.
5. Equity intraday MIS — small margin (leverage applied).
6. Equity delivery CNC — full notional (no leverage).

The same payload schema is what `placeorder` uses; margin can therefore be
called as a dry-run before sending the live order.

---

## 5. Notifications & integration

### `whatsapp_quote_alert.ipynb` — Send formatted quote to WhatsApp
Prerequisites: pair a phone at `/whatsapp` in the UI, install
`openalgo>=1.0.50` (when `client.whatsapp()` was added). The method:
- `client.whatsapp(text)` → routes to the operator's own paired number.
- `client.whatsapp(text, to="919876543210")` → specific E.164 number.
- `client.whatsapp(text, to=["...", "..."])` → small broadcast, capped at 5
  numbers server-side as a WhatsApp ToS guardrail.

Returns `{"status": "success", "data": {"sent": ["..."], "failed": [],
"skipped": 0}}` (with `wait_for_delivery=True` default). WhatsApp markdown
(`*bold*`) renders on the recipient device. Use for fills, SL hits, daily
P&L summaries.

### `webhook.ipynb` — Strategy webhook orders
Different client class: `from openalgo import Strategy` (not `api`):
```python
client = Strategy(host_url="...", webhook_id="...")
client.strategyorder("RELIANCE", "BUY", 10)  # qty optional
```
The `webhook_id` comes from the OpenAlgo Strategies section
(`/strategy/<name>/webhook`). This is the same endpoint TradingView /
ChartInk / Amibroker hit — using it from Python lets you embed the
**strategy-mode** semantics (Long-only / Short-only / BOTH with directional
entry/exit interpretation) into your own scripts without re-implementing the
state machine.

---

## 6. Cross-cutting patterns

These show up across multiple examples and are worth internalizing.

### Always operate on the last *completed* candle
`signals.iloc[-2]` everywhere, never `iloc[-1]`. The most recent bar in a
live history pull is partial and will repaint.

### `client.history()` returns a DataFrame directly
Not a dict. The `isinstance(response, pd.DataFrame)` check appears in
`backtesting_vectorbt.py`, `plotting candles.py`, `william vix fix.py` as
defensive code, but in practice the SDK has been DataFrame-returning for a
long time.

### `source="db"` flag on history
Use whenever the data only needs to be **as fresh as the last Historify
download**. Avoids broker round-trips and rate limits. Required for
back-testing on years of intraday data. Examples: `backtesting_vectorbt.py`,
`ytd_gainers_losers.py`, `ytd_heatmap.py`.

### Plotly category x-axis for OHLC
Converting `df.index` to formatted strings via
`df.index.strftime("%d-%b<br>%H:%M").tolist()` and setting `type="category"`
on the x-axis is the standard trick to collapse non-trading gaps. Without
it, candles spread out over weekends and night sessions.

### Order-status polling for fill prices
Place → wait → poll `orderstatus(order_id, strategy)` until
`data.order_status == "complete"` → read `data.average_price` (or `price`
for the first fill). Reused in `stoploss_example.py`,
`stoploss_target_example.py`, `straddle_with_stops.py`,
`emacrossover_strategy_python.py`. The robust version retries 5×, handles
`rejected` / `cancelled` distinct from `pending`.

### `placesmartorder` vs `placeorder`
`placesmartorder(position_size=N)` takes a **desired net position**; the
backend reconciles against current holdings/positions and sends only the
delta. `placeorder(...)` is a raw order — the engine doesn't look at your
existing position. Use smart orders for state-machine strategies, raw
`placeorder` for entry/exit logic where you've already tracked state.

### APScheduler for IST cron triggers
`BackgroundScheduler(timezone=pytz.timezone("Asia/Kolkata"))` →
`scheduler.add_job(fn, trigger="cron", day_of_week="mon-fri", hour=9, minute=20)`.
The `pytz` timezone wrapper is what guarantees the IST mapping is correct
even on a server in a different timezone. `straddle_scheduler.py` and
`straddle_with_stops.py` show the pattern.

### WebSocket teardown discipline
Every WebSocket example pairs `subscribe_*` with `unsubscribe_*` and ends
with `client.disconnect()`. `try / finally` or
`with KeyboardInterrupt` blocks guarantee cleanup. Skipping `unsubscribe_*`
leaks server-side subscriptions until the connection itself drops.

### Connection pooling proof
`test_2340_symbols.py:73,86` — compare `id(client.ws)` before and after
batch subscriptions to confirm the SDK reuses one underlying socket. If
your custom code ever sees different IDs, you're accidentally constructing
two `api()` clients.

### Environment-variable driven config (platform-ready)
`emacrossover_strategy_python.py` and `strategies/examples/simple_ema_strategy.py`
both read every parameter from `os.getenv()` with defaults. This is the
contract that lets OpenAlgo's `/python` strategy runner launch the same
file in production: it injects `OPENALGO_API_KEY`, `OPENALGO_STRATEGY_EXCHANGE`,
`STRATEGY_ID`, `STRATEGY_NAME`, and reads `HOST_SERVER` / `WEBSOCKET_URL`
from the platform's own `.env`. **Hardcoding the API key in source means
the script can't be promoted to a platform strategy without an edit.**

---

## 7. Where to go next

- `docs/api/` — REST endpoint reference (request/response schemas).
- `docs/websocket-architecture.md` — internals of the unified WebSocket proxy
  the examples connect to.
- `docs/userguide/20-python-strategies/` — how `/python` runs strategies in
  isolated subprocesses with APScheduler and live logs.
- `docs/userguide/symbol-format/` — symbol grammar across exchanges (equity,
  F&O, currency, commodity, indices) used by every example.
- `broker/<broker>/plugin.json` — exchanges supported per broker (e.g.
  Zerodha supports `NCO` and `GLOBAL_INDEX`, most others don't).
- `services/` — the business-logic layer the SDK ultimately calls into;
  start here to understand what happens server-side after a `placeorder`.

---

## 8. Quick example index by intent

| I want to ... | Start with |
| --- | --- |
| ... fetch one quote / LTP / OHLC bar | `quote_example.py`, `ltp_example.py`, `data.ipynb` |
| ... batch-fetch many quotes | `multiquotes_example.py` |
| ... stream live market data | `quote_example.py`, `ltp_example.py`, `depth_example.py` |
| ... fetch market depth (5/20/50 level) | `depth_example.py`, `depth_20_example.py`, `depth_50_example.py` |
| ... place a simple stock order | `stoploss_example.py:place_entry_order()` |
| ... place an ATM/OTM option order | `placing ATM order.py` |
| ... place a multi-leg options strategy | `straddle_scheduler.py`, `straddle_with_stops.py` |
| ... add SL + Target to an open position | `stoploss_target_example.py` |
| ... build a polling-style live bot | `ema_crossover.py`, `supertrend.py` |
| ... build a production WS+thread live bot | `emacrossover_strategy_python.py` |
| ... write a strategy for the `/python` runner | `strategies/examples/simple_ema_strategy.py` |
| ... backtest a strategy | `backtesting_vectorbt.py` |
| ... compute Indian-market expiries (weekly/monthly) | `expiry_dates.py` |
| ... show an option chain | `optionchain_example.py`, `flask_optionchain.py` |
| ... visualize OI / PCR | `Nifty OI Charts.py`, `NiftyOI.ipynb` |
| ... build a TradingView-style heatmap | `heatmap.py`, `cagr_heatmap.py`, `ytd_heatmap.py`, `seasonality.py` |
| ... plot candles + indicators | `plotting candles.py`, `william vix fix.py` |
| ... compute margin before placing an order | `margin_example.ipynb` |
| ... send a WhatsApp alert | `whatsapp_quote_alert.ipynb` |
| ... fire a strategy webhook from Python | `webhook.ipynb` |
| ... stress-test the WebSocket layer | `test_2340_symbols.py` |
| ... embed OpenAlgo data in a Flask dashboard | `flask_optionchain.py` |
