# 🧪 Testing, Quality Assurance & Verification Strategy

Reliability across financial calculations, tax accounting, external broker/exchange APIs, AI failover, strategy backtesting, macro correlation postmortems, and recommendation gating is enforced through **187 automated `unittest` cases** across twelve modular test suites.

---

## 📊 Test Suite Inventory (187 Automated Tests)

| Suite File | Cases | Focus & Verified Invariants |
| :--- | :---: | :--- |
| **`test_regressions.py`** | **106** | Core breakout scanner filtering, ATR stop/target calculation, Option B `₹10,000` order-floor / `Hold Cash` / `₹30` brokerage cap optimization, Confluent S&R bounds, Finance Act 2024 STCG/LTCG FIFO tax matching, 330–365 day LTCG cliff alerts, live alert deduplication, brokerage consensus parsing, and 6-factor weekly journal mistake auditing. |
| **`test_upstox_integration.py`** | **12** | Upstox API v2 OAuth authorization URL formatting, SEBI 03:30 AM daily token expiration validation, multi-FY 6M historical Trade Book backfill, incremental checkpoint sync, multi-fill `order_id` charge allocation, same-day round-trip FIFO settlement, and live `/v2/charges/brokerage` fee-drift auto-calibration (`₹30` cap / `dp_min`). |
| **`test_nse_mcp_client.py`** | **7** | JSON-RPC 2.0 `tools/call` payload serialization and nested content unwrapping, live index key normalization, exchange market breadth mapping, corporate action lookahead alerting, historical candle parsing, and 3-failure circuit breaker short-circuiting. |
| **`test_thematic_engine.py`** | **11** | Five-theme taxonomy completeness & duplicate/ticker hygiene, null-D/E neutral scoring + Piotroski/OCF/FII ratios, `< ₹2,500` Fee-Smart SIP Consolidation, Accumulation Stage classification, SQLite custom pure-play CRUD, Bhavcopy CMP portfolio exposure analysis, Demat strategy-role profiles, and 5D+15D Multi-Week Persistent Swing Theme vs. 1-day spike gating. |
| **`test_copilot_engine.py`** | **10** | Market Saarthi symbol extraction (including exchange-phrase safety), deterministic Closest-to-SL/Target rankings, scale-in & long-term uncapped SL/Target policy guardrails, Demat horizon/strategy role separation & 5D+15D swing theme prompt injection, SQLite thread persistence, Gemini `429`/`503` failover, Claude SSE, and Local Ollama fallback attribution. |
| **`test_ollama_maintenance.py`** | **5** | Strict zero-deletion guarantee, `< 10 GB` free-disk download block, `ollama.com` tag discovery, 5-gate Devanagari Hindi & Plain English jargon scoring, and benchmark-ranked model selection. |
| **`test_portfolio_enhancements.py`** | **11** | Legacy broker symbol aliasing, soft-archived Demat filtering with full lot preservation, vectorized CAPM `α`/`β` & Cross-Demat Complementary Triage, evening dispatcher alerts, horizon-aware SL/Target & `+40%` floors, tax-aware capital rotation, walk-away **Real In-Hand Net Profit** (`Sec 48` + STCG/LTCG), **14% CAGR MF Benchmark** alpha, and Saarthi outcome tracking. |
| **`test_morning_validator.py`** | **7** | `09:15–09:45 AM` 1-minute VWAP/ORB/gap microstructure extraction, 5-Gate Morning Pre-Trade Validation (`STOP_BREACHED`, `EVENT_CAUTION`, `GAP_UP_TRAP`, `OPENING_FADE`, `WAIT_VWAP`, `CONFIRMED_BUY`), Live R:R recalculation & Backup Swap matching, Telegram morning brief formatting, automated Mon–Fri `09:45` LaunchAgent plist & JSON auto-load persistence, and Nifty/VIX morning macro shift classification. |
| **`test_ratio_screener_phase_b.py`** | **4** | Extended Screener.in HTML parsing (`Piotroski F-Score`, `5Y OCF/PAT`, `FII QoQ Δ`, `FCF Margin`), SQLite schema persistence, Moneycontrol Pro cookie health diagnostics, all 4 Hard-Gate + Soft-Scored Screener Presets with Banking/NBFC debt exemptions, and Quality Moat score bonuses. |
| **`test_strategy_backtester.py`** | **5** | Strict offline point-in-time replay (no live VIX/Crude lookahead leakage), `50%` Target 1 partial + Entry Breakeven trail to Target 2 runner accounting, gap-adjusted Stop Loss fills, `T+1 Morning Gap-Trap Filter` (`Open <= SL`, `gap >= +3.5%`, `Live R:R < 1.25:1`), `AMBIGUOUS` same-candle SL/T1 guard, and dual-mode attribution metrics. |
| **`test_postmortem_analyzer.py`** | **6** | Persistent 6-month macro series upsert & backward-only weekend `asof` panel alignment, `9:45 AM` Brent/Gold/Nasdaq overnight shock detection, Win vs. Stop-Loss Pearson separation across hold-window Nifty/Gold/Brent drift & Beta, non-recommended missed-winner classification (`MISSING_FUNDAMENTALS_METADATA`, `NO_PRICE_SPIKE_QUIET_ACCUM`, `SLOT_OR_BUDGET_CUTOFF`, `HARD_FUNDAMENTAL_BLOCK`, `EXOGENOUS_NEWS_OR_GAP_SHOCK`) with strict ETF exclusion, Quiet Institutional Accumulation rail + Bhavcopy 52W fallback, and Oil/Beta safety scoring. |
| **`test_icici_manual_system.py`** | **3** | Full and partial trade exit accounting with brokerage charges, STCG/LTCG classification, lot quantity decrementing, and native Excel `.xlsx` broker statement header detection with disclaimer stripping. |
| **Total** | **187** | **Executed cleanly via `unittest` with mocked network/API boundaries** |

---

## 🛡️ Engineering Guardrails Used in Tests

* **Hermetic Network Mocking:** All HTTP requests (Upstox REST, NSE MCP JSON-RPC, Yahoo Finance, Google News RSS) are mocked using `unittest.mock.patch` so suites execute deterministically offline in ~24 seconds.
* **Isolated Database Fixtures:** Portfolio, Upstox sync, and custom thematic tests operate on isolated test account identifiers (`Test ICICI Demat`, etc.) with `setUp` / `tearDown` database cleanup so production SQLite state is never polluted.
* **Boundary & Financial Precision Assertions:** Edge cases including zero-price rows, `NaN`/missing fundamentals, partial lot exits, weekend date fallbacks, and SEBI token expiration boundaries around 03:30 AM IST are explicitly asserted.
* **End-to-End UI Inspection:** Headless Chromium/Edge automation + visual screenshot verification validates multi-tab rendering, light/dark theme contrast, modal dialogs, and filter reactivity without uncaught Streamlit exceptions.
