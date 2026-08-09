# 01 — Opportunity Scan

15 specific, named problems across financial analytics, risk, accounting/FP&A, insurance, investment
research, financial data, fintech infrastructure, and fraud/financial-security analytics — scored
against your criteria.

Sources and reliability tiers: `sources.md`. Read that before quoting any number.

---

## What the research actually changed

Four findings moved the ranking more than anything else.

**1. The bottleneck is sales, not code.** Agency market data is blunt about it: monthly retainers run
$500–$2,000 for small business, $3,000–$8,000 mid-market, average around $3,200 — and the build "is
the cheap 10%. The reason most people never touch that number is the other 90%: getting to five
clients." Every idea below therefore gets scored on *time-to-first-customer*, not on how impressive
the tech is.

**2. The hottest-looking space is the worst space for you.** AI accounting is where the money and the
talent went — Basis is the first AI-native accounting unicorn at $1.15B, Quanta raised $15M. A
first-year student solo-competing against that is a bad trade. Crowded ≠ opportunity.

**3. Selling data to funds is a great asset and a terrible year-1 business.** The demand is
undeniable: large hedge funds ($1B+ AUM) spend $15–60M/year on alternative data, top-20 funds
$40–60M each, 94% of buy-side firms plan to increase spend. But look at the supply side —
**Databento raised $135M to reach $7.7M revenue.** Institutional data sales have 3–9 month
procurement cycles. Build the dataset as a background asset; don't expect it to pay rent in year one.
*(This corrects the timing in the first draft of this repo, which had you leading with a data
product.)*

**4. Regulation just created a fresh, quant-shaped opening.** On 17 April 2026 the Fed, OCC and FDIC
**rescinded SR 11-7** and replaced it with SR 26-2 / OCC Bulletin 2026-13 — risk-based, explicitly
covering AI/ML systems, and explicitly proportional for smaller institutions. Every community bank
and credit union now has to re-justify its model inventory under new rules. Model validation is
*literally quant work* (PSI, KS, AUC, calibration, backtesting, stability). This is the single most
quant-native commercial opportunity on the board — it's just slow to sell into.

---

## Scoring

Weights reflect your stated priorities — commercial potential weighted slightly above career value,
quant convergence treated as near-equally important because you restated it three times:

| Dimension | Weight |
|---|---|
| Commercial (Y1 revenue, ceiling, willingness to pay, recurring, speed to first customer) | 35% |
| Quant-roadmap convergence | 20% |
| Future-proof (AI-replacement risk, moat, market direction) | 18% |
| Feasibility for you *today* (beginner-startable, regulatory load, competition) | 15% |
| Internship / portfolio value | 12% |

Scores are 1–10. They are judgement calls, not measurements — the reasoning is what matters, and it's
in `02-top-five.md` for the finalists.

| # | Problem | Y1 cash | Ceiling | Quant | Future | Feasible | Career | **Total** |
|---|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 1 | **Investor + risk reporting infra for small investment firms** | 7 | 8 | 10 | 8 | 7 | 10 | **82** |
| 2 | **Submission / loss-run intake for small commercial insurance brokerages** | 9 | 9 | 4 | 8 | 8 | 6 | **76** |
| 3 | **Credit-risk scorecards + monitoring for niche lenders** | 5 | 9 | 10 | 9 | 4 | 9 | **74** |
| 4 | **AML alert triage & threshold tuning for fintechs / credit unions** | 4 | 9 | 9 | 9 | 4 | 9 | **72** |
| 5 | **Model validation & MRM documentation under SR 26-2** | 4 | 8 | 10 | 9 | 3 | 9 | **71** |
| 6 | Market/reference data plumbing for small funds & prop shops | 5 | 6 | 9 | 7 | 7 | 9 | **71** |
| 7 | Niche point-in-time alt-data product (jobs, pricing, funding rates, filings) | 2 | 9 | 10 | 10 | 6 | 10 | **70** |
| 8 | Commodity / energy procurement hedging analytics for mid-size industrials | 4 | 8 | 9 | 8 | 4 | 8 | **69** |
| 9 | Fractional-CFO client reporting + 13-week cash forecasting | 8 | 6 | 5 | 6 | 9 | 5 | **67** |
| 10 | Insurance appetite matching / market submission routing | 6 | 8 | 5 | 8 | 5 | 6 | **66** |
| 11 | Freight / logistics rate benchmarking & spend analytics | 6 | 7 | 7 | 7 | 6 | 6 | **66** |
| 12 | Chargeback / fraud analytics for SMB e-commerce | 6 | 6 | 7 | 6 | 6 | 6 | **63** |
| 13 | RIA compliance evidence automation for sub-10-person firms | 6 | 7 | 3 | 8 | 4 | 5 | **60** |
| 14 | Month-end close reconciliation for multi-entity SMBs | 7 | 7 | 3 | 6 | 6 | 4 | **58** |
| 15 | AP / invoice extraction + coding for bookkeeping firms | 8 | 7 | 2 | 5 | 5 | 3 | **57** |

---

## The pattern in the table

Read the columns, not the rows. There is a clean and slightly annoying diagonal:

> **The more quantitative the problem, the more money is in it — and the harder it is for a
> 19-year-old with no track record to get the first customer.**

Credit risk (#3), AML tuning (#4), and model validation (#5) score 9–10 on quant convergence and
8–9 on ceiling, and 3–4 on feasibility. Why: the buyer is a regulated institution, the sales cycle
runs 6–12 months through vendor risk assessment and SOC 2 questionnaires, and the buyer's own
licence is on the line — so they buy credentials as much as software.

Meanwhile the fast-cash rows (#15 AP extraction, #9 fractional-CFO reporting, #2 insurance intake)
score 8–9 on year-one revenue and 2–5 on quant convergence, because the work is document handling,
not statistics.

**The whole design problem is bridging that diagonal.** Two ways to do it, and only one is good:

❌ **Bad bridge:** start in fast-cash document work (say AP extraction), plan to "add analytics
later." The problem is the customer never wants the analytics from you. A bookkeeping firm that
hired you to extract invoices will not later buy risk models. You'd have built a business whose
ceiling is *faster data entry*, and your quant roadmap would run alongside it, unconnected. This is
the failure mode I'd most want you to avoid.

✅ **Good bridge:** start with the *operational* pain of a customer whose *analytical* pain is the
natural next purchase. Same buyer, same data, moving up their stack. You get paid in month 3 for
plumbing, and in month 18 for statistics, from the same logo.

That filter is what produces the pick. Only two verticals pass it cleanly — small investment firms
(#1 → #6 → #7) and niche lenders (#3 → credit models). Insurance (#2 → #10 → underwriting analytics)
passes but the analytics at the top are actuarial rather than markets.

---

## What got eliminated and why

**#15 AP/invoice extraction, #14 reconciliation** — best pure cash-flow scores on the board, but the
quant column is a 2–3 and there is no natural upstack toward markets or risk. Also the most heavily
funded competitive set in software right now. Eliminated on strategy, not on economics.

**#13 RIA compliance** — genuinely underserved: ComplySci at $15,000–$40,000/year is a poor fit for
firms under 10 supervised persons, SmartRIA sits at $200–500/month, almost no vendor publishes
pricing. Real gap. But compliance buyers are buying *someone to blame* — they want a credentialed
compliance name behind the product, which you cannot supply for years. Worst credibility mismatch on
the list relative to its payoff.

**#8 commodity hedging, #11 freight** — good quant, good money, but the buyer is a mid-size
industrial procurement department. Cold entry into industrial procurement without a network is slow,
and neither builds toward markets/trading.

**#7 alt-data product** — highest future-proof score on the board (10) and it stays in the plan, but
as a **background asset started on day one**, not as the business. See `03-the-pick.md`.

**#5 model validation** — the highest quant score, real regulatory tailwind, and I'd want you to hold
this as the **year-3 destination**, not the entry point.

---

Continue to `02-top-five.md` for the finalists in detail.
