# VibeTrader

A Solana memecoin and crypto trading system. Groq-hosted LLMs make the trade decisions; a rule-based risk layer
caps them; the system writes lessons from its own closed trades and feeds them back into later prompts.

> **Risk warning.** Most memecoins go to zero, and an LLM is not an edge by itself. Treat this as an experiment.
> Live mode signs real transactions from the wallet you give it. **Use a fresh burner wallet holding only money
> you can afford to lose.** Nothing here is financial advice.

## How it works

In autonomous mode (the default) the model runs the whole trading process on paper, records the result of every
trade and retunes its own settings. Switching to live trading is always a manual step.

1. **Scan.** Pull boosted and newly profiled Solana tokens from DexScreener, plus a watchlist the model maintains.
2. **Filter.** Drop tokens with low liquidity or volume, very young pairs, a high RugCheck risk score, or an
   extreme one-hour price move in either direction. The model can tune these thresholds, but only within fixed
   bounds.
3. **Screen.** One cheap model call picks which of the remaining tokens get a full analysis.
4. **Decide.** The entry model returns buy or skip, confidence, size, stop and target. Its prompt includes past
   lessons, the concepts built from them and win/loss statistics per feature bucket.
5. **Clamp.** The risk module caps every proposal: position size, share of pool liquidity, maximum open
   positions, daily loss cap and the live-mode caps.
6. **Manage.** Each tick, one call reviews all open positions and decides whether to hold or sell and where the
   stop and target sit (it can move a stop into profit). A hard stop and a maximum hold time always apply,
   whatever the model says.
7. **Reflect.** After each closed trade, a post-mortem is stored as a lesson. Similar lessons are grouped into
   concepts, and a lesson that relates to several concepts records a link ("synapse") between them. Relevant
   concepts are included in later decision prompts.
8. **Tune.** Every few closed trades the model reviews its results and changes its own settings (filters, sizing,
   confidence threshold, scan pace, exits, watchlist) within bounds, or pauses trading. Each change is logged with
   its reasoning in the strategy journal.
9. **Recover.** The engine resumes when the server restarts and restarts its loop after a crash.

"Learning" here means reflective memory fed back into prompts. No model is fine-tuned.

## Setup

Tested on Python 3.12.

```bash
python -m venv .venv
source .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install -r requirements-live.txt   # only needed for live trading
cp .env.example .env                   # Windows: copy .env.example .env; then set GROQ_API_KEY
python run.py
```

Open http://127.0.0.1:8000. Change the port with `PORT` in `.env` or `python run.py --port 5000`. On first run,
set the paper starting balance and press **Start**.

Values in `.env` take priority over shell environment variables, so a stale global `GROQ_API_KEY` cannot override
it. Without a `GROQ_API_KEY` the engine uses a simple rule-based heuristic instead, so the pipeline can still be
exercised in paper mode. Live mode requires the model.

### Groq models and rate limits

Each job runs on its own model, because Groq applies quotas per model:

| Job | Default model |
| --- | --- |
| Entry decisions | `openai/gpt-oss-120b` |
| Screening | `qwen/qwen3.8-27b` |
| Position reviews | `openai/gpt-oss-20b` |
| Post-mortems, strategy reviews, questions | `qwen/qwen3.8-27b` |

The free tier allows, per model, 30 requests/min, 1,000 requests/day, 8,000 tokens/min and 200,000 tokens/day.
Tokens per day is the binding limit (a full entry decision costs about 2,000 tokens). A pacer spreads each
model's daily budget across the day and skips optional calls when a model is ahead of its pace. Post-mortems wait
for budget instead of being skipped. The dashboard's *Groq budget* figure shows the lowest paced budget across all
models. Models and limits are set in `.env` (`GROQ_*`), for example after moving to a paid tier.

### Demo data

To see a populated dashboard and concept graph without waiting for real trades:

```bash
python scripts/seed_demo.py                   # 1000 synthetic trades -> demo.db
python run.py --db demo.db --port 5001
```

The script refuses to write to `vibetrader.db`, because seeded lessons would feed into real trading decisions.

## Dashboard

| View | Contents |
| --- | --- |
| **Desk** | Account KPIs, open positions (with manual close), live activity feed, closed trades |
| **Brain** | 3D concept graph (concepts, lessons, synapses, updated live), learning log, strategy journal, lessons, charts, per-bucket stats, free-form questions to the model |
| **Settings** | Autonomy, hard backstops, every engine parameter (fields the model tunes are badged), paper account reset |
| **Live** | Mode switch, pre-flight checks, paper track record, wallet, emergency stop |

## Going live

The mode switch stays locked until all of these hold:

- `GROQ_API_KEY`, `WALLET_PRIVATE_KEY` (base58; use a burner wallet) and `SOLANA_RPC_URL` are set in `.env`
- `solders` is installed (`requirements-live.txt`)
- `live_max_sol_per_trade`, `live_max_exposure_usd` and `daily_loss_cap_usd` are set in Settings

Then enable it from the **Live** view and type `GO LIVE` to confirm.

- `LIVE_DRY_RUN=true` (the default) builds and signs real Jupiter swaps but only simulates them over RPC. Start
  here. Set it to `false` to send real transactions.
- The public Solana RPC endpoint is rate-limited; use a dedicated RPC provider for sustained use.
- The private key stays in the backend process. It is never logged or returned by the API.
- **Emergency stop** stops the engine and, if selected, market-sells every open position.
- Switching back to paper leaves live positions open. The engine keeps managing their stops and targets while it
  runs.

## Security notes

- The server binds to `127.0.0.1` and refuses to bind to any other address unless `DASHBOARD_PASSWORD` is set
  (HTTP basic auth).
- Token names and symbols are untrusted input from third parties. The UI escapes all of them; keep it that way
  when changing the frontend.

## Tests

```bash
pytest
```

Covers paper fill maths, risk clamps, exit rules, feature buckets, tolerant parsing of Groq JSON output and the
memory/statistics loop.

## Layout

```
run.py                 entry point (argument parsing, uvicorn)
vibetrader/
  config.py            environment config and runtime settings
  db.py                SQLite (trades, decisions, lessons, feature_stats, equity, settings)
  market/              DexScreener, RugCheck, Jupiter, feature extraction and buckets
  brain/               Groq client and schemas, prompts, memory, concepts, playbook,
                       strategy tuning, heuristic fallback
  trading/             broker interface, paper and live (Jupiter) brokers, risk, engine loop
  api/routes.py        FastAPI REST and SSE endpoints
web/                   index.html, styles.css, app.js, brain3d.js
scripts/seed_demo.py   synthetic demo database
tests/                 pytest suite
```
