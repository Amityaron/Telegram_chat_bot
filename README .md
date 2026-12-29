<div align="center">

# 📊 Telegram Finance Bot

### On-demand market screening with statistical Z-scores

A Python-based Telegram bot that retrieves historical market prices from Yahoo Finance, computes standardized price and momentum indicators, and delivers the results directly to a Telegram conversation.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Telegram](https://img.shields.io/badge/Telegram-Bot_API-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![Yahoo Finance](https://img.shields.io/badge/Market_Data-Yahoo_Finance-6001D2?style=flat-square)](https://finance.yahoo.com/)
[![pandas](https://img.shields.io/badge/pandas-Data_Analysis-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Render](https://img.shields.io/badge/Deployment-Render-46E3B7?style=flat-square&logo=render&logoColor=black)](https://telegram-chat-bot-51b5.onrender.com)

[Repository](https://github.com/Amityaron/Telegram_chat_bot) · [Render service URL](https://telegram-chat-bot-51b5.onrender.com) · [Commands](#telegram-commands) · [Statistical methodology](#statistical-methodology) · [Installation](#local-setup)

</div>

---

## Overview

Financial markets contain thousands of instruments, making it time-consuming to manually compare how unusual their current prices and recent movements are. This project automates that workflow through a simple command-driven Telegram interface.

Instead of opening a separate chart for each stock or ETF, a user can submit a list of ticker symbols and receive a standardized, ranked table. The application combines market-data retrieval, data preprocessing, statistical feature engineering and bot integration in a lightweight Python service.

### Core capabilities

- **On-demand screening** — request a predefined watchlist or supply custom Yahoo Finance ticker symbols.
- **Single-instrument analysis** — retrieve the latest available close and two Z-scores for a selected ticker.
- **Statistical normalization** — compare an instrument's price level and 22-observation absolute price movement against its own history.
- **Cross-sectional ranking** — sort the watchlist by `Price_Z` in ascending order.
- **Fault isolation** — report unavailable or invalid ticker results without discarding valid results in the same request.
- **Telegram integration** — asynchronous command handlers, Hebrew user messages, and HTML-formatted replies.

> The bot is a descriptive quantitative screening tool, not a trading system, price forecast, or broker integration. It does not execute orders or send automated alerts.

## System architecture

<p align="center">
  <img src="assets/architecture.png" alt="Architecture of the Telegram Finance Bot, from user command and Telegram API through Python, Yahoo Finance, preprocessing, statistical indicators and formatted response." width="100%">
</p>

The application runs as a single Python process. Telegram is the user-facing interface, Yahoo Finance supplies historical market data, pandas and NumPy support the calculations, and the bot formats the results before returning them through Telegram.

### End-to-end data flow

```mermaid
flowchart TD
    U["User in Telegram"] --> T["Telegram Bot API"]
    T -->|"Incoming updates via long polling"| APP["Python application"]
    APP --> CMD{"CommandHandler"}
    CMD -->|"/start"| HELP["Help and command examples"]
    CMD -->|"/stock TICKER"| SINGLE["Normalize one ticker"]
    CMD -->|"/table"| LIST["Default watchlist or supplied tickers"]
    SINGLE --> CALC["calculate_ticker_stats"]
    LIST --> BUILD["build_stats_table"]
    BUILD -->|"For each ticker"| CALC
    CALC -->|"yf.download, 120 calendar days"| YF["Yahoo Finance"]
    YF --> CLOSE["get_close_series"]
    CLOSE --> CHECK{"At least 44 valid closes?"}
    CHECK -->|Yes| Z["Calculate Price, Price_Z, Diff_Z"]
    CHECK -->|No| ERR["Handle ticker error"]
    Z --> RESPONSE{"Response type"}
    ERR --> RESPONSE
    RESPONSE -->|Table| FORMAT["Sort results, format HTML table and errors"]
    RESPONSE -->|Single ticker| STOCK["Format individual analysis or error"]
    FORMAT --> LONG["send_long_message"]
    HELP --> REPLY["Telegram reply"]
    LONG --> REPLY
    STOCK --> REPLY
    REPLY --> U
```

### How the components work together

| Layer | Function | Responsibility |
|:--|:--|:--|
| Configuration | `load_dotenv()`, `os.getenv()` | Load the bot token from the environment; fail early if missing. |
| Application | `main()` | Build the Telegram application, register three command handlers and start long polling. |
| Input routing | `start()`, `table_command()`, `stock_command()` | Interpret commands and arguments, display help or initiate analysis. |
| Market data | `calculate_ticker_stats()` | Normalize symbols, request price history from Yahoo Finance and calculate indicators. |
| Preprocessing | `get_close_series()` | Extract the Close column, handle regular/MultiIndex layouts, convert to numeric and drop missing values. |
| Batch processing | `build_stats_table()` | Process tickers sequentially, collect errors, construct a DataFrame and rank by price Z-score. |
| Presentation | `dataframe_to_telegram_text()` | Format successful rows with `tabulate`, escape HTML and list errors separately. |
| Delivery | `send_long_message()` | Reply in HTML mode; attempt to split long messages into 3,900-character chunks. |

## Telegram commands

| Command | Example | Result |
|:--|:--|:--|
| `/start` | `/start` | Hebrew introduction describing available commands and indicators. |
| `/table` | `/table` | Screen the default 16-symbol watchlist. |
| `/table <tickers>` | `/table NVDA QQQ SMH GLD BTC-USD` | Screen a custom space-separated list of ticker symbols. |
| `/stock <ticker>` | `/stock NVDA` | Show the latest close and both Z-scores for NVDA. |

Tickers are stripped of surrounding whitespace and converted to uppercase. When `/stock` has no argument, the bot returns an example command; if several arguments are supplied, it analyzes the first.

### Example output

<p align="center">
  <img src="assets/example-response.png" alt="Illustrative Telegram command and a ranked response table with ticker, price, price Z-score and difference Z-score columns." width="100%">
</p>

*Illustrative mockup with synthetic numbers; the actual bot returns a monospace text table in Telegram, not an image or live dashboard.*

<p align="center">
  <img src="z_score_bot.jpeg" alt="Actual Telegram screenshot of Z_Score_bot responding to the /table command with a ranked Finance Z-Score Table." width="420">
</p>

*Actual screenshot of the Telegram bot responding to the default watchlist command.*

<details>
<summary><strong>Default watchlist (expand)</strong></summary>

```text
UGL  USD  QLD  LUMI.TA  ROM  BTC-USD  SSO  UWM
URSP UYG  TA35.TA  SVIX  NVDA  META  MU  TSM
```

The source constant is named `DEFAULT_ETFS`, although it includes equities, an index and cryptocurrency as well as ETFs. Availability depends on Yahoo Finance's symbol coverage.

</details>

## Statistical methodology

For an instrument, let $P_t$ denote its latest available daily close and $P_{t-k}$ the close $k$ observations earlier.

The bot requests the preceding **120 calendar days** of price history with `auto_adjust=False`, extracts numeric valid closes, and requires at least **44 observations** before producing both indicators.

The code uses observations rather than a market-calendar library: 22 observations usually approximate one trading month for equities, but for continuously traded assets such as cryptocurrency this corresponds to a different calendar duration.

### 1. Latest close

$$
\text{Price}=P_t
$$

The latest non-missing value of the returned **Close** series, rounded to two decimals. Because data are downloaded daily and not streamed, this should not be treated as a guaranteed real-time quote. Prices are in their source units/currency and are not converted to a common currency.

### 2. Price Z-score — current price level

Define the mean and sample standard deviation of the most recent 22 observations:

$$
\mu_{P,22}=\frac{1}{22}\sum_{i=0}^{21}P_{t-i}
$$

$$
s_{P,22}=\sqrt{\frac{1}{21}\sum_{i=0}^{21}(P_{t-i}-\mu_{P,22})^2}
$$

Then:

$$
\boxed{Z_{\text{Price}}=\frac{P_t-\mu_{P,22}}{s_{P,22}}}
$$

The latest close is included in the 22-observation reference window. The statistic measures how far that close is above or below the recent average in sample-standard-deviation units.

### 3. Difference Z-score — recent absolute price movement

First calculate a 22-observation absolute price difference for each valid historical observation:

$$
D_i=P_i-P_{i-22}
$$

Let $\bar D$ and $s_D$ be the mean and sample standard deviation of **all valid 22-observation differences within the downloaded sample**. The latest value is included in this reference distribution.

$$
\boxed{Z_{\text{Diff}}=\frac{D_t-\bar D}{s_D}}
$$

Unlike `Price_Z`, which uses only the most recent 22 closes for its baseline, `Diff_Z` standardizes the latest 22-observation difference against the full available difference sample. This is an **absolute price difference**, not a percentage return, log return, or daily-return Z-score.

The two metrics answer distinct questions:

| Indicator | Reference distribution | Interpretation |
|:--|:--|:--|
| `Price_Z` | Latest 22 closing prices | Is the latest price unusually high or low relative to its recent price level? |
| `Diff_Z` | All valid 22-observation price differences in the sample | Is the latest 22-observation movement unusual relative to previous such movements? |

When a computed standard deviation is exactly zero, the implementation assigns a Z-score of zero instead of dividing by zero. Both Z-scores are rounded to two decimals.

### 4. Interpreting the output

| Z-score | Descriptive interpretation |
|:--:|:--|
| Negative | Below the relevant sample mean |
| Near zero | Close to the relevant sample mean |
| Positive | Above the relevant sample mean |
| Large absolute value | Further from the reference mean in standardized units |

A negative Z-score does not establish that a security is undervalued or will recover. Standardization does not make the scores normally distributed; overlapping differences, short samples, nonstationary price levels and corporate actions may affect the results. No model-based probabilities, p-values or predictive backtests are implemented.

## Technology stack

| Technology | Purpose |
|:--|:--|
| Python | Core service and business logic |
| `python-telegram-bot` | Telegram application, command handling, long polling and replies |
| `yfinance` | Historical Yahoo Finance data retrieval |
| `pandas` | Series/DataFrame processing, rolling-window summaries and sorting |
| `numpy` | Numerical support and missing-value representation |
| `tabulate` | Readable monospace table formatting |
| `python-dotenv` | Load configuration from a local environment file |
| Python standard library | Environment access, HTML escaping, typing and logging |
| Render | Provided hosted service URL |

## Repository structure

The original project keeps its application logic in one main Python module.

```text
Telegram_chat_bot/
├── telegram_bot.py     # Configuration, data pipeline, calculations and Telegram handlers
├── requirements.txt    # Six Python dependencies (currently unpinned)
├── .env               # Local configuration file — do not publish real credentials
└── README.md           # Project documentation
```

The documentation package also includes `assets/architecture.png` and `assets/example-response.png`; add the `assets/` directory alongside this README when publishing it to GitHub.

## Local setup

### Prerequisites

- Python 3 and a compatible version of the dependencies
- Internet access for Yahoo Finance and Telegram
- A Telegram bot token, created privately using [@BotFather](https://t.me/BotFather)

### 1. Clone and create a virtual environment

```bash
git clone https://github.com/Amityaron/Telegram_chat_bot.git
cd Telegram_chat_bot

python -m venv .venv
```

Activate the environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Configure credentials

Create a private local `.env` file with the exact case-sensitive variable name expected by the code:

```dotenv
Telegram_API_KEY=your_token_here
```

Alternatively, set `Telegram_API_KEY` as an environment variable in your runtime environment.

> **Security:** The public repository currently tracks a file named `.env`. Its contents are deliberately not reproduced here. If a valid token has ever been committed, revoke/rotate it through BotFather, remove the exposed file from Git history as appropriate, and add `.env` to `.gitignore`. A safe public example can be named `.env.example` and contain only a placeholder. Adding `.gitignore` alone will not remove previously tracked content.

### 4. Run the bot

```bash
python telegram_bot.py
```

The application prints a startup message after registering handlers. Open your bot in Telegram and send `/start`, then try `/stock NVDA` or `/table`.

## Cloud deployment — Render

The project owner provided this Render service URL:

**[telegram-chat-bot-51b5.onrender.com](https://telegram-chat-bot-51b5.onrender.com)**

The application source uses `app.run_polling()` to receive updates from Telegram. It does not implement an HTTP server, a health endpoint, a webhook route, or a browser-based dashboard.

A Render deployment suitable for the current code would use a Python process with the following settings (the actual private Render configuration has not been inspected):

| Setting | Suggested value |
|:--|:--|
| Build command | `pip install -r requirements.txt` |
| Start command | `python telegram_bot.py` |
| Environment secret | `Telegram_API_KEY` |
| Service type | Background Worker or equivalent persistent worker for polling |

```mermaid
flowchart LR
  GH["GitHub repository"] -->|"Build & deploy (suggested configuration)"| R["Render worker"]
  ENV["Private environment variable"] --> R
  R <-->|"Telegram polling / replies"| TG["Telegram Bot API"]
  R <-->|"Price history requests"| YF["Yahoo Finance"]
  TG <-->|"Chat commands / results"| USER["Telegram user"]
```

**Deployment verification:** the public Render URL was opened during documentation review on 29 December 2026. It displayed the Render application-loading/service-waking screen. That does not establish that the Telegram worker is functioning. The actual Telegram bot handle and live command responses were not available for testing. A polling worker generally does not need a public HTTP UI; if configured as a Render Web Service, the current source would need an HTTP listener or a different service type.

## Reliability and current limitations

- A missing token stops startup; empty/missing Close data and insufficient history raise understandable errors.
- Invalid or unavailable symbols are isolated inside batch requests; successful rows can still be displayed.
- Telegram output is HTML-escaped. However, the 3,900-character splitter can cut through HTML tags or entities; splitting should be made HTML-aware before relying on very large watchlists.
- Yahoo Finance calls run synchronously inside asynchronous command handlers, and batch downloads are sequential. Slow data requests can delay other messages.
- Dependencies are not pinned. Repeatable deployment would benefit from tested versions and automated tests.
- No persistent storage, cache, HTTP routes, authentication/allowlist, or rate limiting are implemented in the reviewed code. Consider access control and request limits before widespread public use.
- The prices use the unadjusted Close field. Splits, distributions, data gaps, 22-observation overlap and market-calendar differences can distort comparisons.

## Potential next steps

These are improvement ideas, not features the current code already provides:

- Cache ticker histories and add bounded concurrency for faster multi-symbol scans.
- Add configurable lookback windows and optional percentage-return or volatility-adjusted indicators.
- Add an HTML-safe Telegram message paginator and automated tests for missing data, zero variance and MultiIndex inputs.
- Add deployment health monitoring, structured logs and token-management safeguards.
- Build a separate backtesting module to test whether the descriptive indicators have predictive value.

## Author

**Amit Yaron** — Data Scientist / Quantitative Researcher

[GitHub profile](https://github.com/Amityaron) · [Project repository](https://github.com/Amityaron/Telegram_chat_bot)

---

<div align="center">

Built with Python, Telegram and statistical market-data analysis.

</div>
