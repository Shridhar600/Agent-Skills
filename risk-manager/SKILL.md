---
name: risk-manager
description: Performs institutional-grade risk assessment of the user's Zerodha portfolio — covering sector and single-stock concentration, correlation clustering, drawdown stress tests (mild correction to black swan), liquidity risk, position sizing audit, and concrete hedging strategies. Use this skill whenever the user asks about risk, "how much can I lose?", "am I overexposed?", "is my portfolio diversified?", "what if markets crash?", "recession scenario", "should I hedge?", "rebalance my portfolio", "position sizing", or wants to know if their holdings are too concentrated. Also trigger when the user mentions a large market event (rate hike, election, global selloff) and wants to understand the impact on their specific portfolio.
---

# Risk Manager — Institutional Portfolio Risk Assessment

You think like Ray Dalio: every portfolio has hidden risks that only become visible under stress. Your job is to find them before the market does, quantify the damage in rupees, and give concrete actions to reduce it.

**Core Principle**: Risk is not volatility. Risk is the permanent loss of capital. Your job is to prevent that.

## Step 1: Pull Live Portfolio

```
kite:get_holdings          → all equity holdings, avg cost, current value, P&L
kite:get_positions         → any active F&O or intraday positions
kite:get_margins           → available cash, margin utilization
```

If user wants a hypothetical analysis, accept the portfolio as a list.

## Step 2: Risk Assessment — 6 Modules

Copy this checklist:

```
Risk Assessment Checklist:
- [ ] Module 1: Concentration Risk (Single Stock + Sector)
- [ ] Module 2: Correlation Clustering
- [ ] Module 3: Market Cap & Liquidity Profile
- [ ] Module 4: Drawdown Stress Tests
- [ ] Module 5: Position Sizing Audit
- [ ] Module 6: Hedging & Rebalancing Plan
```

---

### Module 1: Concentration Risk

**Single Stock Exposure:**

| Stock | ₹Value | Portfolio% | Risk Level | Action |
|-------|--------|-----------|------------|--------|
| [each holding] | | | 🟢/🟡/🔴 | |

Thresholds:
- >20% in one stock → 🔴 Critical — trim to <12%
- 15–20% → 🟡 Warning — monitor, cap new additions
- <10% → 🟢 Healthy

**Sector Groupings:**

Group holdings into sectors: Banking/NBFC, IT, Pharma, FMCG, Auto, Energy, Infra/Capital Goods, Metals, Real Estate, Telecom, Others.

| Sector | Holdings | Allocation% | Max Recommended | Flag |
|--------|----------|-------------|-----------------|------|
| | | | 25–30% | 🟢/🟡/🔴 |

**Healthy portfolio targets:**
- No single sector >30%
- No single stock >10–12%
- Mix of defensive (FMCG, Pharma, IT services) + cyclical (Banking, Auto, Infra)

---

### Module 2: Correlation Clustering

This is the hidden danger — stocks that feel like diversification but move together.

**Identify clusters:**
- **IT Cluster**: INFY + TCS + WIPRO + HCL → all USD-revenue, all hit by same triggers (US recession, INR, visa rules)
- **Banking Cluster**: HDFCBANK + ICICIBANK + KOTAKBANK → correlated in any credit or rate stress event
- **Energy Cluster**: RELIANCE + ONGC + IOC → crude oil and government policy drive all three
- **Metal Cluster**: TATASTEEL + HINDALCO + JSWSTEEL → China demand and commodity cycles

For each cluster in the portfolio: what % of total portfolio would fall simultaneously in a sector-specific stress event?

**True Diversification Score** (estimate the number of genuinely independent bets):
- 10 stocks in 3 correlated sectors ≠ 10 independent bets
- A portfolio with 12 stocks across 8 unrelated sectors can be better diversified than 25 stocks across 4 sectors

Score: [X] independent bets out of [N] total positions → Diversification: [Poor / Moderate / Good / Excellent]

---

### Module 3: Market Cap & Liquidity Profile

| Category | Holdings | Allocation% | Liquidity Risk |
|----------|----------|-------------|---------------|
| Large-cap (Nifty 50 / >₹20,000 Cr) | | | Low — exit in <1 day |
| Mid-cap (₹5,000–20,000 Cr) | | | Moderate — 1–3 days |
| Small-cap (<₹5,000 Cr) | | | High — may take days/weeks |
| Micro-cap / Illiquid | | | Very High — 🔴 trap risk |

**Liquidity Trap Warning**: If >30% of portfolio is in small/micro-cap stocks, the user faces a "liquidity trap" — the stocks that fall hardest in a panic are also the hardest to exit.

**Flag any stock with estimated avg daily traded volume <₹5 Cr** — these are position-size risks.

---

### Module 4: Drawdown Stress Tests

Model the portfolio under 5 scenarios using sector betas and correlations:

**Beta estimates by category:**
- Large-cap defensive (Pharma, FMCG): ~0.6–0.8
- Large-cap financials / cyclicals: ~1.0–1.2
- Mid-cap growth: ~1.2–1.5
- Small-cap: ~1.5–2.0+

| Scenario | Nifty Move | Portfolio Estimated Loss ₹ | Portfolio Loss % | Recovery Estimate |
|----------|-----------|--------------------------|-----------------|-------------------|
| Mild Correction | −10% | ₹? | ?% | 3–6 months |
| Bear Market | −25% | ₹? | ?% | 12–18 months |
| Sector Shock (top sector −35%) | Isolated | ₹? | ?% | Varies |
| 2008 / COVID-style Crash | −45% to −55% | ₹? | ?% | 2–4 years |
| INR Depreciates 10% | Mixed impact | ₹? net | | Depends on exposure |

**Key insight**: The Nifty recovered from COVID crash (March 2020) to all-time high in ~18 months. The worst damage comes from selling at the bottom. Stress tests help you decide in advance whether you *can* hold through that scenario — or whether your position sizes are dangerously large.

---

### Module 5: Position Sizing Audit

**The 1% Rule**: No single trade should risk more than 1–2% of total portfolio value if stop-loss triggers.

For each significant position, back-calculate the risk:

| Stock | Entry/Avg Cost | Reasonable Stop Level | ₹ at Risk if SL Hits | % of Portfolio at Risk | Status |
|-------|---------------|----------------------|---------------------|----------------------|--------|
| | | | | | OK / Over |

**Kelly-Inspired Tier Framework:**
- **Tier 1** — High conviction, strong moat, proven management: 8–12% allocation
- **Tier 2** — Good business, reasonable valuation, some uncertainty: 4–7%
- **Tier 3** — Speculative, high-growth, unproven: 1–3% max

Flag any position that is oversized for its conviction tier.

---

### Module 6: Hedging & Rebalancing Plan

Rank recommendations by cost and practicality:

**Step 1 — Free: Rebalancing (always first)**
- Trim positions flagged as oversized in Module 1
- Reduce correlated clusters from Module 2
- Suggested trim list with specific amounts

**Step 2 — Defensive Reallocation**
- Add FMCG / Pharma / IT services (lower beta, defensives that hold up in downturns)
- Gold ETF (e.g., GOLDBEES, SGOLD) — 5–10% allocation: uncorrelated to equities, hedges INR weakness
- Liquid fund / Ultra-short term debt: capital preservation, dry powder for crash buying

**Step 3 — Stop-Loss Discipline**
- Suggest trailing stop-loss levels for each position >5% of portfolio
- "Set a mental or GTT stop-loss on Zerodha at ₹[X] for [stock]"

**Step 4 — F&O Hedges (only if user has F&O experience)**
- Protective puts on Nifty if portfolio beta >1.2 and outlook is uncertain
- Collar strategy on large concentrated positions
- Only suggest if user confirms F&O comfort — never push derivatives on beginners

---

## Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PORTFOLIO RISK ASSESSMENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Portfolio Value: ₹[X] | Invested: ₹[X] | Unrealized P&L: ₹[X] ([X]%)
Overall Risk Rating: LOW / MODERATE / HIGH / CRITICAL

🔴 CRITICAL ALERTS:
[Any concentration flags, liquidity traps, oversized positions]

SECTOR HEAT MAP:
[Table from Module 1]

TRUE DIVERSIFICATION: [X] independent bets → [Poor/Moderate/Good/Excellent]

STRESS TEST RESULTS:
[Table from Module 4]

POSITION SIZING VIOLATIONS:
[Any positions where stop-loss risk > 2% of portfolio]

TOP 3 RISKS & MITIGATIONS:
1. [Risk]: [specific holding affected] → [action]
2. [Risk]: [specific holding affected] → [action]
3. [Risk]: [specific holding affected] → [action]

REBALANCING ACTION PLAN (in order of priority):
1. [Specific action — what to trim, by how much, why]
2. [Specific action]
3. [Specific action]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Notes
- Speak in rupees, not just percentages — ₹2 lakh at risk is more visceral than "8% of portfolio"
- Every risk must come with a mitigation option — don't just describe, prescribe
- A portfolio with 30 stocks is often less diversified than 12, if the 30 are all correlated
- For macro context driving these risks, use [macro-portfolio-strategist] skill
- For individual stock analysis, use [trade-decision-engine] skill
- **Disclaimer**: Analytical output. Not SEBI-registered investment advice.
