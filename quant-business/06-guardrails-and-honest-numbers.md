# 06 — Guardrails, Risks, and Honest Numbers

---

## Part 1 — The legal line

**Not legal advice.** Get a Canadian securities lawyer before you take money from anyone in
investment management. Below is the shape of the issue so you know what to ask.

In Ontario, any business **advising on or trading in securities**, or **managing investment funds**,
must be registered under the *Securities Act* unless an exemption applies. There is an exemption for
advice that is **not tailored to the recipient's needs** — but you should not build a business that
depends on threading that needle.

**Stay on the safe side of the line by construction:**

| ✅ Do | ❌ Don't |
|---|---|
| Sell software, data pipelines, reports, and analytics | Recommend securities or portfolios |
| Compute what *happened* (returns, exposure, risk) | Tell a client what they *should* do |
| Take read-only data | Take custody of assets or client funds |
| Let the manager make every decision | Accept trading authority or discretion |
| Charge a flat monthly fee for software/services | Take performance fees or a share of returns |
| Trade only your own money, only later | Pool anyone else's money, ever, without counsel |

The reason this matters beyond compliance: the moment you sell signals or advice, you also become
uninteresting — or actively suspicious — to the quant firms you want to work for. **Picks and
shovels keeps you both legal and hireable.**

### Other guardrails

- **Data handling.** You'll hold position-level data — commercially sensitive. Sign an NDA, encrypt
  at rest, keep least-privilege access, never reuse one client's data for another's benefit.
- **Scraping.** For the background collector: respect robots.txt and terms of service, use official
  APIs where they exist, prefer public filings, don't redistribute licensed exchange data. Provenance
  discipline is also a selling point later.
- **Business setup.** Register a sole proprietorship in Ontario when revenue starts; keep books from
  the first dollar; set aside tax; get errors-and-omissions insurance before you're relied upon for
  anything that could be wrong. Incorporate when it stops being trivial.
- **Contracts.** A one-page agreement per client: scope, price, what you're not responsible for
  (investment outcomes), data handling, termination. Do this before client #1, not after client #3.

---

## Part 2 — What kills this

| Risk | How likely | What you do about it |
|---|---|---|
| **You can't get customers** | High — the #1 killer | Validation phase before code; 40 contacts before building; hard switch trigger at 80 contacts / 0 pilots |
| **Trust barrier at 19** | High | Start with crypto funds / prop shops / pre-launch managers who judge output, not pedigree. Never oversell what you've built. |
| **A wrong report** | Medium, severe | Reconciliation checks before features. Fail loudly. Never ship a number you can't trace to a source row. |
| **Grades slip** | Medium, severe | Exams win, always. Business drops to collector-only during exam periods. |
| **You build for a year with no customer** | Medium | The 90-day plan is structured specifically to make this impossible |
| **Small prospect pool** | Certain | You need 5, not 500. But it means outreach never stops. |
| **AI commoditizes the reporting layer** | Medium | Real. Mitigation is the same thing the research says separates survivors: workflow depth, integrations, accumulated client data, and correctness reputation — not the code itself. Thin wrappers die; operational depth doesn't. |
| **You lose interest** | Medium | Conversion with the roadmap is the hedge — even a dead business leaves you most of the applied curriculum |

---

## Part 3 — Honest numbers

You asked for $5–20K/month within 12 months. Straight answer:

**$5K/month in 12 months: achievable, maybe 25–35% likely if you execute the plan consistently.**
That's 3–4 clients at $1,500. It is a real target, not a fantasy.

**$20K/month in 12 months: unlikely — under 10%.** That's 8–10 clients, which means a working
repeatable sales motion, a product that installs quickly, and referrals compounding. Solo, in second
year, in twelve months, starting with no network — possible, not probable.

**$0 at 12 months: entirely possible, maybe 30–40%,** most often because outreach stalled rather than
because the software failed.

The evidence behind that calibration: agency economics show the build is roughly 10% of the work and
client acquisition is the other 90%; five clients at $5K is $25K/month on paper and almost nobody
gets there. The math is easy. The distribution is not.

A realistic curve if it works:

```
Month  3     $1,000–2,000/mo     1 client, mostly manual
Month  6     $2,000–4,000/mo     2 clients, V1 running
Month 12     $4,000–8,000/mo     3–5 clients, retainers
Month 24     $10,000–25,000/mo   risk analytics tier, higher prices
Month 36     $25,000–60,000/mo   research layer + first data-product revenue
```

Revenue, not profit — though at this stage costs are a VPS, a domain, and insurance, so the gap is
small.

**What I will not do is tell you a number is likely because you want it to be.** The reason to take
this path isn't that it's the fastest route to $20K/month — insurance intake (`02-top-five.md` #2)
probably is. It's that this one pays you *while* building the exact skills, artifacts, and dataset
that make you employable at the firms you're aiming at, so the downside case still leaves you ahead.

---

## Part 4 — The three-outcome test

Judge the plan by all three, not just the first:

**Great outcome.** It reaches $20K+/month, becomes your main thing, and you choose between running
it and taking a quant seat. Both doors open.

**Median outcome.** It makes $3–8K/month through university. That's meaningful money as a student,
it funds itself, and you graduate with production systems, real customers, and a dataset nobody
else has.

**Bad outcome.** It makes nothing. You still hold Python, data engineering, SQL, applied statistics,
portfolio and risk math, backtesting, market domain knowledge, production ops, a genuine GitHub, and
the experience of having talked to 40 professionals about their work.

**The bad outcome of this business beats the good outcome of an unrelated side hustle.** That
asymmetry — not the revenue projection — is the actual reason to pick it.
