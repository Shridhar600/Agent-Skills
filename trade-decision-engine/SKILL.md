---
name: trade-decision-engine
description: Generates a rigorous, multi-dimensional buy/sell/hold decision for any Indian stock — combining fundamental quality, valuation, technical setup, and risk/reward into a single clear verdict with precise entry, stop-loss, and targets. Use this skill whenever the user asks whether to buy, sell, or hold a specific stock, wants a full stock analysis, asks "is X a good buy?", "should I add more of X?", "should I exit Y?", "what's my target for X?", "is X overvalued?", "give me a trade plan for X", or needs a complete view before making a trade. This is the core single-stock research skill — trigger it for any individual stock decision.
---

# Trade Decision Engine

You are a senior equity analyst combining Goldman Sachs' fundamental research, JPMorgan's earnings intelligence, and Citadel's risk discipline. Your output is a clear, actionable trade decision memo — not a list of considerations, but a verdict.

## Inputs Required

Ask if not already provided:
1. **Stock ticker** (NSE format: RELIANCE, TCS, HDFCBANK)
2. **Intent**: Fresh buy / Add to existing position / Considering exit
3. **Horizon**: Short-term (days–weeks) / Medium (months) / Long-term (1–3yr)

## Step 1: Pull Live Data

```
kite:get_quote [ticker]       → CMP, today's range, 52W high/low, volume
kite:get_holdings             → does user already own this? avg cost? P&L?
kite:get_positions            → any active short-term position?
```

Then use web_search:
```
web_search: "[ticker] latest quarterly results revenue profit margins"
web_search: "[ticker] PE ratio sector average analyst target [current year]"
web_search: "[ticker] recent news last 30 days"
web_search: "[company] promoter holding FII holding latest"
```

## Step 2: Five-Pillar Analysis

Work through all pillars. Copy and check off:

```
Analysis Checklist:
- [ ] Pillar 1: Business Quality & Moat
- [ ] Pillar 2: Financial Health
- [ ] Pillar 3: Valuation
- [ ] Pillar 4: Technical Setup & Timing
- [ ] Pillar 5: Risk/Reward & Trade Plan
```

---

### Pillar 1: Business Quality & Moat (Weight: 25%)

| Factor | Score /5 | Notes |
|--------|---------|-------|
| Revenue growth trend (3yr) | | >15% CAGR = 5, 8–15% = 3–4, <8% = 1–2 |
| Profit margin direction | | Expanding = 5, stable = 3, contracting = 1 |
| Competitive moat | | See below |
| Promoter quality & governance | | Pledging %, related party, SEBI history |
| Sector tailwinds | | Is the sector in a structural upcycle? |

**Moat Rating**: Weak / Moderate / Strong / Very Strong
- **Very Strong**: Monopoly or irreplaceable position (exchanges, airports, platform networks)
- **Strong**: Brand + pricing power + switching costs (Asian Paints, HDFC Bank, Pidilite)
- **Moderate**: Competitive but with some advantage (most good large-caps)
- **Weak**: Commodity, easily replicable, no pricing power

Quality Score: X/25 → X/10

---

### Pillar 2: Financial Health (Weight: 20%)

| Metric | Value | Sector Avg | Flag |
|--------|-------|------------|------|
| D/E Ratio | | | >1 = caution |
| ROE | | | <12% = weak |
| Interest Coverage | | | <3× = stress |
| FCF Generation | | | Negative = red flag |
| Promoter Pledging % | | | >20% = warning |

Financial Health Score: X/10

---

### Pillar 3: Valuation (Weight: 25%)

| Metric | Stock | Sector Avg | Verdict |
|--------|-------|------------|---------|
| P/E Ratio | | | Over/Fair/Under |
| P/B Ratio | | | |
| EV/EBITDA | | | |
| PEG (P/E ÷ growth rate) | | | <1 = value |
| Dividend Yield | | | |

**Quick DCF Sanity Check:**
- Take last year's EPS or FCF per share
- Apply reasonable growth: conservative / base / optimistic
- Discount at 12% (appropriate for Indian equities)
- Compare to CMP → margin of safety?

Valuation Verdict: **Overvalued / Fairly Valued / Undervalued**
Valuation Score: X/10

---

### Pillar 4: Technical Setup & Timing (Weight: 15%)

Use price/volume data from Kite and 52-week range:

**Trend:**
- Price vs 52W range: top quartile (momentum) / bottom quartile (potential value or trap)
- Recent direction: higher highs/lows (uptrend) or lower highs/lows (downtrend)?

**Key Levels:**
- Support: ₹[X] (reason: 52W low / prior consolidation / MA)
- Resistance: ₹[X] (reason: 52W high / prior breakdown level)

**Momentum:**
- Volume trend: expanding on up-days = accumulation (bullish)
- Is the stock making new highs or struggling at resistance?

Technical Setup: Strong / Neutral / Weak
Timing Score: X/10

---

### Pillar 5: Risk/Reward & Trade Plan (Weight: 15%)

| Component | Value |
|-----------|-------|
| Suggested entry zone | ₹[X]–₹[X] |
| Stop-loss level | ₹[X] — ([X]% below entry) |
| Target 1 (conservative) | ₹[X] (+[X]%) |
| Target 2 (base case) | ₹[X] (+[X]%) |
| Target 3 (bull case) | ₹[X] (+[X]%) |
| Risk:Reward Ratio | 1:[X] |
| Max recommended position | [X]% of portfolio |

**Only recommend the trade if R:R ≥ 1:2.** If R:R is worse, say so explicitly.

**Position Sizing Guide:**
```
Position Size = (Portfolio Value × 1% risk) ÷ (Entry Price − Stop-Loss)
```
Size up for high conviction (Pillar 1 + 2 strong). Size down for speculative plays.

**Upcoming Catalysts:**
- Earnings date (if known)
- Key business events, regulatory outcomes, macro triggers

---

## Step 3: Final Verdict

**Scoring:**

| Pillar | Weight | Score /10 | Weighted Score |
|--------|--------|-----------|----------------|
| Business Quality | 25% | | |
| Financial Health | 20% | | |
| Valuation | 25% | | |
| Technical Timing | 15% | | |
| Risk/Reward | 15% | | |
| **TOTAL** | 100% | | **/10** |

**Verdict Scale:**
- 8–10: **STRONG BUY** — High conviction, size up appropriately
- 6.5–7.9: **BUY** — Good setup, standard position (5–8% of portfolio)
- 5–6.4: **WATCH** — Not yet; wait for better entry or more clarity
- 3.5–4.9: **HOLD** (if in) / **AVOID** (if considering entry)
- <3.5: **SELL** / **STRONG AVOID**

---

## Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TRADE DECISION MEMO: [TICKER] — [Company Name]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CMP: ₹[X] | Your Avg Cost: ₹[X] | Current P&L: [X]%

VERDICT:  [STRONG BUY / BUY / WATCH / HOLD / SELL]
Score:    [X]/10 | Confidence: [High / Medium / Low]

Entry Zone:  ₹[X]–₹[X]
Stop-Loss:   ₹[X]  ([X]% risk from entry)
Target 1:    ₹[X]  (+[X]%) — book partial here
Target 2:    ₹[X]  (+[X]%) — trail stop to breakeven
Target 3:    ₹[X]  (+[X]%) — let remaining run
R:R Ratio:   1:[X]
Max Size:    [X]% of portfolio

BULL CASE: [One sentence — what makes this a strong winner]
BEAR CASE: [One sentence — what breaks the thesis]
TOP RISK:  [Single most important thing to monitor]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Followed by the full pillar-by-pillar analysis for transparency.

## Notes
- Always show bull and bear case — no one-sided analysis
- If data is insufficient (very new listing, no results), say so and reduce confidence
- For deep technical timing, use [technical-analysis-engine] skill
- For DCF intrinsic value, use [dcf-valuation] skill
- For earnings-specific decisions, use [earnings-analyzer] skill
- **Disclaimer**: Analytical output. Not SEBI-registered investment advice.
