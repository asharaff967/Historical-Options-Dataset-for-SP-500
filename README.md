# Historical Options Dataset for S&P 500 Stocks

A database that joins option quotes to verified earnings dates, company IDs that hold up over time, and real bid and ask prices, so option strategies around earnings can be backtested without the usual data errors.

**The main result:** a simple earnings trade that looks profitable in a naive backtest loses money once it is dated on the right day and filled at real prices.

Final project for FINTECH 590 Data Wrangling at Duke University, Fall 2026, by a team of four.

![Profit per event at midpoint prices, then after paying the bid ask spread](docs/figures/trade_cost_waterfall.png)

## What we built

A SQLite database covering 10 large S&P 500 stocks (AAPL, MSFT, JPM, XOM, JNJ, PG, KO, WMT, TSLA, META) and all 280 of their quarterly earnings announcements for fiscal 2018 to 2024.

| Table | What one row is | Rows |
| --- | --- | --- |
| `security` | A company | 10 |
| `security_links` | One ID and the dates it was valid | 69 |
| `earnings_events` | A company and fiscal quarter | 280 |
| `option_event_window` | An event and a trading day, 10 days either side | 5,880 |
| `option_quotes` | An option quote on one of those days | 423,084 |
| `option_event_straddle` | The same straddle priced on every day of the window | 5,880 |
| `stock_daily` | A company and trading day, 2004 to 2024 | 49,107 |

The database is not in this repository because it is derived from licensed WRDS data. The code, schema, tests and documentation are here.

## Results

We sold the at the money straddle the day before the market reacts to earnings and bought it back on the reaction day. Average profit per event, as a share of the option premium:

| | After the close, naive date | After the close, correct date | Before the open |
| --- | --- | --- | --- |
| Filled at the midpoint | +3.2% | -0.9% | +4.3% |
| Filled at real bid and ask | +1.4% | **-3.2%** | 0.0% |

* **The announcement date is often the wrong day.** When a company reports after the close, the stock moves 1.8% on the announcement date and 6.1% on the next trading day, when the market can react.
* **Trading costs decide the answer.** For companies that report before the open, the bid ask spread takes 4.3 points of premium, which is the whole profit.
* **Implied volatility falls once the news is out** in 96% of events. For companies that report after the close, it drops from 43.5% to 35.0% on average.
* **Joining on ticker breaks.** META traded as FB until 2022, so a ticker join finds only 11 of its 28 earnings events.

The [decision brief](docs/decision_brief.md) has the full analysis and the [demo notebook](notebooks/presentation_demo.ipynb) walks through it with charts.

## How we checked it

* Compustat and I/B/E/S agree on the announcement day for all 280 events, and SEC EDGAR filing times agree with the I/B/E/S time of day for all 280.
* An LLM read 335 earnings press releases as an independent check on dates and times. On a random sample of 30 checked by hand, it got the date right 30 times and the time of day 29 times. It could not tell the time of day for 135 releases, so it is used only as a cross check. Total API cost was $4.29.
* 116 automated tests pass. The build stops on duplicate keys, row counts that do not match, or records that point to an unknown company.

## Who built what

| | |
| --- | --- |
| **Abhinav Sharaff** | Repository and build setup, earnings dates from Compustat, I/B/E/S and EDGAR filings, the dated ID links, the SQLite database and schema, the OptionMetrics pulls, the straddle backtest and the demo notebook |
| **Loki** | CRSP stock data, S&P 500 membership, the stock history audit and loading the stock table |
| **Xueyun** | Press release download, LLM extraction and its hand check |
| **Nils** | The option quotes table, WRDS access checks, a clean rebuild from raw data, the datasheet and the decision brief |

We used AI coding tools throughout. The [AI log](docs/ai_log.md) records where they helped, where they got things wrong and how we caught it.

## Limits

* This is a pilot. Ten large, liquid stocks, so trading costs for smaller companies would be higher.
* All ten are in the index today, so companies that left it are not represented.
* Option data covers 10 trading days either side of each announcement, not every day.
* The straddle shows what dates and fill prices do to a backtest. It is not a recommended trade.

The [datasheet](docs/datasheet.md) covers sources, cleaning and limitations in full.

## Sources

| Source | Used for |
| --- | --- |
| OptionMetrics (WRDS) | Option bid and ask, implied volatility, stock prices around events |
| CRSP (WRDS) | Company identity, ticker history, index membership, daily stock data |
| Compustat and I/B/E/S (WRDS) | Earnings announcement dates and times |
| SEC EDGAR | Filing times and earnings press releases |

## Run it

You need Python 3.10 or newer, git, make, and a WRDS account with Duo. Run everything from the repo root.

1. `cp .env.example .env`, then fill in `WRDS_USERNAME` and `SEC_USER_AGENT` (your name and email).
2. `make install` creates `.venv` and installs the dependencies.
3. `make access` checks which WRDS tables your account can open.
4. Pull the raw data, in this order: `make integration-pull`, `make earnings-pull`, `make earnings-edgar`, `make stocks-pull`, `make options-pull`, `make options-straddle-pull`.
5. `make all` rebuilds every table and the database from the raw files, then runs the tests.

`make test` runs the tests alone and needs no WRDS account or data. Pulls never overwrite existing raw files. The stocks area has its own [guide](docs/stocks_pilot.md) and [history audit](docs/stocks_history_repro.md).

## Repository layout

```
src/
  common/        shared config, file helpers, WRDS connection, time helpers, access check
  earnings/      Compustat and I/B/E/S dates, EDGAR filings, LLM press release extraction
  integration/   dated ID links, database schema and build
  options/       OptionMetrics pulls, event window, straddle backtest
  stocks/        CRSP pulls, index membership, quality and history audits
tests/           pytest checks, one folder per area
docs/contracts/  columns and join keys for every table
docs/            datasheet, decision brief, AI log, figures
notebooks/       demo notebook and stock data notebooks
```

Each area has its own make targets in `src/<area>/area.mk`. CRSP `permno` is the hub key, and every other ID joins to it through the dates it was valid. The original course requirements are in [docs/course_brief.md](docs/course_brief.md).
