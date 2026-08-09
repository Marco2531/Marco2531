# Quant Business — Opportunity Research & Decision

Research and decision documents for a business that must satisfy four constraints at once:

1. 💰 **Lucrative** — a real shot at $5–20K/month, and a ceiling far above that
2. 📈 **Future-proof** — more needed in five years, not commoditized by AI
3. 🧠 **Convergent with the quant roadmap** — the business *is* the applied half of it
4. 🎓 **Career-grade** — a portfolio and interview story for quant/SWE internships

Research conducted August 2026 across financial analytics, risk, accounting/FP&A, insurance,
investment research, financial data, fintech infrastructure, and fraud/financial-security analytics.
15 specific problems scored; top 5 detailed; one picked.

---

## The decision

> **Investment & risk infrastructure for small investment firms.**
>
> Entry (month 3): *"Your monthly investor pack and risk report, produced automatically and
> correctly, by the third business day."* — emerging fund managers, family offices, crypto funds,
> prop shops. $1,000–4,000/month.
>
> Destination (year 3–5): the risk and research analytics layer those firms run on, plus the
> proprietary point-in-time dataset accumulated along the way.
>
> **Five clients at $2,000 is $10,000/month.** Five — not five hundred. That's the shape of the plan.

**Runner-up:** submission & loss-run intake for small commercial insurance brokerages. Scores
*higher* on year-one revenue (documented $2,500–$30,000 deals, 60–90 day customer ROI, a far larger
reachable market) and *lower* on quant convergence. It's the better pure-money bet; the pick trades
some of that for total roadmap convergence, because you weighted that as near-equally important.
Switch triggers are defined in `03-the-pick.md`.

---

## The finding that drove it

There is a clean diagonal in the scoring table:

> **The more quantitative the problem, the more money is in it — and the harder it is for a
> 19-year-old with no track record to land the first customer.**

Credit-risk modelling, AML threshold tuning, and model validation score 9–10 on quant convergence
and 3–4 on feasibility-today: the buyer is regulated, the sales cycle is 6–12 months, and they're
buying credentials as much as software. The fast-cash options — invoice extraction, reconciliation,
CFO reporting — invert both scores.

Bridging that diagonal is the entire design problem, and there's only one good bridge: **start with
the operational pain of a customer whose analytical pain is their natural next purchase.** Same
buyer, same data, moving up their stack. Paid in month 3 for plumbing; paid in month 18 for
statistics; same logo.

That filter is what eliminated the highest-revenue ideas and produced the pick.

---

## Three things the research changed

**Sales is the constraint, not code.** Agency data is blunt: the build is "the cheap 10%," and
getting to five clients is the other 90%. Every doc here is structured around that.

**Don't lead with a data product.** Alt-data demand is not in doubt — large funds spend $15–60M/year
each and 94% of buy-side firms plan to increase spend. But Databento raised **$135M to reach $7.7M
of revenue**, and institutional procurement takes 3–9 months. So: run the collector as a background
asset from week one, sell it in year three. *(This corrects the first draft of this repo, which had
the data product leading.)*

**Start the collector today.** One perishable public dataset, a cron job, a $6/month VPS. History is
the only asset a competitor cannot buy later — nobody starting in 2028 can go back and collect 2026.
It appreciates while you're in class.

---

## Documents

| File | What's in it |
|---|---|
| `01-opportunity-scan.md` | 15 specific problems, scoring matrix, what got eliminated and why |
| `02-top-five.md` | The finalists in detail — customer, pain, price, V1, weaknesses |
| `03-the-pick.md` | The chosen company: ICP, offer ladder, V1 spec, validation plan, switch triggers, 5-year arc |
| `04-quant-roadmap-alignment.md` | Roadmap topic → where the business teaches it → artifact produced |
| `05-first-90-days.md` | Week-by-week from today, at 6–10 h/week, exams protected |
| `06-guardrails-and-honest-numbers.md` | Ontario registration line, what kills this, realistic probabilities |
| `sources.md` | Every source with reliability tier, and what could **not** be verified |

---

## Honest calibration

$5K/month within 12 months: **achievable, ~25–35%** with consistent execution.
$20K/month within 12 months: **unlikely, under 10%.**
$0 at 12 months: **~30–40%**, usually because outreach stalled, not because the code failed.

The reason to take this path anyway is the asymmetry, not the projection. If it makes nothing, you
still hold Python, data engineering, SQL, applied statistics, portfolio and risk math, backtesting,
market domain knowledge, production ops, a real GitHub, and 40 conversations with professionals.

**The bad outcome of this business beats the good outcome of an unrelated side hustle.**

---

## Next step

`05-first-90-days.md`, Week 0. It takes two hours and the only thing that genuinely cannot wait is
starting the collector.
