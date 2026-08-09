# 04 — Alignment With The Quant Roadmap

> **Assumption:** mapped against a standard quant path — math → programming → data → statistics/ML →
> markets/microstructure → backtesting → portfolio & risk → interview prep. Send your exact roadmap
> and this gets re-cut line by line against it.

The claim is narrow and specific: **for the applied half of the roadmap, running this business is
not a substitute for the topic — it is the exercise set for that topic with real consequences
attached.** Where that isn't true, it's marked ❌.

---

| Roadmap topic | Where the business teaches it | Artifact produced |
|---|---|---|
| **Python (real, not tutorials)** | Every ingest, every transform, every report. You write it weekly because a client's report ships on the 3rd. | Production repo, tests, CI |
| **pandas / NumPy** | Positions, trades, returns, joins, resampling — the daily work | Reusable analytics library |
| **SQL + data modelling** | Storing positions and prices so queries stay correct and fast | Schema you can defend in interview |
| **Point-in-time correctness** | The design rule from day one: every record carries as-of and ingested-at | As-of query layer — a genuinely differentiating portfolio piece |
| **Lookahead & survivorship bias** | Not hand-wavable — a client's numbers are wrong if you get it wrong | Written bias policy + tests proving it |
| **Corporate actions, splits, delistings** | Required before any equity return series is usable | Adjustment engine |
| **Dirty data, outliers, bad ticks** | Every real feed is dirty; you'll build validation because you'll get burned once | Data-quality test suite |
| **Returns math (TWR vs MWR, compounding)** | The core of the reporting product | — |
| **Volatility, drawdown, Sharpe, tracking error** | Tier-1 and tier-2 deliverables | Risk report |
| **Descriptive stats & distributions** | Characterising client portfolios and your own dataset | — |
| **Hypothesis testing, multiple testing / p-hacking** | Year 2–3, when you evaluate whether anything in your data predicts anything | Research notebooks |
| **Factor models, exposure, attribution** | Tier-2 product feature — the direct application of linear algebra | Attribution engine |
| **Portfolio theory, VaR, stress testing** | Tier-2/3 product features | Risk analytics module |
| **Backtesting: slippage, costs, out-of-sample** | Tier-3, on data you own | Backtest engine |
| **Market microstructure** | Learned concretely when normalising venues: fees, tick sizes, session times, funding | Cross-venue normalisation docs |
| **APIs, auth, rate limits, retries, idempotency** | Every collector and every broker integration | Hardened ingestion framework |
| **Linux, cron, Docker, cloud, monitoring** | Reports run unattended at 4am or you lose the client | Deployed, monitored infra |
| **Git, testing, code review discipline** | Paying customers make this non-optional | Clean commit history |
| **Probability & statistics theory** | ⚠️ Applied, not derived | — |
| **Calculus, linear algebra, stochastic calculus** | ❌ Not covered — stays coursework | — |
| **C++ / low latency** | ❌ Not covered until you deliberately rewrite a hot path | — |
| **Brainteasers, mental math, probability puzzles** | ❌ Not covered — separate drilling | — |

---

## The honest read

The business covers **the entire applied half** — programming, data engineering, applied statistics,
portfolio and risk math, backtesting, market plumbing — at a depth most students never reach, because
students build toys and toys have no customers who notice when the numbers are wrong.

It does **not** cover the mathematical half or interview drilling. Those stay where they belong.

That split is not a flaw, it's the point. The math half is what York is already for and what you're
already paying for. The applied half is what university is worst at and what nearly every quant
intern applicant is missing. **The business plugs exactly the gap your degree leaves.**

```
York + self-study    →  probability, linear algebra, calculus, later stochastic calculus
The business         →  Python, SQL, data engineering, applied stats, risk, backtesting, ops
Separate drilling    →  brainteasers, mental math, probability puzzles   (2–3 h/week)
```

Three tracks, not six. That's the whole point of choosing a business that *is* the applied track
rather than one that competes with it.

---

## What this does for internship applications

Recruiting reality, from current guidance: a GitHub with substantial projects is one of the
strongest signals a candidate sends; relevant projects are the tiebreaker between similar
candidates, and a well-described backtesting project frequently decides it; mathematical maturity
matters more than memorised finance. Citadel Securities asks for links to technical work on some
internship applications. Jane Street's trading internship assumes no prior markets knowledge.

So: you are not behind for being a beginner, and the project *is* the differentiator.

Bullets that fall out of this business naturally:

- Built and operate production data infrastructure processing positions and trades for *N*
  investment firms; automated validation, reconciliation, alerting, 99%+ on-time delivery over
  *N* months.
- Designed a point-in-time storage layer guaranteeing no lookahead bias, verified by an automated
  as-of regression suite.
- Implemented return, attribution, exposure and risk analytics (TWR, drawdown, realised volatility,
  factor exposure) used in client investor reporting.
- Archived a proprietary daily dataset since *[date]*; *N* million records; built the backtesting
  framework on top of it.
- $*X*/month recurring revenue from *N* clients.

The reason this lands disproportionately well in quant specifically: every firm has been burned by
a research result that turned out to be a data bug. A candidate who can talk fluently about
**how they guarantee point-in-time correctness** is speaking the desk's internal language. That
conversation does not happen with someone whose project is a moving-average backtest.

It's also fully portable — a plain SWE internship reads the same bullets as "this person ships and
operates real systems."

---

## The compounding argument

Every hour on the business makes you a better quant; every hour of quant study makes the business
better. There is no split of attention.

A business that competed with the roadmap — tutoring, dropshipping, an unrelated agency — would take
hours out and give back only money. This one gives back money **and** roadmap progress **and** an
interview story **and** an appreciating dataset, from the same hour.

If the company makes $0 and dies in three years, you still hold: Python, data engineering, SQL,
applied statistics, portfolio and risk math, backtesting, markets domain knowledge, production ops,
a real GitHub, customer conversations, and sales experience. That is an unusually useful failure,
and it's most of the applied half of the roadmap.
