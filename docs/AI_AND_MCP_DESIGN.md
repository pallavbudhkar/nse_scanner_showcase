# 🤖 Grounded Local AI (Ollama RAG) & Official NSE MCP Design

This document describes how artificial intelligence and standardized exchange protocols are engineered into the platform for high factual precision, low latency, and strict financial privacy.

---

## 1. Grounded Local AI Dossiers (Ollama RAG)

Standard LLM financial summaries frequently suffer from hallucinated P/E ratios, fabricated growth figures, and outdated prices. To eliminate these failure modes while maintaining 100% strategy privacy, the AI subsystem (`ai_analyst.py`) implements a **deterministic RAG grounding pipeline** running locally over Ollama (`http://localhost:11434/api/generate`).

### Pipeline Flow
1. **Verified Retrieval:** Before invoking the LLM (`qwen2.5:latest` or `llama3.2:latest`), the engine resolves structured ground-truth data from local SQLite and verified sources:
   * Consolidated financial metrics (Market Cap, P/E, P/B, ROCE, ROE, Debt/Equity, EV/EBITDA, Promoter & FII/DII %).
   * Screener Pros/Cons financial highlights.
   * 4-Quarter P&L trendlines (Sales YoY %, PAT YoY %, OPM expansion) & peer valuation benchmarking.
   * Recent headline sentiment from RSS news feeds.
   * Deterministic ATR volatility stop-loss and 1:2 / 1:3 R:R levels.
2. **Strict Anti-Hallucination Constraints:**
   * Low sampling temperature (`temperature=0.2`, `top_p=0.85`) to keep prose analytical and faithful to input telemetry.
   * Explicit prompt guardrails prohibiting fabrication of missing fields (`"N/A"` rendered explicitly) and enforcing mathematical accuracy (e.g., comparing Stock P/E vs. Sector/Index reference; never misclassifying low D/E as risk).
3. **Token Streaming & Persistent Caching:** Streams Markdown chunks directly into Streamlit UI and persists completed dossiers in SQLite (`ai_dossiers`) keyed by `(symbol, date, model_name)` so repeat inspections load instantaneously.

---

## 2. Official NSE MCP Protocol Integration

The platform integrates natively with the **National Stock Exchange of India's Model Context Protocol (MCP)** endpoints via **JSON-RPC 2.0 over Streamable HTTP** (`nse_mcp_client.py` + `mcp_servers.json`):

* **Capital Market Live Endpoint:** `https://mcp.nseindia.in/cmmkt/mcp` (real-time / near-live index quotes, equity snapshots, market wrap)
* **Bhavcopy Historical Store:** `https://mcp.nseindia.in/bhavcopy/cm/mcp` (multi-year OHLCV archives, exchange-wide Advance/Decline breadth, market mood, VIX percentiles, and official corporate actions)

### Resilient Failover & Circuit Breaker Flow

```mermaid
sequenceDiagram
    participant UI as Macro Radar / Action Cards
    participant Macro as Macro & Card Engines
    participant MCP as NSE MCP Client (Circuit Breaker + Cache)
    participant Exchange as mcp.nseindia.in (Streamable HTTP)

    UI->>Macro: Request Live Benchmarks / Corporate Actions
    Macro->>MCP: Fetch Index Quotes / Breadth / Actions
    alt Cache Hit (< 60s indices / < 3600s actions)
        MCP-->>Macro: Return Cached Payload (0ms)
    else Circuit Breaker Closed
        MCP->>Exchange: POST JSON-RPC 2.0 (tools/call)
        alt HTTP 200 OK
            Exchange-->>MCP: JSON Structured Exchange Response
            MCP-->>Macro: Normalized Data + Reset Failure Counter
        else Timeout / Upstream Error
            MCP->>MCP: Increment Failures (Trip 60s cooldown after 3 failures)
            MCP-->>Macro: Fallback cleanly to Yahoo fast_info / SQLite
        end
    else Circuit Breaker Open
        MCP-->>Macro: Short-circuit immediately (Zero UI Freeze)
    end
```

### Key Production Enhancements Powered by NSE MCP
1. **Zero-Auth Benchmark Accuracy:** Eliminates dependency on daily expiring broker OAuth tokens for live **Nifty 50**, **Bank Nifty**, **Nifty Midcap 100**, and **Nifty Smallcap 100** levels.
2. **Exchange-Wide Market Breadth:** Automatically fetches official NSE Advance/Decline counts when local end-of-day Bhavcopy has not yet been ingested.
3. **Impending Corporate Action Risk Alerts:** Queries official NSE dividend, split, bonus, and rights ex-dates to surface alert banners (e.g., `⚠️ NSE Action (in 3d): DIVIDEND`) directly on breakout candidate cards and inside stock dossiers.

---

## 3. 🧭 Market Saarthi Conversational Advisor & Model Resilience

Beyond static single-stock dossiers, **🧭 Market Saarthi** provides an interactive, live-grounded portfolio assistant (`copilot_engine.py`) with strict factual and UX guardrails:

* **Deterministic Pre-Ranking & Anti-Hijack Parsing:** Prevents generic market words (such as *"portfolio"* or *"NSE corporate actions"*) from falsely locking onto individual ticker codes, and pre-computes exact **% Room Above Stop Loss**, **% Remaining Upside to Target**, and risk-capped tranche averaging scenarios in Python before invoking any LLM — preventing arithmetic guesswork across multi-account holdings.
* **Plain English & Pure Devanagari Hindi (`हिंदी`):** Offers three dedicated communication modes: **Plain English** (no unexplained acronyms; unavoidable terms are explained inline), **Devanagari Hindi (`देवनागरी`)** without mixed Roman slang, and **Pro Technical** mode.
* **Multi-Tier Failover Ladder & Honest Attribution:**
  1. Executes cloud Gemini requests; if Google Search Grounding triggers quota errors (`429`), automatically retries Direct Gemini fed with Python's live Upstox/NSE/Google News RSS telemetry.
  2. On transient congestion (`503 UNAVAILABLE`), steps automatically to backup Gemini Flash models before touching local fallback.
  3. If all cloud engines are exhausted or unavailable, seamlessly falls back to the top benchmark-verified **Local Ollama** model (`gemma4:e4b` / `qwen3.5:latest`) while emitting an explicit banner and storing `local-ollama-fallback:<model>` in SQLite (`copilot_chat_history`).
* **Advice Outcome Tracker:** Audits saved reference prices (`cmp_at_time`) against subsequent NSE closes to track 7D/30D outcome performance transparently.

---

## 4. 5-Gate Local Ollama Benchmark & Weekly Maintenance

To prevent blind model regressions or SSD exhaustion on 16 GB Apple Silicon machines (`ollama_benchmark.py`, `ollama_maintenance.py`):

* **5 Expectation Gates (0–100 Scorecard):** Tests every candidate model side-by-side on: *(1) Numerical Faithfulness*, *(2) Plain English Jargon Exclusion*, *(3) Devanagari Hindi Fluency*, *(4) P/E & Low-Debt Math Grounding*, and *(5) Latency/Throughput (`<= 45s` avg)*. Only passing candidates (`gemma4:e4b`: `95/100`) earn automatic promotion in UI dropdowns and fallback selection.
* **Strict Zero-Deletion & Free-Disk Guard:** Weekly update checks verify `>= 10 GB` free SSD before refreshing SHA-256 layer digests or querying `ollama.com` / GitHub Releases, and **never execute `ollama rm` automatically**.
