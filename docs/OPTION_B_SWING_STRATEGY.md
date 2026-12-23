# 📘 Option B Swing Discipline, Real-Cost Sizing & 14% MF Benchmark (`v4.0.0`)

This engineering specification documents the **`v4.0.0` Option B Strategy Architecture** inside **NSE Institutional Delivery Radar**, detailing how real Indian broker delivery charges, minimum order sizing optimization, persistent trade-book reconciliation, and opportunity-cost benchmarking eliminate fee drag in compact retail swing accounts.

---

## 1. Fee-Drag Mathematics Under Upstox Equity Delivery (`₹30` Cap Schedule)

Empirically verifying executed Equity Delivery orders via Upstox **`GET /v2/charges/brokerage`** reveals the exact round-trip toll per closed swing trade:

$$\text{Brokerage}_{\text{leg}} = \min\!\left(\text{₹}30.00,\; 2.5\% \times \text{Gross Value}\right), \quad \text{DP}_{\text{sell}} = \text{₹}20.00 \times 1.18 = \text{₹}23.60$$

Added to statutory exchange/government levies (`STT 0.1%` each side, `Stamp Duty 0.015%` buy side, `Exchange + SEBI + IPFT ~0.00317%`, and `18% GST` on brokerage + exchange fees), the minimum fixed-fee toll on a small delivery round-trip (`₹1,500–₹15,000` notional) is approximately **`₹98–₹125`**:

| Order Notional | Est. Round-Trip Fees | Instant Fee Drag (%) | Strategy Verdict |
| :---: | :---: | :---: | :--- |
| `₹1,500` (Micro-Lot) | `~₹98` | **`6.53%`** | Rejected (`HIGH_FEE_DRAG` destroys edge) |
| `₹5,000` | `~₹108` | **`2.16%`** | Sub-Optimal for Short Swings |
| **`₹10,000+` (`Option B`)** | **`~₹118`** | **`≤ 1.18%`** | **Viable (`Net R:R ≥ 2.00:1` Achievable)** |
| **`₹12,500` (`2 Slots / ₹25k`)** | **`~₹125`** | **`1.00%`** | **Optimal Concentration Tier** |

---

## 2. Option B Quantitative Sizing & Concentrator Gates

Implemented in `recommendations_engine.py` (`apply_position_sizing`, `select_fee_optimal_basket`, `build_basket_permutation_matrix`):

```mermaid
flowchart TD
    Cash["Available Free Cash"] --> CheckFloor{"Free Cash >= ₹10,000<br/>Min Order Floor?"}
    CheckFloor -- No --> HoldCash["⏳ Hold Cash Mode Active<br/>(0 Selected Picks; Preserves Capital)"]
    CheckFloor -- Yes --> Slots["Cap Concurrent Slots<br/>max_slots = floor(Free Cash / ₹10,000)"]
    Slots --> Filter["Screen Setups Across 4 Strict Gates:<br/>1. Order Outlay >= ₹10,000<br/>2. Positional T1 Upside >= +10.0%<br/>3. Round-Trip Fee Drag <= 1.25%<br/>4. Fee-Adjusted Net R:R >= 2.00:1"]
    Filter --> Pass{"Valid Setups Found?"}
    Pass -- No --> HoldCash
    Pass -- Yes --> Output["Concentrate into K <= 2 Optimal Picks<br/>+ Live 9:45 AM VWAP Gate Confirmation"]
```

- **Dynamic Slot Capping:** On a `₹25,000` pool, concurrency is automatically capped at **`Max 2 Active Slots`** (`~₹12,500` per trade) so multiple micro-positions never fracture fee efficiency.
- **Hold Cash Discipline:** When `Free Cash < ₹10,000`, `select_fee_optimal_basket` cleanly sets `hold_cash=True` and empties automated execution cards rather than suggesting undersized trades.

---

## 3. Persistent Broker Trade Book & Auto Fee-Drift Calibration

- **Order-Level Charge Splitting (`upstox_sync_engine.py`):** Multiple partial fills sharing a single broker `order_id` (e.g., 5 exchange fills for one 14-share order) are grouped before calling `/v2/charges/brokerage` once, then allocated proportionally so flat brokerage caps and `₹23.60` DP fees are never multiplied across partial executions.
- **Multi-FY Trade Book & Same-Day Settlement (`broker_trade_book`):** Combines Upstox Day Trade Book, Executed Order Book, T+0 Positions, and up to 6+ months (`~180D`) of `/v2/charges/historical-trades` paginated by Indian FY windows into FIFO lot reconciliation — automatically settling same-day Buy → Sell round-trips (Target/SL exits) with exact per-fill tax & brokerage accounting.
- **Automated Rate-Drift Monitor (`detect_and_update_fee_profile_from_api`):** Compares live Upstox charge API responses (`brokerage`, `dp_plan.min_expense`, `stt`, `stamp_duty`, `exchange_sebi_fees`) against persisted rates (`data/broker_fee_profile.json`, refreshed at least weekly) and auto-calibrates formulas on any broker/statutory rate change.

---

## 4. Walk-Away Net Profit & 14% Mutual Fund Opportunity Benchmark

- **Walk-Away Liquidation Snapshot (`calculate_real_net_profit_snapshot`):** Deducts recorded entry charges, estimated exit brokerage + `₹23.60` CDSL DP fee + statutory levies, and **Section 48 deductible non-STT fee-adjusted Finance Act 2024 STCG (`20%`) / LTCG (`12.5%` above ₹1.25L)** to surface exact **Real In-Hand Net Profit**.
- **Cashflow-Weighted `14% CAGR` Hurdle (`calculate_mf_benchmark_comparison`):** Compounds every `INITIAL_CAPITAL`, `DEPOSIT`, and `WITHDRAWAL` cashflow entry in `capital_ledger` from its exact calendar timestamp at `14.0% CAGR` to compare net walk-away swing strategy performance (open + booked) against a passive equity mutual fund (`+3.28%` per 90-day quarterly checkpoint).

---

## 5. Dedicated India 2030 Long-Term SIP Separation

To prevent short-term swing sizing rules from conflating with multi-year compounding:
- **Demat Role Segregation:** Upstox remains dedicated to Option B Swing Trading (`1–6 weeks`), while long-term compounding (`Pallav ICICI Direct`) runs **India 2030 Mega-Trends** with recurring Equity SIPs.
- **Fee-Smart Low-Ticket Consolidation:** Monthly SIP allocations below `₹2,500` automatically consolidate into Bi-Monthly or Quarterly tranches (`≥ ₹2,500–₹4,500`), maintaining `Uncapped Targets` and `-12%` 200-DMA Thesis Check levels without premature stop-outs.
