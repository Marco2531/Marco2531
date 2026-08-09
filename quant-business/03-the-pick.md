# 03 — The Pick

## The company

**Investment & risk infrastructure for small investment firms.**

You build and operate the data, reporting, and risk layer that small funds, family offices, prop
shops, and independent managers currently do by hand in Excel.

Entry offer, month 3: *"Your monthly investor pack and risk report, produced automatically and
correctly, by the third business day."*
Destination, year 3–5: the risk and research analytics layer those firms run on — plus the
proprietary dataset you accumulated along the way.

---

## Why this one and not #2

#2 (insurance intake) scored higher on year-one cash and I want to be explicit that I'm not picking
the highest-revenue-probability option.

I'm picking #1 because of the constraint you stated three separate times and weighted as near-equal
to money: **you want the business to be the applied half of your quant roadmap.** Insurance intake
is a genuinely better *pure business* bet for a 19-year-old — bigger reachable market, documented
$2,500–$30,000 deal sizes, 60–90 day customer ROI. But it would give you two years of building
document-extraction pipelines while your quant roadmap ran on a separate track. You'd make money and
learn engineering. You would not be "getting better in both ways."

Pick #1 gives up perhaps 30–40% of year-one revenue probability to buy total convergence: the math
your customer pays for is the math on your roadmap, and the interview story is the business itself.
That is the trade you asked for. If you'd rather have the money and accept the split,
`02-top-five.md` #2 is fully specified and I'd support that choice — but say so explicitly rather
than drifting into it.

---

## Ideal first customer (be this specific)

Not "investment firms." Your first five look like this:

- 1–8 people, $5M–200M AUM (or a prop shop with no external AUM at all)
- **Technical founder** — writes Python or at least reads it. Judges you on output, not age.
- Reports to external investors monthly or quarterly, or wants to start (pre-launch managers are
  the softest entry point — no incumbent process to displace)
- Currently doing it in Excel, or paying a fund admin they complain about
- Reachable without an introduction: X/Twitter, emerging-manager communities, crypto fund Discords,
  Substack fund letters, LinkedIn, CFA society events in Toronto

**Softest beachhead of all:** crypto funds and prop shops. Multi-venue data is a genuine mess, fund
admins serve them badly, the operators are young and technical, and nobody there cares that you're
in second year — they care whether the numbers tie out.

---

## The offer ladder

| Tier | What it is | Price | When |
|---|---|---|---|
| **0. Paid pilot** | One month's pack, built manually + scripts, for one client | $500–1,500 one-time | month 2–4 |
| **1. Reporting** | Automated monthly investor pack + risk summary | $1,000–2,500/mo | month 4–9 |
| **2. Reporting + risk** | Adds exposure/factor analytics, stress tests, drawdown attribution | $2,000–4,000/mo | year 2 |
| **3. Research layer** | Backtesting + data infrastructure they use internally | $3,000–6,000/mo | year 2–3 |
| **4. Data product** | The dataset you've been accumulating, sold separately | $99–5,000/mo | year 3+ |

**5 clients × $2,000 = $10,000/month.** That is the entire shape of your target. Not five hundred
customers — five. This is why B2B at this price point is the right structure for a solo student.

---

## V1 specification

Ruthlessly small. Build only this:

```
INGEST      one broker/custodian export (CSV or API) — positions + trades
VALIDATE    schema checks, duplicate detection, cash/position reconciliation,
            fail loudly rather than silently producing wrong numbers
STORE       Postgres. Every record carries as-of and ingested-at timestamps.
COMPUTE     P&L, returns (TWR), NAV, exposure by asset/sector, gross/net,
            realised volatility, max drawdown, benchmark comparison
RENDER      branded PDF + a simple password-protected web page
OPERATE     scheduled run, alert to you when anything breaks
```

Not in V1: multi-currency, multi-entity, fee waterfalls, tax lots, factor models, ML, a login system
with billing. Add each one only when a paying client asks and the price goes up.

**The one non-negotiable design rule:** every stored record carries both the timestamp it refers to
and the timestamp you learned it. That single discipline is what makes your data usable for research
later, and it is exactly the point-in-time correctness quant firms interview on. Get it right on day
one because retrofitting it is painful.

---

## Validation before you build anything

Three weeks, zero code:

1. List 100 target firms with names and contact routes.
2. Contact 40. The ask is not a sale — it's *"can I watch you do your month-end close for 30
   minutes?"* People say yes to that.
3. Have 10 real conversations. One question carries the whole thing: **"Walk me through exactly what
   happens between month-end and your investor letter going out."** Write down every step, every
   tool, every hour.
4. Offer three of them the paid pilot at $500–1,500.

**Decision rule:** if you can't get one paid pilot from 40 contacts, the problem is your targeting or
your pitch — fix and repeat once. If a second round of 40 also fails, switch to `02-top-five.md` #2.
Don't spend a year finding out.

---

## The background asset (start day one, costs ~$6/month)

Independently of clients, from week one, run a daily collector on **one** perishable public dataset
and never stop.

The four-part test for what to collect:
1. **Public but painful** — legally accessible, scattered or hostile format
2. **Perishable** — today's values are not retained anywhere; tomorrow they're gone
3. **Someone with a budget cares**
4. **A cron job and a cheap VPS can capture it**

Candidates: cross-venue crypto funding rates / basis / open interest; prediction-market and
sportsbook odds ticks with true timestamps; job postings mapped to public tickers; SEDAR+ Canadian
small-cap filings structured to tickers; product pricing and stock-outs for public retailers.

**Why this matters more than it looks.** The alt-data demand is not in doubt — large funds spend
$15–60M/year each, 94% of buy-side firms plan to increase spend, and web-scraped data is the single
largest category of it. What you cannot buy later is *history*. A competitor starting in 2028 cannot
go back and collect 2026. Every day this runs while you're in class, the asset appreciates.

Do **not** try to sell it in year one — Databento needed $135M of funding to reach $7.7M of revenue,
and institutional data procurement takes 3–9 months. Let it compound quietly. It becomes tier 4 of
the offer ladder, your best interview artifact, and, if you ever want it, the only plausible basis
for a solo trading edge.

---

## Switch triggers

Set these now, while you're unattached to the idea:

| Trigger | Action |
|---|---|
| 80 contacts, 0 paid pilots, by month 5 | Switch to #2 insurance intake. Keep the collector running. |
| First 3 clients all ask for the same *different* thing | Follow them. The customer picks the product. |
| A client asks for risk/factor analytics before month 12 | Say yes and raise the price. You've hit the upstack early. |
| You're coding more than 15 h/week during term and grades slip | Cut to maintenance. Grades are a hard gate for quant recruiting; the business is not. |
| Revenue passes $8K/month sustained | Re-plan properly — hiring, incorporation, whether this becomes the main thing |

---

## The 5-year arc

```
Y1   Reporting service. 3–5 clients. Python, pandas, SQL, ops. $2–8K/mo.
     Collector running since week 1.
Y2   Risk analytics layer. Volatility, exposure, stress tests, attribution.
     Your stats coursework enters the product. $8–20K/mo.
Y3   Research infrastructure + first data-product revenue. Backtesting engine.
     Quant internship applications go out with a real system behind them.
Y4+  Either: the analytics platform for small managers,
     or: pivot the same stack into credit-risk / model-validation work (#3/#5),
     which is where the highest quant-per-dollar work on the whole scan lives.
```

Notice that the year-4 destinations are #3 and #5 from the scan — the two highest quant scores, the
two you cannot start today. This path is how you become able to start them.

---

Continue to `04-quant-roadmap-alignment.md`.
