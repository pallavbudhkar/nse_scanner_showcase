# 🧪 Testing, Quality Assurance & Verification Strategy

Reliability across financial calculations, tax accounting, external broker/exchange APIs, and recommendation gating is enforced through **120 automated `unittest` cases** across five modular test suites.

---

## 📊 Test Suite Inventory (120 Automated Tests)

| Suite File | Cases | Focus & Verified Invariants |
| :--- | :---: | :--- |
| **`test_regressions.py`** | **97** | Core breakout scanner filtering, ATR stop/target calculation, Confluent S&R bounds & psychological round-level buffers, Finance Act 2024 STCG/LTCG FIFO tax matching, 330–365 day LTCG cliff alerts, live alert deduplication, brokerage consensus parsing, and 6-factor weekly journal mistake auditing. |
| **`test_upstox_integration.py`** | **7** | Upstox API v2 OAuth authorization URL formatting, SEBI 03:30 AM daily token expiration validation, funds/margin parsing, and atomic SQLite holding reconciliation. |
| **`test_nse_mcp_client.py`** | **7** | JSON-RPC 2.0 `tools/call` payload serialization and nested content unwrapping, live index key normalization, exchange market breadth mapping, corporate action lookahead alerting, historical candle parsing, and 3-failure circuit breaker short-circuiting. |
| **`test_thematic_engine.py`** | **6** | Five-theme taxonomy completeness, 0–100 Fundamental Quality & Moat scoring, Accumulation Stage classification (Dip vs. Breakout vs. Overextended), SQLite custom pure-play CRUD, and portfolio exposure gap analysis. |
| **`test_icici_manual_system.py`** | **3** | Full and partial trade exit accounting with brokerage charges, STCG/LTCG classification, lot quantity decrementing, and native Excel `.xlsx` broker statement header detection with disclaimer stripping. |
| **Total** | **120** | **Executed cleanly via `unittest` with mocked network/API boundaries** |

---

## 🛡️ Engineering Guardrails Used in Tests

* **Hermetic Network Mocking:** All HTTP requests (Upstox REST, NSE MCP JSON-RPC, Yahoo Finance, Google News RSS) are mocked using `unittest.mock.patch` so suites execute deterministically offline in ~24 seconds.
* **Isolated Database Fixtures:** Portfolio, Upstox sync, and custom thematic tests operate on isolated test account identifiers (`Test ICICI Demat`, etc.) with `setUp` / `tearDown` database cleanup so production SQLite state is never polluted.
* **Boundary & Financial Precision Assertions:** Edge cases including zero-price rows, `NaN`/missing fundamentals, partial lot exits, weekend date fallbacks, and SEBI token expiration boundaries around 03:30 AM IST are explicitly asserted.
* **End-to-End UI Inspection:** Headless Chromium/Edge automation + visual screenshot verification validates multi-tab rendering, light/dark theme contrast, modal dialogs, and filter reactivity without uncaught Streamlit exceptions.
