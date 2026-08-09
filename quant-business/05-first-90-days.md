# 05 — First 90 Days

Written for a beginner in second-year CS, with exams as a hard priority. Total commitment:
**6–10 hours/week**, dropping to 2–3 during exam weeks. If you can't hold that, cut scope — don't
cut consistency.

The sequence matters. **Customer conversations come before code.** Not because talking is more
important than building, but because the research is unambiguous that the failure mode is building
the wrong thing for a year, and the constraint is getting to five clients, not writing the software.

---

## Week 0 — Setup (2 hours, do it today)

- [ ] Start the daily collector. Pick one perishable dataset (`03-the-pick.md`), write ~40 lines,
      put it on a $6/month VPS with a cron job, append to Parquet or Postgres with `as_of` and
      `ingested_at` on every row. It does not need to be good. It needs to start **today** —
      every day you delay is a day permanently missing from the asset.
- [ ] Create the repo. Private for now.
- [ ] Set up a plain email address and a one-page site with your name on it.

That's the whole week. The collector running is worth more than the next month of planning.

---

## Weeks 1–3 — Targeting (4 h/week, no code)

- [ ] Build a list of **100 target firms** in a spreadsheet: name, AUM band, strategy, contact route,
      how technical they seem, why they'd care. Sources: fund letter Substacks, X/Twitter, LinkedIn,
      emerging-manager communities, crypto fund Discords, Toronto CFA society, York finance/quant
      clubs, alumni.
- [ ] Write one short outreach message. Not a pitch — a request:
      *"I'm a CS student at York building tooling for small managers. Could I watch you do your
      month-end close for 30 minutes? I'm not selling anything yet — I want to understand where the
      hours go."*
- [ ] Send 15/week. Track replies.

**Target by week 3:** 40 contacted, 4–6 conversations booked. Reply rates will be low. That's normal
and not a signal to stop.

---

## Weeks 3–6 — Discovery (4 h/week, still barely any code)

- [ ] Run **10 conversations**. One question does the work: *"Walk me through exactly what happens
      between month-end and your investor letter going out."* Then shut up and write down every step,
      tool, and hour.
- [ ] After each, log: hours spent, tools used, what they complained about, what they've paid for
      before, and would they pay to remove it.
- [ ] Look for the step that appears in 7 of 10 conversations. That's your product, not your guess.
- [ ] Meanwhile, in parallel: work through Python fundamentals → pandas. Load a real CSV of trades
      and compute a P&L. Small, daily.

**Target by week 6:** you can state in one sentence, using their words, the thing you're removing.

---

## Weeks 6–9 — The paid pilot (6–8 h/week)

- [ ] Offer three of the ten a **paid pilot at $500–1,500**: "I'll produce next month's pack for you.
      If it's not right, you don't pay."
- [ ] Charge something. Free pilots teach you nothing — people accept free work they don't value and
      you learn a false signal.
- [ ] Deliver it **mostly by hand**, with scripts where scripts are easy. Manual is correct at this
      stage: you're buying an understanding of the workflow, not building a platform.
- [ ] Every time you do something twice by hand, write it down. That list becomes V1's spec.

**Target by week 9:** one paying pilot delivered, and a written list of every manual step.

---

## Weeks 9–13 — V1 (8–10 h/week, exams permitting)

- [ ] Automate only the steps from that list, in order of hours saved.
- [ ] Build to the V1 spec in `03-the-pick.md` — ingest → validate → store → compute → render.
      Nothing else.
- [ ] Every stored record gets `as_of` and `ingested_at`. Non-negotiable.
- [ ] Write the reconciliation checks first. A report that's late is a problem; a report that's
      silently wrong ends the business.
- [ ] Convert the pilot client to a **monthly retainer at $1,000–2,000**.

**Target by day 90:** one retainer client, one running V1, ~90 days of collector history, and a
repo you'd be comfortable showing an interviewer.

---

## What day-90 success actually looks like

Not $5,000/month. Realistically:

```
1 paying client            $1,000–2,000/mo
1 working V1 pipeline
~90 days of archived data
10 recorded customer conversations
Python + pandas + SQL at a real working level
```

If you hit that, the $5–20K/month question becomes a sales problem with a working product behind it,
which is a far better position than most people reach in a year.

---

## Rules that keep this from wrecking your degree

1. **Exams win.** Every time, without discussion. Grades are a hard gate in quant recruiting; the
   business is not. During exam weeks, the collector runs and you do nothing else.
2. **Ship the client report on time, always.** One late or wrong report costs more trust than three
   good months earn.
3. **Understand what you ship.** Use AI heavily to prototype, debug, explain, and accelerate — that's
   just leverage. But for anything you'll claim in an interview, you must be able to explain why it
   works and what happens when it breaks. AI writing 40,000 lines you can't defend is the one failure
   mode that damages both the business and the career.
4. **No feature without a payer.** Every addition should be traceable to a client who asked and a
   price that went up.
5. **Never break the collector streak.** It's the only asset that grows without your attention.
