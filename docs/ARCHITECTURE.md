# 🏗️ System Architecture & Quantitative Engine Design

This document details the core engineering architecture, data isolation model, database schema, and algorithmic pipelines powering **NSE Institutional Delivery Radar**.

---

## 1. Vectorized Breakout & Price Action Pipelines

The screening subsystem operates over ~2,000+ active NSE cash equities using vectorized **Pandas** and **NumPy** pipelines backed by local SQLite indexing, completing full market scans in under 2 seconds.

### Delivery-Volume Anomaly Screening
* **Delivery Surge Multiple:** Compares session delivery quantity (`deliv_qty`) and traded volume (`ttl_trd_qnty`) against a rolling 10-trading-day baseline ($\ge 2.0\times$ surge threshold).
* **Demat Absorption Gate:** Requires elevated physical delivery percentage ($\ge 45\text{–}50\%$) combined with bullish close-in-session range position to separate genuine institutional accumulation from intraday churn.
* **Liquidity-Adjusted Turnover Tiers:**

| Tier Code | Daily Delivery Value | Characteristics & Gating |
| :--- | :--- | :--- |
| **HDV** | $> \text{₹}5\text{ Cr}$ | Institutional large/mid-cap participation |
| **MDV** | $\text{₹}1\text{ Cr} - \text{₹}5\text{ Cr}$ | Quality emerging mid/small-cap momentum |
| **LDV** | $\text{₹}20\text{L} - \text{₹}1\text{ Cr}$ | Selective high-conviction swing setups |
| **VLDV** | $< \text{₹}20\text{L}$ | Excluded from automated recommendations via ₹1 Cr turnover floor |

### Classical Price Action & Multi-Week Sector Rotation
* **52-Week Low Value Reversal:** Detects fundamentally sound companies stabilizing within tight proximity of 52W lows with rising delivery absorption.
* **Stage-1 Base Coils & Mean Reversion:** Flags volatility contraction near 52W highs and oversold RSI snapbacks.
* **Multi-Week Persistent Swing Themes (`5D + 15D` Rotation):** Separates true multi-week institutional sector waves (`5D > 0%`, `15D > 0%`, `>= 3/5` green sessions, `+4` ICS tie-breaker) from unproven 1-day bounces (`⚡ 1D Spike — Needs Follow-Through`, `+0` ICS) and persistent drags (`-4` ICS).
* **9:45 AM Morning Pre-Trade Re-Validator & Opening Trap Filter:** Automated Mon–Fri `09:45 AM` scheduler + on-demand cockpit that re-validates the previous evening's Top 4–5 setups and `#5+` Backup Swaps against live `09:15–09:45 AM` 1-minute OHLCV microstructure (`Open`, **Intraday VWAP**, `9:45` Opening Range High/Low), **Live R:R compression** (`GAP_UP_TRAP` / `OPENING_FADE` / `STOP_BREACHED`), overnight news & NSE corporate ex-dates, and live Nifty/VIX/Brent Oil/Gold/US global shifts (`ALIGNED` vs `CAUTION` vs `RISK_OFF`), auto-persisting JSON results to pre-populate the dashboard and dispatching Telegram briefs.
* **Quiet Institutional Accumulation Rail & Macro/Beta Safety Guardrails:** Detects stealth 3-day institutional delivery absorption (`>= 55%` Deliv, `-1.0%` to `+1.45%`, controlled `Beta <= 1.25`) alongside SQL Bhavcopy 52W fallbacks, while dynamically calibrating evening ICS weights for Moderate Beta, Brent Oil spikes, Gold risk-off surges, and close quality.
* **Point-in-Time Curated Strategy Backtester, Macro Postmortem & Blind-Spot Audit:** Replays the Top 4–5 Action Board chronologically across 6 months (`~125+` sessions) of Bhavcopy + persisted `macro_daily_series` (**Brent Crude, Gold, India VIX, S&P 500, Nasdaq, USD/INR, DXY**), compares **`T+0 EOD Close`** vs **`T+1 9:45 AM Morning Gap-Trap Filter`**, correlates Target vs. Stop-Loss outcomes against Entry & Hold-Period macro/theme/Beta/gap signatures, and traces non-recommended `+15%+` liquid rallies back to exact exclusion gates (`Quiet Flat Accumulation`, `Missing Fundamental Metadata`, `Top-4 Slot Cutoffs`, `CLV/Delivery Gates`). Live `9:45 AM` re-validation also incorporates real-time Brent, Gold, and US session cues.
* **Soft-Scored Fundamental Ratio Presets & 9-Point Piotroski F-Score:** Parses FII/DII QoQ holding changes, 5-year CAGRs, `OCF/PAT` cash conversion, Free Cash Flow margins, EV/EBITDA, and a 9-point Piotroski F-Score alongside Hard-Gate + Soft-Score (`Checks Passed X/N`) screens (*Swing Growth*, *Midcap Quality*, *Coffee Can Cash*, *GARP Dip*) with automated Financial/Banking debt exemptions.
* **Sector Counter-Trend Radar:** Evaluates NSE sector index breadth and isolates relative-strength leaders bucking broad sector weakness (`0` drag penalty).

---

## 2. Conviction Scoring & Confluent S&R Engine

### Unified Institutional Conviction Score (`XX/100`) vs. Descriptive Conviction
Every candidate across Rail 1 (Volume Breakouts), Rail 2A (52W-Low Reversals), Rail 2B (52W-High Coils), and Discretionary checks receives both a standardized numeric **`ICS Score` (`XX/100`, High `>= 70`, Moderate `50–69`, Low `< 50`)** and a distinct plain-English **`Conviction Reason`**:

1. **Delivery & Volume Footprint (25 pts):** Surge multiple relative to 10-day baseline and delivery absorption %.
2. **F&O Derivatives Smart Money (20 pts):** Alignment with Futures Open Interest build-up (`Long Build-Up` / `Short Covering`).
3. **NSE Bulk & Block Deals (20 pts):** Institutional deal footprint verified against daily exchange disclosures.
4. **Brokerage Analyst Consensus (20 pts):** Consensus ratings and upside % (marked `Unrated` when unavailable).
5. **Institutional & Promoter Base (15 pts):** Total institutional ownership (`FIIs % + DIIs %` of total company equity) + promoter stake.
6. **Quarterly Earnings Growth Modifier (-20 to +15 pts):** Consolidated YoY PAT/Sales growth and OPM expansion.

*(Full definitions for all scores, rails, SL/Target rationales, and F&O/delivery badges live in [`METRICS_AND_PHRASES_GLOSSARY.md`](references/METRICS_AND_PHRASES_GLOSSARY.md).)*

### Confluent Support/Resistance & Anti-Stop-Hunting Buffer
Instead of arbitrary percentage stops, the Confluent Level Engine anchors risk levels to real market microstructure:
* **Support Floors:** Synthesizes 20-EMA, 50-DMA, 20D/30D swing lows, SuperTrend dynamic support, and Volume Point of Control (VPOC).
* **Psychological Stop-Hunt Protection:** If a calculated stop-loss sits inside a vulnerable liquidity sweep cluster around a psychological round number $R$ ($0.995R \le \text{SL} \le 1.012R$), the engine automatically nudges the stop below the round level ($0.992R$, subject to max-risk bounds) to avoid stop-hunting wicks.
* **Target Front-Running:** Targets sitting near round sell walls are nudged slightly below ($0.994R$) to improve limit fill probability.

### Vectorized CAPM Alpha ($\alpha$) & Beta ($\beta$) Risk Engine
Computed offline in under `0.5s` across ~2,879 NSE cash equities via aligned `daily_bhavcopy` returns against the `NIFTYBEES` benchmark index (`6.5%` annualized T-Bill risk-free rate $R_f$):
* **Hybrid Window Calibration:** Employs exact-window `Period Alpha` when `< 200` trading sessions are present (preventing noisy short-window annual extrapolation) and upgrades seamlessly to annualized `1Y Jensen's Alpha` once `200+` sessions are accumulated.
* **Omnipresent Telemetry:** Rendered uniformly across Action Board cards & comparison tables, India 2030 Mega-Trends scorecards, Price Action Radar, Portfolio health valuations, Telegram/WhatsApp dispatches, Market Saarthi live context, and grounded AI Stock Dossiers.

---

## 3. India 2030 Mega-Trends & Accumulation Engine

Designed for 1–5+ year compounding across five structural secular themes:
1. ⚡ **Semiconductors & EMS**
2. 🌿 **Renewable Energy & Energy Transition**
3. 🛡️ **Defence & Aerospace**
4. 🏗️ **Capital Goods & Manufacturing**
5. 🧠 **AI, Data Centers & Digital Infrastructure**

Each pure-play (50+ curated leaders plus custom user-mapped symbols) is scored across:
* **Fundamental Quality & Moat Score (0–100):** Evaluates ROCE/ROE capital efficiency, Sales/PAT YoY growth, Debt/Equity solvency, and FII/DII ownership.
* **Technical Accumulation Stage Classifier:** Prevents chasing extended rallies by separating holdings into:
  * `🟢 Prime Dip Accumulation Zone` (pullback near 50/200-DMA support + healthy RSI)
  * `🚀 Emerging Base Breakout` (clearing multi-week consolidation on volume)
  * `🛡️ Base Building` (range consolidation suited for staggered tranches)
  * `⚠️ Overextended` ($>15\%$ stretched above 50-DMA or overbought RSI)
* **Portfolio Gap & Recurring Equity SIP Playbook:** Computes live market-value exposure strictly against the core long-term Demat, surfaces prominent Theme attribution pills on Dip/Breakout cards, and generates continuous Equity SIP cadences — **Bi-Weekly / Monthly Auto-SIP + Dip Top-Ups** for affordable leaders, **Piggybank SIP (`1 share every N months`)** for high-ticket stocks, **Skip Overextended Month**, `2–5+ yr` horizons, and `-12%` below 200-DMA Thesis Check levels.

---

## 4. Multi-Demat FIFO Accounting & Indian Tax Engine

### Privacy-Isolated Dual Database Topology

```mermaid
erDiagram
    daily_bhavcopy ||--o{ fo_open_interest : "symbol + date"
    daily_bhavcopy ||--o{ bulk_block_deals : "symbol + date"
    stock_fundamentals ||--o{ broker_research_reports : "symbol"
    system_audit_log ||--o{ ai_dossiers : "symbol + date"

    portfolio_accounts ||--o{ user_portfolio : "account_name"
    portfolio_accounts ||--o{ portfolio_lots : "FIFO tax lots"
    portfolio_accounts ||--o{ realized_trades : "closed exits"
    portfolio_accounts ||--o{ capital_ledger : "cash margins"
    portfolio_accounts ||--o{ copilot_chat_history : "Market Saarthi threads & ref CMPs"
```

* **Public Market Tables (`daily_bhavcopy`, `fo_open_interest`, `stock_fundamentals`, `system_audit_log`, `ai_dossiers`, `fii_dii_daily`):** Market-wide exchange data, safely eligible for optional cloud sync.
* **Air-Gapped Personal Vault (`user_portfolio`, `portfolio_lots`, `realized_trades`, `capital_ledger`, `copilot_chat_history`):** Remains 100% local in SQLite (`nse_data.db`), never transmitted externally.

### Statutory FIFO & Finance Act 2024 Tax Rules
* **Live + Manual Hybrid Sync:** Supports OAuth 2.0 direct synchronization with **Upstox API v2** alongside multi-year CSV/Excel `.xlsx` trade book ingestion for manual brokers (ICICI Direct, Zerodha, HDFC Securities).
* **Soft-Archived Secondary Demats & Complementary Cross-Demat Triage:** Secondary family Demats can be soft-deactivated (`is_active = 0`) to keep working views focused while preserving 100% of underlying tax lots and ledger records for 1-click reactivation. Active Long-Term Core holdings remain eligible for short-term Swing setups with explicit **`Core LT + Complementary Swing`** guidance, combined sector-exposure guards, and **Official NSE MCP Corporate Action** lookahead banners across both UI cards and evening Telegram alerts.
* **Legacy Symbol Aliasing & Corporate Action Cost Adjustment:** Canonicalizes legacy broker ticker codes to active NSE symbols across live valuation and Bhavcopy joins, reconciles capital ledgers cleanly, and records stock split, bonus, and demerger cost adjustments with an audit trail.
* **Today's Attention Strip & Horizon-Aware Protection:** Enforces strict Stop Breaches, proximity alerts, and Swing (`2x ATR`) / Positional (`3x ATR`) SL + Targets on active trading books, while keeping Long-Term Equity SIP accounts uncapped (`Target = None`) during early accumulation and offering optional Trailing Profit Floors (`20%` trail) only on mature `>= +40%` winners.
* **Tax-Aware Capital Rotation Simulator (`Sell Weak → Buy Strong`):** Ranks weak/lagging exit candidates alongside holding duration (`LTCG >= 365d` vs. `STCG < 365d`) and estimated net freed cash paired with top non-held **India 2030 Mega-Trend** replacements.
* **FIFO Lot Matching:** Matches sell executions chronologically against oldest open purchase lots to determine exact realized P&L and holding duration.
* **Tax Regime Engine:** Computes Short-Term Capital Gains (**STCG at 20%**) vs. Long-Term Capital Gains (**LTCG at 12.5%** above the **₹1.25 Lakh** annual exemption per PAN/account), generates **330–365 day LTCG cliff alerts**, identifies **Tax-Loss Harvesting** candidates, and exports styled **CA-ready ITR-2 / Schedule CG Excel workbooks** via `OpenPyXL`.
* **Persistent Local Trade Book, Real-Cost Calibration & `14%` MF Benchmark (`v4.0.0`):** Persists Upstox historical/day/T+0 fills in `broker_trade_book` (alongside a dedicated `Trade Book & Charges` sheet in `Trading_Journal.xlsx`), allocates single-order brokerage across partial fills sharing an `order_id`, enforces **Option B (`₹10,000` min order floor, `≤ 1.25%` drag, `≥ +10%` T1, `≥ 2.00:1` Net R:R, Hold Cash guard)** under Upstox's live-calibrated **`₹30` brokerage cap** + weekly fee-drift detection, computes walk-away **Real In-Hand Net Profit** (`Sec 48` non-STT fee deductions), and benchmarks cumulative swing profit against **cashflow-weighted `14% CAGR` Mutual Fund compounding**. See [`OPTION_B_SWING_STRATEGY.md`](OPTION_B_SWING_STRATEGY.md).
