# NSE Institutional Scanner — Metrics, Badges & Phrases Glossary

Plain-English definitions for every score, badge, strategy rail, target rationale, and technical tag across the **Action Board & Breakout Scanner**.

---

## Unified Recommendation Architecture (Action Board + Breakout Scanner)

Both workflows now live inside **one single page (`🎯 Action Board & Breakout Scanner`)** so you never get two contradicting stock counts or duplicate sizing tables:

- **Tab 1 — `🎯 Today's Actionable Basket`**: The **single source of BUY recommendations and Rupee share quantities**, combining up to 3 rails (Volume Breakouts, 52W-Low Value Reversals, 52W-High Coils) plus any custom/pinned stocks sized against your live Demat cash and active Sizing Strategy (`Deploy Full Capital` or `Strict 1% Risk Cap`).
- **Tab 2 — `📊 Breakout Universe & Brackets`**: Every single-day delivery breakout meeting technical filters (`Deliv >= 50%`, `Surge >= 2.0x`, `>= 25k shares`), filterable by Market Bracket, Delivery Tier, India 2030 Mega-Trend, and Accumulation History — with a 1-click **Pin to Action Basket** control.
- **Tab 3 — `🔬 Deep Chart, ICS Pillars & AI Dossier`**: Full multi-horizon ATR calculator, 6-pillar ICS meter, 60-day accumulation history, 4-quarter earnings/peers/news, candlestick chart, and streaming AI Dossier for any selected stock.

---

## 1. Core Institutional Metrics (Scores, Conviction, Ownership & Brokerage)

| Metric / Phrase | Plain-English Meaning |
| :--- | :--- |
| **ICS Score (`Conviction (ICS)`, e.g. `🟡 64/100`)** | A 0–100 quantitative score measuring institutional footprint across 5 pillars: Delivery Surge & Volume (25 pts), F&O Smart Money (20 pts), NSE Bulk/Block Deals (20 pts), Brokerage Consensus (20 pts), and Institutional + Promoter Ownership (15 pts), adjusted by Quarterly Earnings Momentum (-20 to +15 pts). **🟢 70–100** = High Conviction, **🟡 50–69** = Moderate Conviction (e.g., `64/100` means solid delivery/ownership or earnings support, missing one or two accelerators like F&O long build-up or bulk deals), **⚪ 0–49** = Early / Low Institutional Footprint. |
| **Conviction (`Conviction Reason`)** | A plain-English explanation of *why* the setup earned its Conviction — naming the dominant setup class or pillar drivers (for example, `Moderate Setup · Strong Delivery Surge + Inst/Promoter Base`, `🌟 Prime Value Reversal · Inst/Promoter Base`, or `🌟 Stage-1 Coil · Strong Delivery Surge`). Never duplicates the numeric `XX/100` ICS Score. |
| **Inst. Own (`institutional_holding_pct`)** | The **total percentage of all company equity shares held by Institutional Investors (`FIIs % + DIIs %`)**, sourced from Screener.in consolidated shareholding tables (or Yahoo `heldPercentInstitutions` strictly for ETFs). It measures total company share ownership — *not* percentage of public non-promoter free float. **🟢 >= 30%**, **🟡 15–29.9%**, **⚪ < 15%**. |
| **Brokerage & Broker Research** | **Brokerage** displays institutional analyst consensus rating + mean target upside `%` (e.g., `🟢 Buy (+22%)`, `🟢 Str Buy (+35%)`, `🟡 Hold (+5%)`), or `⚪ Unrated` when Screener.in lacks consensus analyst feeds (since Yahoo Finance fallback is disabled for corporate Indian equities). **Broker Research** shows named Indian brokerage notes (e.g., `🏛️ Motilal Oswal`) when synced, or `⚪ Uncovered` otherwise. |
| **Action Board Sizing Modes (`🚀 Deploy Full Capital` vs `🛡️ Strict 1% Risk Cap`)** | **Deploy Full Capital** divides your active deployable capital evenly across your chosen basket stocks (`Capital / N`) while still validating stop-loss sizing. **Strict 1% Risk Cap** caps maximum Rupee loss per stock at your Risk/Trade `%` (`default 1%`), which can hold excess cash in reserve if stop-loss distances are wide. |

## 2. Strategy Rails & Trade Setup Classifications

| Metric / Phrase | Plain-English Meaning |
| :--- | :--- |
| **🚀 Volume Breakout (Rail 1)** | A stock surging on `>= 2.0x` normal 20-day volume with `>= 50%` actual demat delivery, signaling fresh institutional custody accumulation rather than intraday speculation. |
| **🏛️ 52W Low Value / Value Accumulation (Rail 2A)** | A fundamentally vetted stock trading near its 52-week low (`within 25%`) that has stabilized and shows early buyer support or reversal confirmation. |
| **🌟 Prime Value Reversal** | Highest-quality Rail 2A setup: deeply discounted near its 52-week low with positive daily return, reclaimed 20-DMA trend support, and `>= 40%` delivery accumulation. |
| **🟡 Base Accumulation** | Early-stage 52W-Low value stock moving sideways above key support with healthy delivery, awaiting a stronger upward thrust above its 20-DMA. |
| **⚠️ Falling Knife / Unconfirmed Downtrend** | Stock near its 52-week low still closing weak below 20/50/200-DMAs. Automatically blocked from `[🟢 BUY]` recommendations on the Action Board to avoid catching a falling stock. |
| **🌟 52W High Coil / Stage-1 Coil / Stage-1 Consolidation / Tight Base Coil** | Market leader resting within `10%` below its 52-week high inside a calm, narrow trading band (`<= 12%` range), coiling for a fresh institutional breakout. |
| **🌟 Blue-Sky New 52WH** | Stage-1 leader already breaking above or sitting right on its 52-week high (`within 0.5%`), entering open territory with zero overhead trapped sellers. |
| **🧲 Deep Oversold Snapback** | Tactical Price Action Radar setup where a stock has stretched far below its 20-DMA with low RSI, flagged for a short-term rubber-band bounce. |
| **👤 Discretionary (Custom Stock)** | Any NSE stock manually added by symbol search outside automated scanners, scored on a `1–5` star fundamental + technical checklist alongside its `0–100` ICS Score. |

## 3. Stop-Loss & Target Rationales (SL / T1 / T2)

| Metric / Phrase | Plain-English Meaning |
| :--- | :--- |
| **🛡️ Anti-Hunt** | Stop Loss placed slightly *below* an obvious round-number magnet (like `₹500` or `₹1,000`) so normal intraday stop-hunting wicks do not knock you out prematurely. |
| **🎯 Front-Run** | Profit Target placed slightly *below* an obvious round-number ceiling (e.g., `₹998.50` instead of `₹1,000`) so your sell limit fills before heavy crowd profit-booking starts. |
| **🛡️ 2.0× ATR Adaptive Volatility Stop / Standard Volatility Stop** | Protective Stop Loss sized to `2×` the stock's 14-day Average True Range (`ATR`), giving volatile stocks natural breathing room while capping downside risk. |
| **🛡️ 52W Low + Swing Low Cushion / Consolidation Base Support Floor** | Stop Loss anchored just beneath a major chart floor (recent swing low, 20-DMA, or 52-week low) rather than a fixed percentage. |
| **🚀 Blue-Sky Price Discovery · 1:2 R:R Extension** | Applied when a stock trades at/above its 52-week high with no prior resistance overhead — Target 1 is projected cleanly at **2× your Stop-Loss risk** (`1:2 R:R`). |
| **🎯 1:2 Reward-to-Risk Structural Target / Resistance Breakout Target** | Target 1 placed at `2×` your Stop-Loss risk distance or just under the nearest major chart supply ceiling. |
| **🚀 1:3.5 Multi-Week Positional Runner** | Target 2 placed at **3.5× your initial risk**, letting strong multi-week winners compound further once Target 1 is cleared. |
| **🏛️ 50% 52W Range Midpoint Resistance** | For deeply beaten-down 52W-Low value stocks, Target 2 caps expectations near the halfway recovery point between 52W Low and 52W High where trapped holders often exit. |
| **🏛️ Consensus Brokerage Target Mean** | Target 2 aligned with institutional analysts' average fair-value price target when verified brokerage coverage exists. |

## 4. Repeat Breakouts, Candle Quality, Volume Tiers & F&O Signals

| Metric / Phrase | Plain-English Meaning |
| :--- | :--- |
| **🌱 Fresh Breakout (1st)** | First time in the last 30 days this stock qualified on the institutional breakout scan — an early entry before extended follow-through. |
| **🔥 Accumulation Cluster (2x / 3x in 30D)** | Flagged 2–3 times within 30 days, showing persistent multi-session institutional accumulation with high continuation probability. |
| **⚡ Extended Runner (4x+ in 30D)** | Flagged 4 or more times in 30 days — established uptrend, but late-stage; trail stops tightly and avoid chasing sharp spikes. |
| **🔄 52W-Low Base Watch** | Displayed on Rail 2A value setups that appeared multiple times near lows — tracks ongoing bottom-building rather than a momentum breakout count. |
| **HDV / MDV / LDV / VLDV (Delivery Value Tier)** | Institutional money size based on single-day delivery turnover (`Close × Delivery Qty`): **HDV** = High (`> ₹5 Cr`), **MDV** = Medium (`₹1–5 Cr`), **LDV** = Low (`₹20L–₹1 Cr`), **VLDV** = Very Low (`< ₹20L`). |
| **Strong Close near High 🟢 / Upper Mid-Range 🟡 / Overhead Wick Rejection ⚠️ (CLV %)** | Close Location Value (`CLV %`) shows where today's price closed between day Low (`0%`) and High (`100%`). `>= 70%` (`🟢`) signals strong closing demand; `< 40%` (`⚠️`) warns sellers pushed price back down. |
| **F&O Signals (`Long Build-up` / `Short Covering` / `Cash Only ⚪`)** | **Price Up + OI Up** = fresh institutional bullish futures contracts; **Price Up + OI Down** = bears buying back losing shorts (short squeeze); **Price Down + OI Up** = bearish shorting; **Price Down + OI Down** = long unwinding; **Cash Only ⚪** = non-F&O cash stock. |
| **ATR Mode (`14D OHLC` vs `3% Est.`)** | Shows whether the Average True Range (`ATR_14`) used to size your Stop Loss came from **14 real daily trading candles (`14D OHLC`)** or a conservative **`3%` price fallback (`3% Est.`)**. |

## 5. Valuation, Horizon, Market Brackets & Audit Statuses

| Metric / Phrase | Plain-English Meaning |
| :--- | :--- |
| **Valuation Tag (`Discount 🟢` / `Fair Value ⚪` / `Premium 🟡` / `Loss-making ⚠️`)** | Compares stock `P/E` against its Industry `P/E`: `<= -10%` below peers = **Discount 🟢**, within `±10%` = **Fair Value ⚪**, `>= +10%` above peers = **Premium 🟡**, negative/zero P/E = **Loss-making ⚠️**. |
| **Target Horizon (`📈 PosTrd (3–6 Weeks)` / `⚡ ShortSwng (3–10 Days)` / `🏛️ ShortInv (3–6 Months)`)** | Holding-period profile governing ATR Stop-Loss width (`2.0×`, `1.5×`, or `3.0× ATR`) and target projection horizon. |
| **Market Brackets (`🏆 NIFTY 50` .. `🌱 Emerging Microcap`)** | Official NSE index tiers (`NIFTY 50`, `NIFTY Next 50`, `NIFTY Midcap 150`, `NIFTY Smallcap 250`, and `Emerging Microcap` outside NIFTY 500). Microcaps enforce a strict `>= ₹1.0 Cr` delivery turnover liquidity floor. |
| **Action Tags (`[🟢 BUY]` / `[🟡 HOLD]` / `[⚠️ AVOID]` / `💼 PYRAMID`)** | `[🟢 BUY]` = actionable fresh setup fitting your capital; `[💼 PYRAMID]` = breakout in an existing profitable Self-Trading holding eligible to add carefully; `[⚠️ AVOID]` = paused by macro Risk-Off, falling-knife guard, over-concentration, or budget cap. |
| **System Audit Outcomes (`OPEN` / `TARGET_1_HIT` / `TARGET_2_HIT` / `STOP_LOSS_HIT`)** | Live automated tracking in `system_audit_log` measuring how historical scanner calls performed against their recorded Stop Loss, Target 1, and Target 2 prices. |
