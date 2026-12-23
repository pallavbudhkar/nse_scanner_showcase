# 🏛️ NSE Institutional Delivery Radar & Portfolio Intelligence Suite — Architecture & Showcase

[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13-blue.svg)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit%20%2B%20Plotly-FF4B4B.svg)](https://streamlit.io/)
[![Local AI](https://img.shields.io/badge/AI-Market%20Saarthi%20%2B%20Ollama%20RAG-7C3AED.svg)](docs/AI_AND_MCP_DESIGN.md)
[![NSE MCP](https://img.shields.io/badge/Protocol-Official%20NSE%20MCP-059669.svg)](docs/AI_AND_MCP_DESIGN.md)
[![Tests](https://img.shields.io/badge/QA-187%20Automated%20Unit%20Tests-10B981.svg)](docs/TESTING_AND_QA.md)
[![License](https://img.shields.io/badge/Source%20Code-Private%20%7C%20All%20Rights%20Reserved-334155.svg)](#source-code-access--intellectual-property)

> **Public Portfolio Showcase Repository.**  
> This repository presents the system architecture, quantitative algorithms, AI/MCP engineering design, QA verification strategy, and anonymized UI tour of **NSE Institutional Delivery Radar**. Full source code resides in a private repository and is available for live technical walkthroughs during interviews.

---

## 🎯 Executive Summary

**NSE Institutional Delivery Radar** is a full-stack quantitative equity screening, thematic wealth accumulation, and multi-broker portfolio tax intelligence platform built for the **Indian Equity Markets (NSE & BSE)**. The platform ingests daily exchange Bhavcopy files, F&O open interest, institutional FII/DII flows, and bulk/block deal feeds into a local **SQLAlchemy/SQLite** vault (with optional async **Supabase PostgreSQL** sync for public analytics) to detect high-conviction delivery breakouts, 52-week structural turning points, and multi-year thematic accumulation opportunities.

Built with **Python**, **Streamlit**, **Pandas**, **NumPy**, and **Plotly**, the application features live **Upstox API v2** (OAuth 2.0) Demat synchronization alongside a statutory FIFO trade book reconciler that computes Indian Finance Act 2024 STCG/LTCG tax liabilities, tax-aware capital rotation (`Sell Weak → Buy Strong`), corporate split/demerger adjustments, auto safety stop recommendations, and CA-ready **OpenPyXL** Excel/ITR-2 exports. On the intelligence layer, a grounded RAG pipeline streams local **Ollama** dossiers (`gemma4:e4b` / `qwen3.5:latest`, verified by a 5-gate hardware benchmark and weekly disk-guarded updater), **🧭 Market Saarthi** delivers live-grounded conversational portfolio advice in **Plain English** or **Devanagari Hindi (`देवनागरी`)** with resilient cloud-to-local failover and outcome tracking, and integration with NSE’s official Streamable HTTP **Model Context Protocol (MCP)** servers supplies zero-auth live benchmarks and corporate action risk alerts. Verified by **187 automated `unittest` cases** across twelve isolated suites, v4.0.0 adds a **Persistent Local Broker Trade Book** with multi-tranche partial-fill charge splitting, **Option B Quantitative Swing Discipline** (`₹10k` minimum order floor, real `₹30` Upstox brokerage schedule calibration & live API rate-drift detection), **Walk-Away Real In-Hand Net Profit** modeling, a **Cashflow-Weighted 14% CAGR Mutual Fund Benchmark**, and **Fee-Smart India 2030 Equity SIP Consolidation**.

---

## 🧭 System Architecture

```mermaid
flowchart LR
    subgraph Feeds["📡 Market, Protocol & Broker Feeds"]
        NSE["NSE Daily Bhavcopy & F&O OI"]
        MCP["Official NSE MCP Servers<br/>(cm-market & bhavcopy JSON-RPC 2.0)"]
        UPX["Upstox API v2<br/>(OAuth 2.0 Live Sync)"]
        FUND["Fundamentals, Peer Multiples,<br/>Broker Consensus & News RSS"]
    end

    subgraph Engines["⚙️ Quantitative & AI Core"]
        SCAN["Delivery Breakout &<br/>Price Action Scanners"]
        CONV["5-Pillar Conviction (ICS) &<br/>Confluent S&R Engine"]
        THEME["India 2030 Mega-Trends<br/>Wealth Radar"]
        MACRO["Macro Traffic Light &<br/>VIX/Crude Circuit Breaker"]
        RAG["Market Saarthi & Local RAG<br/>(5-Gate Benchmarked AI)"]
        TAX["FIFO Tax, Auto-SL &<br/>Tax-Aware Rotation Engine"]
    end

    subgraph Storage["🗄️ Privacy-Isolated Persistence"]
        LOCAL["Local SQLite Vault<br/>(Holdings, Ledger, Tax Lots)"]
        CLOUD["Optional Public Cloud Sync<br/>(Supabase PostgreSQL)"]
    end

    subgraph Surfaces["🖥️ Terminal & Alert Surfaces"]
        UI["Streamlit + Plotly<br/>Desktop Cockpit"]
        XLS["Living Master Journal &<br/>CA-Ready ITR-2 Workbooks (.xlsx)"]
        TG["Headless Evening Dispatcher<br/>(Telegram Markdown Alerts)"]
    end

    Feeds --> Engines
    Engines <--> Storage
    Engines --> Surfaces
```

---

## 🚀 Platform Capabilities

| Domain | Key Engineering Highlights | Deep Dive |
| :--- | :--- | :--- |
| **📊 Focused 2-Tab Action Board, Option B Sizing & 9:45 AM Live Gate** | Noise-free 2-tab cockpit displaying curated highest-ICS setups across Volume Breakouts, 52W-Low Reversals & Stage-1 Coils paired with **`v4.0.0` Option B Swing Discipline** (`₹10,000` minimum order floor, max `2` core slots per `₹25k`, `≤ 1.25%` fee drag, `≥ +10%` T1 upside, `≥ 2.00:1` Net R:R after real `₹30` brokerage + `₹23.60` DP fees, auto **`Hold Cash Mode`**), live **9:45 AM VWAP/Gap-Trap Re-Validator**, and [Glossary](docs/references/METRICS_AND_PHRASES_GLOSSARY.md). | [`OPTION_B_SWING_STRATEGY.md`](docs/OPTION_B_SWING_STRATEGY.md) |
| **🏆 Confluent S&R, ICS & CAPM Risk** | 100-point **Institutional Conviction Score (`XX/100`)** separated cleanly from descriptive **Conviction Reasons** across all strategy rails (`>=70` High Conviction), **Confluent S&R** (20-EMA/50-DMA, SuperTrend, VPOC, Anti-Hunt & Front-Run buffers), and vectorized **CAPM Alpha (`α`) & Beta (`β`)** computed offline across ~2,879 NSE stocks (`NIFTYBEES` benchmark, 6.5% Rf). | [`ARCHITECTURE.md`](docs/ARCHITECTURE.md#2-conviction-scoring--confluent-sr-engine) |
| **🏛️ India 2030 Mega-Trends** | Long-term compounding cockpit dedicated to the core long-term investing Demat across 5 structural Indian growth themes (*Semiconductors & EMS, Renewables, Defence & Aerospace, Capital Goods, AI & Digital Infra*) featuring **Fee-Smart Equity SIP Consolidation** (`₹2,500+` tranches), **Piotroski F-Score** & **OCF/PAT**, uncapped targets + `200-DMA` Thesis Checks, live quotes, and 0–100 Quality Moat scores. | [`ARCHITECTURE.md`](docs/ARCHITECTURE.md#3-india-2030-mega-trends--accumulation-engine) |
| **🔌 Official NSE MCP Integration** | Direct JSON-RPC 2.0 client connecting to `mcp.nseindia.in` Streamable HTTP servers with 60s caching and a 3-failure circuit breaker for live indices, exchange breadth, and upcoming corporate action ex-date risk banners. | [`AI_AND_MCP_DESIGN.md`](docs/AI_AND_MCP_DESIGN.md#2-official-nse-mcp-protocol-integration) |
| **🤖 Market Saarthi & Benchmarked Local AI** | Live-grounded conversational portfolio advisor in **Plain English** or **हिंदी (देवनागरी)** with deterministic SL/Target rankings, `429`/`503` Gemini→Ollama failover, advice outcome tracking, and a 5-gate Ollama benchmark & weekly updater (`gemma4:e4b` / `qwen3.5`). | [`AI_AND_MCP_DESIGN.md`](docs/AI_AND_MCP_DESIGN.md) |
| **💼 Upstox Trade Book, Net Profit & 14% MF Benchmark** | Persistent multi-FY **Upstox Trade Book** with order-grouped charge splitting & automatic live rate-drift detection (`₹30` cap / DP / STT / stamp), **If Sold Today — Walk-Away Net Profit** (`Sec 48` fee-deducted STCG/LTCG), cashflow-weighted **`14% CAGR` MF Benchmark** tracking, legacy aliasing, Finance Act 2024 ITR-2 workbook, and `Trade Book & Charges` Excel journal. | [`OPTION_B_SWING_STRATEGY.md`](docs/OPTION_B_SWING_STRATEGY.md) |
| **📊 Ratio Presets & Fundamental Depth** | Hard-Gate + Soft-Scored (`Checks Passed X/N`) quantitative templates (*Swing Growth Minervini, High-Growth Midcap Quality, Coffee Can Cash Compounders, Quality GARP Dip*), 9-point **Piotroski F-Score**, 5-year `OCF/PAT` cash conversion, `FII QoQ Δ`, Moneycontrol Pro cookie health diagnostics, and NBFC debt exemptions. | [`ARCHITECTURE.md`](docs/ARCHITECTURE.md#1-vectorized-breakout--price-action-pipelines) |
| **🧪 Verification, Backtester & Postmortem Audit** | **187 automated `unittest` cases** across 12 isolated suites, a strict **Point-in-Time Curated Strategy Backtester & Tweak Sandbox** (`T+0 EOD` vs `T+1 9:45 AM Gap-Trap Filter`), a **Win/Loss Macro & Theme Correlation Engine** (6-month persisted Brent Crude, Gold, VIX, US, FX & CAPM Beta factors), a **Missed Winners Blind-Spot Tracer**, forward OHLC audit evaluation, and Market Saarthi outcome tracking. | [`TESTING_AND_QA.md`](docs/TESTING_AND_QA.md) |

---

## 🛠️ Tech Stack

* **Core & Compute:** Python 3.10–3.13, Pandas, NumPy
* **Application & Charts:** Streamlit (`>=1.41`), Plotly (`>=5.20`)
* **Persistence:** SQLAlchemy ORM, SQLite (zero-cloud personal vault), PostgreSQL / Supabase (`psycopg2-binary`, `pg8000`)
* **AI & Exchange Protocols:** Gemini (`google-genai`), Anthropic Claude, OpenAI, Ollama (5-gate benchmarked local streaming), Official NSE MCP (JSON-RPC 2.0)
* **External Integrations:** Upstox API v2 (OAuth 2.0), `yfinance`, `requests`, `curl_cffi`, `BeautifulSoup4`, `lxml`, Telegram Bot API
* **Exports & Documentation:** OpenPyXL (styled multi-sheet Excel tax/journal workbooks), FPDF2 (automated PDF manuals)

---

## 📸 Sanitized UI Tour

All screenshots below show **public market analytics only** (no personal Demat balances, account identifiers, or tax ledgers).

### 1. Breakout Scanner & Broad Market Regime
![Breakout Scanner and Market Regime](screenshots/01_breakout_scanner.png)

### 2. Classical Price Action & 52-Week Setup Radar
![Price Action Radar](screenshots/02_price_action_radar.png)

### 3. System Accuracy & Trade Outcome Auditor
![System Accuracy Auditor](screenshots/03_system_accuracy.png)

### 4. Grounded AI Stock Analyzer & 5-Pillar Conviction Meter
![AI Stock Analyzer](screenshots/04_ai_stock_analyzer.png)

### 5. India 2030 Mega-Trends Wealth Radar (Semiconductors & EMS)
![India 2030 Mega-Trends](screenshots/06_india_2030_megatrends.png)

### 6. Slate Dark Theme Terminal View
![Slate Dark Theme](screenshots/05_dark_theme_terminal.png)

---

## 📚 Detailed Technical Documentation

* 🎯 [**Option B Swing Discipline, Fee Math & 14% MF Benchmark (`v4.0.0`)**](docs/OPTION_B_SWING_STRATEGY.md)
* 🏗️ [**System Architecture & Database Schema**](docs/ARCHITECTURE.md)
* 🤖 [**Local AI Grounded RAG & Official NSE MCP Design**](docs/AI_AND_MCP_DESIGN.md)
* 🧪 [**Testing, QA Strategy & Regression Coverage (187 Tests)**](docs/TESTING_AND_QA.md)

---

## ©️ Source Code Access & Intellectual Property

**Copyright © 2026 Pallav Budhkar. All Rights Reserved.**

This showcase repository contains architecture specifications, engineering documentation, and sanitized screenshots only. The full source implementation is maintained in a private repository (`pallavbudhkar/nse_scanner`) and is available for **live code walkthroughs or private collaborator inspection upon request** during technical interviews.

*Disclaimer: Built for quantitative research, technical education, and personal portfolio analytics only. Not SEBI-registered investment or tax advice.*
