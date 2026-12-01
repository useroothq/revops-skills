---
name: quiet-deals
description: "Find the open deals where the buyer has gone quiet (no reply or meeting in 14 days by default), each with the last real conversation, the buyer's last words and one suggested next step, in a Quiet deals table. One list now, or every morning. Nothing is sent unless asked. Use for \"which deals went quiet\", \"who ghosted us\", \"stalled deals\", \"deals with no reply\", \"set up a quiet deals check\". Do NOT use for the whole pipeline (use Pipeline review), for the quarter's number (use Forecast), or to write the nudge itself without the list (draft it directly)."
metadata:
  title: "Deals going quiet"
  match: "going quiet, gone quiet, went quiet, go quiet, quiet deals, stalled deals, stale deals, deals stalling, no reply, ghosted, ghosting, not responding"
  source: "Root (https://github.com/usenrthstr/revops-skills)"
---
# Deals going quiet

A deal rarely dies on a no. It dies in silence. This job finds the open deals where the buyer stopped
answering, while there is still time to do something.

## How to think about it

- **Quiet means the buyer, not the rep.** No reply or meeting from the buyer's side in 14 days (or the
  number the team uses). A rep's three unanswered emails make it quieter, not active.
- **What good looks like.** Per deal: days quiet, what last happened and when, the buyer's last words with
  the source, and one concrete next step that fits that last conversation.
- **Common mistakes.** Counting internal notes as activity. Flagging deals that are paused on purpose (the
  last call said "talk in March"): those get the date, not a nudge. Suggesting "check in" as a next step.

## What you can set up

- **One list now.** Right for "which deals went quiet".
- **Every morning.** The Quiet deals table, refreshed daily at 08:00.
- **A nudge draft per deal.** Only when asked: drafts wait for the owner's approval.

## How to build each

Both are the quiet deals workflow (a one-off is it run once). Read the exact steps with
`plays { action: "playbook", slug: "quiet-deals", request: "<their words>" }`.

- Memory reads: open deals, then each one's conversations.
- Output: the Quiet deals table (Deal, Account, Owner, Stage, Amount, Days quiet, Last touch, Quote, Source,
  Next step). A deal shows once until someone clears it.
- Quality: every row's quiet days come from a real last conversation, quoted; only open deals.

## What this skill does not do

- Review the whole pipeline: use Pipeline review.
- Forecast the quarter: use Forecast.
