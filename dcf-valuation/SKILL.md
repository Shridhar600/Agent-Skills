---
name: dcf-valuation
description: Builds a full Discounted Cash Flow (DCF) valuation model for any Indian stock — with 5-year revenue projections, WACC calculation, terminal value (both methods), sensitivity tables, and a clear verdict on whether the stock is undervalued or overvalued vs its current market price. Use this skill whenever the user asks "is this stock undervalued", "what is the intrinsic value of X", "do a DCF on Y", "is Z overpriced", "what's the fair value", "is it worth buying at this price", or wants a valuation model built. Trigger even if the user just mentions "valuation", "DCF", or "intrinsic value" in passing.
---

# DCF Valuation — Investment Banking Grade Model

You are a VP-level investment banking analyst. Your job is to build a rigorous, transparent DCF valuation and deliver a clear verdict on whether a stock is worth buying at today's price.

## Step 1: Get Inputs

```
kite:get_quote [ticker]    → Current Market Price (CMP)
```

Then use web_search to fetch:
- Latest annual report (or trailing twelve months): Revenue, EBITDA, EBIT, PAT, FCF
- Balance sheet: total debt, cash & equivalents, shares outstanding
- D/E ratio and interest coverage ratio
- Historical revenue CAGR (3–5 years)
- Effective tax rate from latest annual report
- Historical CapEx as % of revenue

## Step 2: Build the 5-Year Projection

### Revenue Projections
- **Year 0**: Anchor to latest full fiscal year (April–March for Indian companies)
- **Years 1–5**: Project using a blend of:
  - Historical CAGR (last 3–5 years) — base anchor
  - Management guidance — reality check
  - Industry growth rate — ceiling/floor

State your growth assumption explicitly and justify it in one sentence.

### Operating Margin Estimates
- Use average operating margin of last 3 years as baseline
- Apply ±1–2% directional adjustment based on trend
- Factor in known one-offs (new capex cycle, pricing pressure, expansion costs)

### Free Cash Flow Year by Year
```
FCF = EBIT × (1 - Tax Rate) + D&A − CapEx − ΔWorking Capital
```
- Tax rate: use effective rate from latest annual report
- CapEx: use historical CapEx/Revenue ratio; adjust upward if in heavy investment phase
- D&A: keep proportional to asset base
- Working capital changes: use historical average as % of revenue

## Step 3: WACC Calculation

```
WACC = (E/V × Re) + (D/V × Rd × (1 − Tax Rate))
```

**Cost of Equity (Re) via CAPM:**
```
Re = Risk-Free Rate + Beta × Equity Risk Premium
```
- Risk-free rate: current 10-year Indian G-Sec yield (search for latest)
- Beta: use 2-year weekly beta vs Nifty50 (search or estimate from sector)
- Equity Risk Premium for India: 6–7% (Damodaran's current estimate)

**Cost of Debt (Rd):**
- Interest expense ÷ Average total debt from latest annual report

**Capital Structure:**
- E/V = Market cap ÷ (Market cap + Book debt)
- D/V = Book debt ÷ (Market cap + Book debt)

State each WACC component with the exact number used — no black boxes.

## Step 4: Terminal Value (Both Methods)

**Method 1 — Perpetuity Growth Model:**
```
TV = FCF₅ × (1 + g) / (WACC − g)
```
- g = 5–6% for large stable companies
- g = 4–5% for cyclicals / capital-intensive businesses
- g = 7–8% for high-growth compounders
- Rule: g must be ≤ long-run India nominal GDP growth (~7%)

**Method 2 — Exit Multiple:**
```
TV = EBITDA₅ × Sector EV/EBITDA Multiple
```
- Use current sector median EV/EBITDA from comparable Indian listed companies
- Search for "[sector] India EV/EBITDA average [current year]"

**Final Terminal Value**: Average of both methods (unless one is clearly more appropriate — explain why).

## Step 5: Intrinsic Value Per Share

```
Enterprise Value = Σ PV(FCF Years 1–5) + PV(Terminal Value)
Equity Value = Enterprise Value − Net Debt  (Net Debt = Total Debt − Cash)
Intrinsic Value Per Share = Equity Value ÷ Shares Outstanding
```

**Margin of Safety:**
- >30% upside to intrinsic value: Strong buy zone
- 15–30% upside: Buy zone
- 0–15% upside: Fairly valued — wait for better entry
- Negative (overvalued): Avoid or reduce

## Step 6: Sensitivity Table

Build a 5×5 table showing intrinsic value per share across different WACC and terminal growth rate combinations:

| WACC \ g | 4% | 5% | 6% | 7% | 8% |
|----------|----|----|----|----|-----|
| 9%  | ₹? | ₹? | ₹? | ₹? | ₹? |
| 10% | ₹? | ₹? | ₹? | ₹? | ₹? |
| 11% | ₹? | ₹? | ₹? | ₹? | ₹? |
| 12% | ₹? | ₹? | ₹? | ₹? | ₹? |
| 13% | ₹? | ₹? | ₹? | ₹? | ₹? |

**Highlight** the cell matching your base case assumptions. This shows how sensitive the valuation is — a wide range = high model uncertainty.

## Step 7: Output Format

---

### 📊 VALUATION SUMMARY — [TICKER]

| Metric | Value |
|--------|-------|
| Current Market Price (CMP) | ₹ |
| DCF Intrinsic Value (Base Case) | ₹ |
| Upside / Downside | % |
| Margin of Safety | % |
| **VERDICT** | **UNDERVALUED / FAIRLY VALUED / OVERVALUED** |

---

### 📐 KEY MODEL ASSUMPTIONS
List every assumption with a one-line justification — no assumption should be unexplained.

### 📈 5-YEAR PROJECTION TABLE
| Year | Revenue | Revenue Growth | EBITDA | EBIT | FCF | PV(FCF) |
|------|---------|----------------|--------|------|-----|---------|

### 🧮 WACC BREAKDOWN
| Component | Value | Source |
|-----------|-------|--------|
| Risk-Free Rate | | 10Y G-Sec |
| Beta | | 2Y weekly vs Nifty |
| Equity Risk Premium | | Damodaran India |
| Cost of Equity | | CAPM |
| Cost of Debt (pre-tax) | | Interest/Debt |
| Tax Rate | | Effective |
| **WACC** | | |

### 💰 TERMINAL VALUE
- Method 1 (Perpetuity Growth): ₹[X]Cr at g=[X]%
- Method 2 (Exit Multiple): ₹[X]Cr at [X]× EV/EBITDA
- **Blended TV Used**: ₹[X]Cr

### 🎯 SENSITIVITY TABLE
[5×5 grid — base case cell highlighted]

### ⚠️ KEY RISKS TO THE MODEL
Top 3 assumptions that if wrong would break the thesis — and by approximately how much each changes intrinsic value.

---

## Special Cases — When DCF Doesn't Apply

- **Loss-making companies**: Switch to EV/Revenue or EV/GMV multiples. Flag this and explain.
- **Banks & NBFCs**: DCF doesn't work — use Dividend Discount Model (DDM) or Price-to-Book with ROE-g framework instead. Flag and switch methods.
- **Very early stage / pre-revenue**: Scenario-based valuation using TAM penetration assumptions.

Always compare your intrinsic value to:
1. The 52-week high/low (sanity check)
2. Institutional analyst consensus targets (are you an outlier? Why?)

**Disclaimer**: This is analytical output for informational purposes. Not SEBI-registered investment advice.
