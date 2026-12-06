# 🏛️ NSE Institutional Delivery Radar & Portfolio Intelligence Suite — Architecture & Showcase

[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13-blue.svg)](https://www.python.org/downloads/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit%20%2B%20Plotly-FF4B4B.svg)](https://streamlit.io/)
[![Local AI](https://img.shields.io/badge/AI-Ollama%20Grounded%20RAG-7C3AED.svg)](https://ollama.com/)
[![NSE MCP](https://img.shields.io/badge/Protocol-Official%20NSE%20MCP-059669.svg)](docs/AI_AND_MCP_DESIGN.md)
[![Tests](https://img.shields.io/badge/QA-120%20Automated%20Unit%20Tests-10B981.svg)](docs/TESTING_AND_QA.md)
[![License](https://img.shields.io/badge/Source%20Code-Private%20%7C%20All%20Rights%20Reserved-334155.svg)](#source-code-access--intellectual-property)

> **Public Portfolio Showcase Repository.**  
> This repository presents the system architecture, quantitative algorithms, AI/MCP engineering design, QA verification strategy, and anonymized UI tour of **NSE Institutional Delivery Radar**. Full source code resides in a private repository and is available for live technical walkthroughs during interviews.

---

## 🎯 Executive Summary

**NSE Institutional Delivery Radar** is a full-stack quantitative equity screening, thematic wealth accumulation, and multi-broker portfolio tax intelligence platform built for the **Indian Equity Markets (NSE & BSE)**. The platform ingests daily exchange Bhavcopy files, F&O open interest, institutional FII/DII flows, and bulk/block deal feeds into a local **SQLAlchemy/SQLite** vault (with optional async **Supabase PostgreSQL** sync for public analytics) to detect high-conviction delivery breakouts, 52-week structural turning points, and multi-year thematic accumulation opportunities.

Built with **Python**, **Streamlit**, **Pandas**, **NumPy**, and **Plotly**, the application features live **Upstox API v2** (OAuth 2.0) Demat synchronization alongside a statutory FIFO trade book reconciler that computes Indian Finance Act 2024 STCG/LTCG tax liabilities, tax-loss harvesting opportunities, and CA-ready **OpenPyXL** Excel/ITR-2 exports, plus headless **Telegram** alerts and **FPDF2** manuals. A grounded RAG intelligence engine (**Ollama** running `qwen2.5`/`llama3.2` locally) streams privacy-preserving research dossiers anchored in verified financial filings, while integration with NSE’s official Streamable HTTP **Model Context Protocol (MCP)** servers provides zero-auth live benchmarks, market breadth, and upcoming corporate action risk alerts. Reliability is verified by **120 automated `unittest` cases** across five suites.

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
        RAG["Ollama Local Grounded<br/>RAG Equity Dossiers"]
        TAX["Statutory FIFO Lots &<br/>STCG/LTCG Tax Engine"]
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
| **📊 Delivery & Price Action Scanners** | Vectorized screening across 2,000+ NSE stocks for $\ge 2.0\times$ 10-day volume surges with high Demat delivery absorption; liquidity-tiered (`HDV`/`MDV`/`LDV`/`VLDV`); 52W Low Value Reversals, Stage-1 Base Coils, and Sector Counter-Trend Radars. | [`ARCHITECTURE.md`](docs/ARCHITECTURE.md#1-vectorized-breakout--price-action-pipelines) |
| **🏆 Confluent S&R & Conviction** | 100-point **5-Pillar Institutional Conviction Score (ICS)** plus **Confluent S&R Engine** combining 20-EMA/50-DMA support, SuperTrend, Volume Point of Control (VPOC), and anti-stop-hunting psychological buffers. | [`ARCHITECTURE.md`](docs/ARCHITECTURE.md#2-conviction-scoring--confluent-sr-engine) |
| **🏛️ India 2030 Mega-Trends** | Long-term compounding cockpit across 5 structural Indian growth themes (*Semiconductors & EMS, Renewables, Defence & Aerospace, Capital Goods, AI & Digital Infra*) with 0–100 Fundamental Moat scores and Dip Accumulation vs. Overextended classifiers. | [`ARCHITECTURE.md`](docs/ARCHITECTURE.md#3-india-2030-mega-trends--accumulation-engine) |
| **🔌 Official NSE MCP Integration** | Direct JSON-RPC 2.0 client connecting to `mcp.nseindia.in` Streamable HTTP servers with 60s caching and a 3-failure circuit breaker for live indices, exchange breadth, and upcoming corporate action ex-date risk banners. | [`AI_AND_MCP_DESIGN.md`](docs/AI_AND_MCP_DESIGN.md#2-official-nse-mcp-protocol-integration) |
| **🤖 Grounded Local AI (Ollama RAG)** | Streaming local LLM dossiers (`qwen2.5` / `llama3.2`) grounded strictly in verified Screener/yfinance fundamentals, 4-quarter P&L trendlines, peer valuation, news sentiment, and exact ATR parameters at `temperature=0.2`. | [`AI_AND_MCP_DESIGN.md`](docs/AI_AND_MCP_DESIGN.md#1-grounded-local-ai-dossiers-ollama-rag) |
| **💼 Multi-Demat & Indian Tax Engine** | OAuth 2.0 Upstox API v2 sync + multi-year CSV/Excel trade book FIFO lot reconstruction; Finance Act 2024 STCG (20%) & LTCG (12.5% above ₹1.25L exemption) engine with 330–365 day LTCG cliff alerts, Tax-Loss Harvesting, and ITR-2 `.xlsx` export. | [`ARCHITECTURE.md`](docs/ARCHITECTURE.md#4-multi-demat-fifo-accounting--indian-tax-engine) |
| **🧪 Verification & Auditability** | **120 automated `unittest` cases** across 5 isolated test suites plus automated forward OHLC accuracy evaluation and 6-factor weekly trading journal post-mortem auditing. | [`TESTING_AND_QA.md`](docs/TESTING_AND_QA.md) |

---

## 🛠️ Tech Stack

* **Core & Compute:** Python 3.10–3.13, Pandas, NumPy
* **Application & Charts:** Streamlit (`>=1.41`), Plotly (`>=5.20`)
* **Persistence:** SQLAlchemy ORM, SQLite (zero-cloud personal vault), PostgreSQL / Supabase (`psycopg2-binary`, `pg8000`)
* **AI & Exchange Protocols:** Ollama (local REST streaming), Official NSE MCP (JSON-RPC 2.0 over Streamable HTTP)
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

* 🏗️ [**System Architecture & Database Schema**](docs/ARCHITECTURE.md)
* 🤖 [**Local AI Grounded RAG & Official NSE MCP Design**](docs/AI_AND_MCP_DESIGN.md)
* 🧪 [**Testing, QA Strategy & Regression Coverage (120 Tests)**](docs/TESTING_AND_QA.md)

---

## ©️ Source Code Access & Intellectual Property

**Copyright © 2026 Pallav Budhkar. All Rights Reserved.**

This showcase repository contains architecture specifications, engineering documentation, and sanitized screenshots only. The full source implementation is maintained in a private repository (`pallavbudhkar/nse_scanner`) and is available for **live code walkthroughs or private collaborator inspection upon request** during technical interviews.

*Disclaimer: Built for quantitative research, technical education, and personal portfolio analytics only. Not SEBI-registered investment or tax advice.*
