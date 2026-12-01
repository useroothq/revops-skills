---
name: forecast
description: "Forecast the quarter from what buyers said, not from the stage a rep set: Commit, Best case and Pipeline, each deal placed by the evidence, the deals that decide the quarter, and what moved since last week, plus the live Pipeline dashboard. One forecast now, or every Monday. Use for \"forecast this quarter\", \"will we hit the number\", \"what's our commit\", \"prep my forecast call\", \"set up a weekly forecast\". Do NOT use for a weekly review of what moved (use Pipeline review) or for deals where the buyer went silent (use Deals going quiet)."
metadata:
  title: "Forecast"
  match: "forecast, commit, best case, quarter number, will we hit, hit the number, landing the quarter, call the quarter, forecast call"
  source: "Root (https://github.com/usenrthstr/revops-skills)"
---
# Forecast

A forecast is a bet on what buyers will do, so it should rest on what they said. This job places every
deal closing this quarter by the evidence, and says which five deals decide the number.

## How to think about it

- **Commit means the buyer confirmed it.** Budget, timing and the signer, in the buyer's words. The CRM
  stage alone never makes Commit. Best case: real intent, one gap open. Pipeline: no evidence it closes this quarter.
- **The deals that decide the quarter.** Usually five: the biggest Commit and Best case deals. Each with
  the quote behind its place and the gap still open.
- **Compare with last week.** Each week is its own page, the previous one the baseline. The first says it is the first.
- **Common mistakes.** Rolling up rep calls without checking. Amounts that differ from the deals tool.
  Totals by category with under five deals closing.

## What you can set up

- **One forecast now.** Right before a forecast call.
- **Every Monday.** A new forecast page each week (a record the next week compares with), plus the live
  Pipeline dashboard.

## How to build each

Both are the forecast workflow (a one-off is it run once, never a page you write yourself). Read the exact
steps with `plays { action: "playbook", slug: "forecast", request: "<their words>" }`.

- Memory reads: open deals closing this quarter, each one's last two conversations.
- A quota or the team's own Commit rule goes at the end of the prompt.
- Output: the forecast page (Summary, Deals that decide the quarter, Moved since last week, Gaps to close)
  and the "Pipeline" dashboard.

## What this skill does not do

- A weekly review of what moved and slipped: use Pipeline review.
- Deals where the buyer went silent: use Deals going quiet.
