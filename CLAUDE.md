# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

TradingAgents is a multi-agent LLM trading research framework built on **LangGraph**. Specialized agents (analysts, researchers, trader, risk debators, portfolio manager) collaborate over a `StateGraph` to produce a buy/sell/hold decision for a ticker on a given date.

## Common commands

Install (Python ≥3.10, project targets 3.13):
```bash
pip install .
```

Run the interactive CLI (Typer + Rich):
```bash
tradingagents analyze                       # installed entry point
tradingagents analyze --checkpoint          # resumable run (per-ticker SQLite)
tradingagents analyze --clear-checkpoints   # wipe all checkpoints first
python -m cli.main analyze                  # alternative, no install needed
```

Run programmatically (see `main.py` for a working example):
```python
from tradingagents.graph.trading_graph import TradingAgentsGraph
ta = TradingAgentsGraph(debug=True, config=config)
_, decision = ta.propagate("NVDA", "2024-05-10")
```

Tests (pytest, configured in `pyproject.toml`):
```bash
pytest                                      # whole suite — testpaths=["tests"]
pytest tests/test_memory_log.py             # single file
pytest tests/test_memory_log.py::test_name  # single test
pytest -m unit                              # by marker: unit, integration, smoke
```
`tests/conftest.py` autouses a `_dummy_api_keys` fixture that injects `placeholder` for every provider env var, so the suite never hangs on missing keys. There is also a `mock_llm_client` fixture that patches `create_llm_client`.

End-to-end smoke for the structured-output agents against a real provider (does **not** call `propagate`, low cost):
```bash
OPENAI_API_KEY=... python scripts/smoke_structured_output.py openai
ANTHROPIC_API_KEY=... python scripts/smoke_structured_output.py anthropic
```

Docker (publishes a clean entry point image):
```bash
docker compose run --rm tradingagents
docker compose --profile ollama run --rm tradingagents-ollama   # local Ollama
```

## Architecture

### Graph orchestration

`tradingagents/graph/` is the orchestration layer. `TradingAgentsGraph` (in `trading_graph.py`) is the single entry point — it builds two LLMs (`deep_think_llm`, `quick_think_llm`), instantiates per-vendor `ToolNode`s, and delegates graph construction to `GraphSetup` (`setup.py`).

The compiled `StateGraph` flow:

```
START → [selected analysts in order, each with its own ToolNode + Msg Clear]
      → Bull Researcher ⇄ Bear Researcher (debate, max_debate_rounds)
      → Research Manager
      → Trader
      → Aggressive ⇄ Conservative ⇄ Neutral risk debators (max_risk_discuss_rounds)
      → Portfolio Manager → END
```

Conditional edges live in `conditional_logic.py`; they decide whether an analyst calls a tool again or hands off, and whether debate continues. `propagation.py` builds the initial `AgentState`. `signal_processing.py` extracts the BUY/SELL/HOLD signal from the Portfolio Manager's free-text decision. `reflection.py` produces a one-paragraph reflection given a realised return.

`AgentState` is defined in `tradingagents/agents/utils/agent_states.py` and extends LangGraph's `MessagesState` with all per-agent report fields plus `past_context` (memory log context injected at run start).

### Agents

`tradingagents/agents/` is organised by role: `analysts/`, `researchers/`, `risk_mgmt/`, `managers/`, `trader/`. Each module exposes a `create_*` factory that returns a node function. `agents/__init__.py` re-exports all factories. `agents/schemas.py` holds the Pydantic schemas for the three structured-output agents (Research Manager, Trader, Portfolio Manager).

The three decision-making agents follow a canonical structured-output pattern centralised in `agents/utils/structured.py`:
1. `bind_structured(llm, Schema, name)` — wrap with `with_structured_output`; returns `None` if the provider doesn't support it (logs a warning).
2. `invoke_structured_or_freetext(...)` — runs the structured call, falls back to `llm.invoke` on any failure (malformed JSON, transient provider issue) so the pipeline never blocks.

When you add or modify these three agents, **always go through `structured.py`** — don't reimplement the bind/invoke/fallback logic in the factory.

### LLM clients

`tradingagents/llm_clients/` is a thin provider abstraction over LangChain chat models. `factory.py::create_llm_client(provider, model, base_url=None, **kwargs)` is the only entry point — it lazy-imports the provider module so test collection doesn't pull in heavy SDKs.

Provider routing:
- **OpenAI-compatible** (`openai`, `xai`, `deepseek`, `qwen`, `glm`, `ollama`, `openrouter`) → `OpenAIClient` in `openai_client.py`. Native OpenAI uses the Responses API; third-party-compatible providers use Chat Completions. Per-provider base URLs and API key env vars are in `_PROVIDER_CONFIG`.
- **Anthropic** → `anthropic_client.py`
- **Google** → `google_client.py`
- **Azure OpenAI** → `azure_client.py` (requires `.env.enterprise`)

Two important client-side quirks:
- `NormalizedChatOpenAI.invoke` normalises Responses-API content blocks to a string and forces `with_structured_output` to use `function_calling` (avoids noisy Pydantic warnings on the parse path).
- `DeepSeekChatOpenAI` round-trips `reasoning_content` between turns (DeepSeek thinking mode requires it; otherwise HTTP 400) and raises `NotImplementedError` for `with_structured_output` on `deepseek-reasoner` so the agent factories fall back to free text.

`backend_url` in config must stay `None` unless the user explicitly overrides it — otherwise an OpenAI base URL leaks into Gemini/Anthropic clients (this was a real bug; see commit `4016fd4`).

### Data vendors

`tradingagents/dataflows/interface.py` is the vendor-routing layer. The system supports two vendors today: `yfinance` (default, no API key) and `alpha_vantage`. `route_to_vendor(method, ...)` resolves the configured vendor for a method via `config["data_vendors"]` (category-level) and `config["tool_vendors"]` (tool-level overrides), then falls through to other available vendors **only on `AlphaVantageRateLimitError`**. All other exceptions propagate.

Tool-facing functions (`get_stock_data`, `get_indicators`, `get_fundamentals`, `get_balance_sheet`, `get_cashflow`, `get_income_statement`, `get_news`, `get_global_news`, `get_insider_transactions`) are bound into the LangGraph `ToolNode`s by analyst category in `TradingAgentsGraph._create_tool_nodes`.

### Persistence

Two distinct persistence mechanisms — keep them separate:

1. **Decision log (`memory_log_path`)** — always on. Append-only markdown at `~/.tradingagents/memory/trading_memory.md`. `TradingMemoryLog` (`agents/utils/memory.py`) writes a `pending` entry at the end of every `propagate()`. On the next same-ticker run, `_resolve_pending_entries` fetches the realised return + alpha vs SPY, generates a reflection via `Reflector`, and atomically rewrites the entry in a single batch (temp file + `os.replace`). The Portfolio Manager prompt receives the most recent same-ticker entries plus cross-ticker lessons via `get_past_context`.

2. **Checkpoint resume (`checkpoint_enabled`)** — opt-in via `--checkpoint`. `tradingagents/graph/checkpointer.py` wires up LangGraph's `SqliteSaver` with **per-ticker** SQLite databases at `~/.tradingagents/cache/checkpoints/<TICKER>.db` so concurrent tickers don't contend. The `thread_id` is `sha256(ticker:date)[:16]`, so the same ticker+date resumes and a different date starts fresh. Checkpoints are cleared on successful completion in `propagate()`.

### Security: ticker as path component

`safe_ticker_component()` in `dataflows/utils.py` validates any ticker that becomes a path component (`results_dir/<ticker>/...`, `checkpoints/<TICKER>.db`). Tickers can come from CLI input or LLM tool calls (which can be influenced by attacker-controlled news content). **Always route ticker values through this helper before joining them into a path** — don't bypass it.

## Configuration

`tradingagents/default_config.py::DEFAULT_CONFIG` is the single source of truth. Key knobs:

- `llm_provider` — one of `openai`, `google`, `anthropic`, `xai`, `deepseek`, `qwen`, `glm`, `openrouter`, `ollama`, `azure`
- `deep_think_llm` / `quick_think_llm` — model strings (validated against `model_catalog.py`)
- `google_thinking_level` / `openai_reasoning_effort` / `anthropic_effort` — provider-specific thinking knobs, applied per-provider in `_get_provider_kwargs`
- `output_language` — analyst reports + final decision; internal debate stays English for reasoning quality
- `max_debate_rounds` / `max_risk_discuss_rounds`
- `data_vendors` (category) / `tool_vendors` (per-tool override)
- `checkpoint_enabled`, `memory_log_path`, `memory_log_max_entries`

Environment overrides:
- `TRADINGAGENTS_RESULTS_DIR`, `TRADINGAGENTS_CACHE_DIR`, `TRADINGAGENTS_MEMORY_LOG_PATH`
- All provider API keys (`OPENAI_API_KEY`, etc. — see `.env.example`)
- Azure-specific keys live in `.env.enterprise` (loaded by the CLI with `override=False`)
