# 02 — The Top Five, In Detail

Each one: who pays, what hurts, what V1 is, how you validate *before* building, what you'd have to
learn, and where it goes. Honest weaknesses included — that's the useful part.

---

## #1 — Investor & risk reporting infrastructure for small investment firms

**Customer.** Emerging fund managers ($5–200M AUM), family offices, crypto funds, small prop shops,
SMA/model-portfolio managers, and RIAs running their own strategies. Owner-operated. No IT
department. Usually 1–8 people, at least one of whom is technical.

**The pain.** Every month the PM or the ops person spends two to five days assembling the same thing:
pull positions and trades from the broker/custodian, reconcile them, compute P&L and NAV, build
exposure and attribution tables, produce a drawdown and volatility summary, benchmark it, and paste
it all into a branded PDF for investors. It's done in Excel, at 11pm, by the most expensive person
in the firm. Fund administrators charge real money and are slow; below a certain AUM the manager just
eats the work themselves.

**What they'd pay for.** "Your investor pack and risk report, generated automatically, correct every
time, by the 3rd business day." $1,000–4,000/month depending on complexity and number of vehicles.

**Why the price holds.** This is not a nice-to-have — investor reporting is contractual. And the
comparison isn't "another SaaS subscription," it's "days of the founder's month" or "a fund admin
invoice." That's why five clients gets you to $10K/month rather than needing five hundred.

**V1 (deliberately small).** One client, one strategy. Ingest a CSV or broker API export → validated
positions/trades store → compute P&L, exposure by sector/asset, gross/net, drawdown, realised vol,
benchmark comparison → render a branded PDF + a simple web page. That's it. No multi-currency, no
multi-entity, no fee waterfalls until someone pays you to add them.

**How you validate before building.** Ten conversations with emerging managers (Twitter/X,
LinkedIn, emerging-manager Slack/Discord communities, local CFA society events, r/quant-adjacent
forums). One question does the work: *"Walk me through exactly what you do between month-end and
sending your investor letter."* If three of ten offer to pay you to take it away, build. If none do,
you learned that in three weeks instead of a year.

**What you'd have to learn.** Python + pandas, file/API ingestion, a database, and the reporting math
(returns, TWR vs money-weighted, drawdown, volatility, attribution). That reporting math *is* early
quant coursework, applied. You do not need calculus to start.

**Where it goes.** Reporting → risk analytics (factor exposure, stress tests, VaR) → research
infrastructure (backtesting on the data you now hold) → your own data products. Every step upward is
a step further into the quant roadmap, sold to the same customer who already trusts you.

**Honest weaknesses.** Smaller pool of prospects than insurance or accounting — you need to find
maybe 200 to close 5. Trust barrier: you're 19 and handling a manager's book. Mitigate by starting
with the least institutional, most technical segment (crypto funds, prop shops, pre-launch managers)
who judge output rather than pedigree, and by touching *read-only* data — no custody, no trading
authority, no advice.

---

## #2 — Submission & loss-run intake for small commercial insurance brokerages

**Customer.** 10–30 person commercial P&C brokerages and MGAs. Thousands of them, owner-operated,
reachable, and they answer the phone.

**The pain.** Getting from a completed application to a carrier-ready submission averages **45–90
minutes of manual re-keying** per submission; automated extraction cuts it to under 10 reviewed
minutes. Loss-run extraction is the same story. Producers do this instead of selling.

**What they'd pay for.** Documented in the market already: **$2,500 for a single ACORD-intake
automation up to ~$30,000 for a full brokerage stack**, with most 10–30 person brokerages reaching
ROI in 60–90 days. Retainers follow.

**Why it scores highest on money.** Unambiguous pain, quantified ROI, a buyer who can say yes alone,
and an educated market — 76% of US insurers already have gen-AI in production, so you're not
explaining the category, only your version of it. Carrier-focused vendors (Pibit, FurtherAI, Convr)
have gone upmarket, leaving small brokerages underserved.

**V1.** Email inbox → parse ACORD forms and loss runs → structured record → push into their AMS →
flag low-confidence fields for human review. Sell the reviewed-minutes saved, not the AI.

**Where it goes.** Intake → appetite matching and market routing → **loss-ratio and
frequency-severity analytics** → MGA-grade pricing → potentially your own program. That top rung is
real quant (GLMs, credibility theory, tail risk, Monte Carlo) and it's where insurance money
actually is.

**Honest weakness.** Years 1–2 are document extraction. The quant column is a 4. If you take this
path you accept two years of your business teaching you engineering rather than statistics — and the
statistics it eventually teaches you are actuarial, not markets. Best pure-business answer on the
board; second-best answer to *your* question.

---

## #3 — Credit-risk scorecards & portfolio monitoring for niche lenders

**Customer.** Equipment finance shops, invoice factors, merchant cash advance providers, private
credit funds, specialty consumer lenders. Small, entrepreneurial, unregulated-to-lightly-regulated,
and increasingly numerous as private credit grows.

**The pain.** They underwrite on gut and a spreadsheet. They have years of loan performance data
nobody has ever modelled. They cannot afford a quant, and a Big-4 engagement is absurd for their
size.

**What they'd pay for.** A scorecard built on their own book, plus monthly portfolio monitoring —
vintage curves, roll rates, delinquency migration, concentration, early-warning flags. Project fees
$5,000–25,000; monitoring retainers $1,500–5,000/month.

**Why it's exciting.** This is *pure quant work you get paid for*: logistic regression / GLMs,
PD-LGD-EAD, KS and AUC, PSI stability, out-of-time validation, calibration. The exact toolkit as
model validation, on a customer who can decide in one meeting.

**Honest weakness — and it's the decisive one.** You cannot do this yet. Building a credit scorecard
you don't understand and selling it to someone who lends real money against it is both commercially
and ethically wrong. This is the **year 2–3 upgrade**, not the entry. Feasibility 4/10 is doing the
work in that score.

---

## #4 — AML alert triage & threshold tuning for fintechs and credit unions

**Customer.** Small fintechs, MSBs, crypto exchanges, credit unions.

**The pain.** **85–95% of AML alerts are false positives** — some institutions run 95–98%. **57% of
compliance costs are attributable to false positives.** Well-tuned rules get to 30–40%; properly
trained adaptive models reach 5–15%. Analysts drown, and the genuine alert gets three minutes
alongside the noise.

**What they'd pay for.** Threshold tuning with defensible statistical evidence (above/below-the-line
testing), alert triage scoring, and the documentation an examiner will accept.

**Why it's strategically great.** Regulatory forcing function = non-discretionary budget. AI can't
commoditize it, because what's being bought is *independent, documented, defensible* evidence —
independence is structurally required, which is a moat no model can erase.

**Honest weakness.** Longest sales cycle on the board. Vendor risk assessments, SOC 2, procurement.
Year-1 revenue realistically zero. Keep it on the map as a destination.

---

## #5 — Model validation & MRM documentation under SR 26-2

**Customer.** Community banks and credit unions ($1–10B assets), plus fintechs deploying AI models.

**The pain.** SR 11-7 was rescinded on 17 April 2026 and replaced by SR 26-2 / OCC 2026-13. Validation
frequency is now a function of materiality and change velocity rather than a default annual cycle,
the definition of "model" narrowed, expectations are explicitly proportional for community
institutions — and there are new provisions for AI/ML systems. Every small institution is currently
re-reading its model inventory, and most are deploying vendor AI they cannot validate.

**What they'd pay for.** Independent validation reports, model inventories, monitoring dashboards,
examiner-ready runbooks. Validators bill $150–300/hour.

**Why it's the best long-term destination for you specifically.** The deliverable *is* a quant
research report. Nothing else on this list converts your roadmap into invoices as directly.

**Honest weakness.** Feasibility 3/10 today. Requires statistical credibility you won't have for
2–3 years, and buyers will ask about your credentials in the first meeting. This is where the
business *arrives*, not where it starts.

---

Continue to `03-the-pick.md`.
