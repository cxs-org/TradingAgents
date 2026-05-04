# TradingAgents — Setup Guide

A step-by-step guide to install and run TradingAgents on a fresh Linux machine (Ubuntu/Debian). Tested on Ubuntu with Python 3.12.

---

## 1. Prerequisites

You need:

- **Python 3.10 or newer** (3.12 / 3.13 recommended)
- **git** (only if cloning fresh)
- **An LLM API key** from one of these providers:
  - OpenAI (`OPENAI_API_KEY`)
  - Google AI Studio (`GOOGLE_API_KEY`) — has a **free tier**, good for testing
  - Anthropic (`ANTHROPIC_API_KEY`)
  - DeepSeek (`DEEPSEEK_API_KEY`) — cheapest paid option
  - xAI / Qwen / GLM / OpenRouter — also supported
  - Or run **Ollama** locally (no key, but needs RAM/GPU)

Check your Python:

```bash
python3 --version    # should be >= 3.10
```

If missing on Ubuntu/Debian:

```bash
sudo apt install python3 python3-venv python3-pip git
```

---

## 2. Get the code

If you don't have it yet:

```bash
git clone https://github.com/TauricResearch/TradingAgents.git
cd TradingAgents
```

If you already have it (like in this session), just `cd` into the folder.

---

## 3. Create a virtual environment

On Debian/Ubuntu, **system pip is locked** (PEP 668). Always use a venv.

```bash
python3 -m venv .venv
```

This creates `.venv/` inside the project. You don't need to "activate" it — just call `.venv/bin/pip` and `.venv/bin/tradingagents` directly.

> If you prefer activation: `source .venv/bin/activate` — then `pip` and `tradingagents` work without the `.venv/bin/` prefix.

---

## 4. Install the package

```bash
.venv/bin/pip install .
```

This pulls in LangGraph, LangChain, yfinance, Rich, Typer, and all provider SDKs. Takes 1–3 minutes.

To verify:

```bash
.venv/bin/tradingagents --help
```

You should see the `Usage: tradingagents [OPTIONS]` block.

---

## 5. Get an API key

Pick **one** provider:

| Provider | Where to get a key | Cost |
|---|---|---|
| **Google AI Studio** | https://aistudio.google.com/apikey | **Free tier** — best for first run |
| **DeepSeek** | https://platform.deepseek.com/ | Cheapest paid (~cents per run) |
| **OpenAI** | https://platform.openai.com/api-keys | Paid, frontier quality |
| **Anthropic** | https://console.anthropic.com/ | Paid, frontier quality |

Copy the key — it usually looks like `sk-...` or `AIza...`.

---

## 6. Configure `.env`

Copy the template:

```bash
cp .env.example .env
```

Open `.env` in any editor (`nano .env`, `vim .env`, …) and paste your key into the **matching line**. Leave the rest blank.

Example for Google:

```
OPENAI_API_KEY=
GOOGLE_API_KEY=AIzaSy...your_key_here...
ANTHROPIC_API_KEY=
XAI_API_KEY=
DEEPSEEK_API_KEY=
DASHSCOPE_API_KEY=
ZHIPU_API_KEY=
OPENROUTER_API_KEY=
```

Save and close.

> No quotes, no spaces around `=`. Just `KEY=value`.

---

## 7. Run the CLI

```bash
.venv/bin/tradingagents
```

You'll see the banner, then **interactive prompts**, in this order:

| # | Prompt | What to enter |
|---|---|---|
| 1 | **Ticker symbol** | `NVDA`, `AAPL`, `SPY`, `7203.T`, `0700.HK`, … |
| 2 | **Analysis date** | A **past** date like `2024-05-10` (yfinance needs historical data) |
| 3 | **Analysts** | Space-toggle, Enter to confirm. Keep all 4 selected the first time. |
| 4 | **Research depth** | Pick **Shallow** for first run (cheapest, fastest) |
| 5 | **LLM provider** | The one matching your `.env` key |
| 6 | **Deep-thinking model** | Pick a **mini / flash / haiku / cheap** variant |
| 7 | **Quick-thinking model** | Same — pick the cheap variant |

---

## 8. Watch it run

After the prompts, the **live dashboard** takes over:

```
┌──────── Header ────────┐
├ Progress ┬ Messages ───┤
│ Agents:  │ Live LLM &  │
│ pending  │ tool calls  │
│ → done   │             │
├─── Current report ─────┤
│ Markdown of latest     │
│ agent output           │
├─── Stats footer ───────┤
│ LLM calls / tokens     │
└────────────────────────┘
```

Pipeline: **Analysts → Bull/Bear debate → Research Manager → Trader → Risk debate → Portfolio Manager → final BUY/SELL/HOLD.**

Typical run: 2–8 minutes for shallow depth.

At the end you'll be asked: *Display full report on screen?* — say **Y** to read it.

---

## 9. Where the output goes

```
~/.tradingagents/
├── logs/<TICKER>/TradingAgentsStrategy_logs/full_states_log_<date>.json
├── memory/trading_memory.md      # decision log (decision + later, realised return + reflection)
└── cache/checkpoints/<TICKER>.db # only if you used --checkpoint
```

The **memory log** is the interesting one — it's an append-only markdown file the system reads back on the next same-ticker run, so the system learns from past calls.

---

## 10. Useful CLI flags

```bash
.venv/bin/tradingagents --checkpoint           # resumable: save state after each agent
.venv/bin/tradingagents --clear-checkpoints    # wipe all checkpoints first
.venv/bin/tradingagents --help                 # show all flags
```

---

## 11. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `externally-managed-environment` | Used system pip | Use `.venv/bin/pip` (Step 3) |
| `AuthenticationError` / 401 | Wrong / missing key | Re-check `.env`, no quotes, correct provider line |
| `No data found, symbol may be delisted` | Future date or wrong ticker | Pick a past date; verify ticker on Yahoo Finance |
| `ModuleNotFoundError: langgraph` | Forgot `pip install .` | Run Step 4 again |
| Hangs forever | Network blocked / firewall | Check `curl https://api.openai.com` works |
| Costs too high | Used flagship model | Pick `gpt-5.4-mini` / `gemini-flash` / `deepseek-chat` for both deep & quick |

---

## 12. Optional: Docker

If you don't want to manage Python locally:

```bash
cp .env.example .env       # add your key
docker compose run --rm tradingagents
```

Or with local Ollama:

```bash
docker compose --profile ollama run --rm tradingagents-ollama
```

---

## 13. Programmatic usage (no CLI)

```python
from tradingagents.graph.trading_graph import TradingAgentsGraph
from tradingagents.default_config import DEFAULT_CONFIG
from dotenv import load_dotenv

load_dotenv()

config = DEFAULT_CONFIG.copy()
config["llm_provider"] = "google"
config["deep_think_llm"] = "gemini-2.5-flash"
config["quick_think_llm"] = "gemini-2.5-flash"
config["max_debate_rounds"] = 1

ta = TradingAgentsGraph(debug=True, config=config)
_, decision = ta.propagate("NVDA", "2024-05-10")
print(decision)
```

See `main.py` for the working example.

---

## TL;DR — minimum 4 commands

```bash
python3 -m venv .venv
.venv/bin/pip install .
cp .env.example .env && nano .env    # paste one API key
.venv/bin/tradingagents
```

That's it.
