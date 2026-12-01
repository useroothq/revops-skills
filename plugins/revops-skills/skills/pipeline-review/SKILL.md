---
name: pipeline-review
description: "Review the open pipeline from the evidence: what moved, what slipped, what is at risk and the five deals to work this week, each with the buyer's words or a link behind it, plus a live Pipeline dashboard. One review now, or a weekly page every Monday. Use for \"review my pipeline\", \"how's my pipeline\", \"what slipped this week\", \"weekly pipeline review\", \"which deals are at risk\". Do NOT use for the quarter's number (use Forecast), deals where the buyer went silent (use Deals going quiet), or why closed deals were won or lost (use Win/loss)."
metadata:
  title: "Pipeline review"
  match: "pipeline review, review my pipeline, pipeline digest, weekly pipeline, monday pipeline, what moved in the pipeline, how is my pipeline, what slipped, deals at risk"
  source: "Root (https://github.com/usenrthstr/revops-skills)"
---
# Pipeline review

A short page on the open pipeline that a manager can act on in five minutes: what moved, what slipped,
what is at risk and what to work this week. Every claim names the deal and the evidence.

## How to think about it

- **What good looks like.** Totals and how they moved against last week, then Moved forward, Slipped (close
  date pushed, stage back, no reply in 14 days), At risk (an objection, a competitor, the champion quiet),
  and Work these this week (five deals, one next step each).
- **Evidence over stage.** A stage someone set is a claim; the last conversation is the evidence. A deal
  "in negotiation" with no reply in three weeks has slipped.
- **Compare with last week.** Each week is its own page, so last week's page is the baseline. The first
  review says it is the first and compares nothing.
- **Common mistakes.** Listing every deal. Numbers that don't match the deals tool. Risk without a quote.

## What you can set up

- **One review now.** Right for "how does my pipeline look today".
- **A weekly review page.** Every Monday morning, a new page for the week, plus the live Pipeline dashboard.
  A new page per week is right here (not one page kept current): each week is a record the next one compares
  with, and the Artifacts list reads as the weeks.
- **A live Pipeline dashboard.** Comes with the weekly review.

## How to build each

Both are the pipeline review workflow (a one-off is it run once, never a page you write yourself). Read the
exact steps with `plays { action: "playbook", slug: "pipeline-review", request: "<their words>" }`.

- Memory reads: open deals (the deals tool), then conversations and Pulse for the ones that moved, slipped or went quiet.
- Quality: every deal named comes from the deals tool; every risk has a quote or a link; under five open
  deals, say so and list them.
- Output: the page in Artifacts and the "Pipeline" dashboard.

## What this skill does not do

- The quarter's number: use Forecast.
- Deals where the buyer went silent, as a daily list: use Deals going quiet.
- Why closed deals were won or lost: use Win/loss.
