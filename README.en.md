# StockFollower (Taiwan Stock Tracker)

[繁體中文](README.md) | English

**Version: v0.1.0 (in development)**

A desktop tool for researching and following Taiwan stocks. Closing prices, daily bars, moving averages and reports cover stocks listed on the Taiwan Stock Exchange (TWSE) and the Taipei Exchange (TPEx), and the data source is chosen automatically from the stock code, for example `2330` or `6274`. The leaderboard currently covers TWSE stocks. Emerging-market stocks are not supported yet. The interface is mainly in Traditional Chinese.

> This tool is for organising information and supporting research only. It is not investment advice. Public data can be late, incomplete or revised, so check it yourself before using it.

## Quick start

Requires Python 3.11 or later.

```powershell
git clone https://github.com/smashcldew/stockfollower.git
cd stockfollower
py -m pip install -r requirements.txt
py -m stockfollower
```

If the `py` command is not available, use `python` instead.

On start, the program clears its own cache files (`twse_*.json` and `tpex_*.json` in `data/cache/`), then downloads data from the official public APIs when you search. The cache is reused while the program is open, and `Refresh cache` forces an update. TPEx historical volume is converted from the official unit of lots to shares, so its precision depends on the source.

## Database

Downloaded prices are saved to a SQLite database, `data/stockfollower.db`. It keeps growing and is not affected by clearing the cache at startup. The main tables are:

- `quotes`: daily quote summaries with `symbol`, `name`, `market`, `trade_date`, `close`, `change`, `change_percent`, `volume` and `industry`. The primary key is `(symbol, trade_date)`.
- `daily_bars`: full daily OHLC with `symbol`, `trade_date`, `open`, `high`, `low`, `close`, `volume` and `change`. The primary key is `(symbol, trade_date)`.

Only searching for a stock uses the database: it stores that day's quote and the whole range of daily bars, dated by the stock's last trading day. Leaderboard queries are not stored. Prices are kept as strings to preserve `Decimal` precision, and repeating a code and date overwrites the old row (upsert).

### Live data or database

A third table, `fetch_log`, records the last date each stock was fetched from the official API. A search uses it to pick the source:

- **First search for that stock today** (or `Refresh cache` is ticked): download from the official API, save to the database and update `fetch_log`. The status bar says the data was downloaded live.
- **Same stock again on the same day**: read from the database without going online. The status bar says the data came from the database.
- On a new day, the date in `fetch_log` no longer matches, so the API is called again.

Each stock is tracked separately. `PriceStore` in `stockfollower/storage.py` provides `record_fetch()`, `last_fetch()`, `prices_since()`, `latest_quote()`, `recent_prices()` and `saved_quotes()`.

## Interface

The left side (70%) is for single stocks. Enter a four-digit code and search to see a report, the latest close, KDJ crossover hints and embedded candlestick and KDJ charts. Charts can be sampled by day, week, month or year over a range of 1 to 24 months (3 by default).

The right side (30%) is the leaderboard, listing the top 20 by volume, gain or loss. Industries come from the [TWSE listed company data](https://openapi.twse.com.tw/v1/opendata/t187ap03_L), and choosing one shows the ranking for that industry only. Stocks without company data are shown as unclassified. If the industry data fails to download, an error is shown and you can search again.

The two sides keep their own results, cache options and status, so the leaderboard never overwrites a stock report or chart. The leaderboard scrolls sideways to show every column.

## Market dashboard

The market dashboard button opens a separate window with an overview of all TWSE stocks, using the market quotes already available:

- Cards at the top: stocks up, down and unchanged, stocks at the daily limit (approximated as ±9.9%), advance/decline ratio, average change, total volume and sample size.
- Bar chart below: average change by industry, strongest to weakest. Red means up and green means down, as is usual in Taiwan.

The figures come from `market_breadth()` and `industry_changes()` in `stockfollower/dashboard.py`, which are pure functions that can be tested. Charts automatically pick an available Chinese font such as Microsoft JhengHei.

## Built with

`Python` `Tkinter` `SQLite` `Matplotlib`

## Tests

```powershell
py -m pytest -q
```

## Next steps

- Connect licensed news sources and add summaries and sentiment analysis.
- Save watchlists and schedule updates.
- Build a web interface.
