---
name: keep-the-crm-clean
description: "Scan the open deals and accounts for stale or missing fields, then propose each fix as old value to new value with the quote from a call or email that proves it. Covers missing next steps, close dates in the past, a stage that doesn't match what the buyer said, empty amounts and suspected duplicates. Nothing is written until a person approves, except the fix kinds the workspace allows to go through on their own. Use for \"clean up the CRM\", \"CRM hygiene\", \"which deals have no next step\", \"fix my close dates\", \"is my pipeline data right\", \"update stages from the calls\", \"find duplicate accounts\", or as a daily or weekly workflow step. Do NOT use for job titles, phones or ICP scores on contacts (the CRM hygiene run already proposes those), for scoring accounts (use Classify and score accounts), or for a pipeline review or forecast."
metadata:
  title: "Keep the CRM clean"
  match: "crm clean, clean the crm, clean up the crm, crm hygiene, clean up hubspot, stale fields, missing next steps, close dates in the past, duplicate accounts, crm data"
  source: "Root (https://github.com/usenrthstr/revops-skills)"
---
# Keep the CRM clean

A review list of fixes for the open pipeline, each one with the evidence behind it: the field, its old
value, the new value, and the buyer's words that justify the change. Forecasts, reports and every agent
read these fields, so a past close date or a stage nobody updated quietly misleads all of them.

## How to think about it

No quote, no fix. Every proposed value comes from something a buyer or rep said or wrote, quoted and
dated. When the calls don't show the right value, the item says what's wrong and asks the owner; it
never fills in a guess, because a guessed value in the CRM looks exactly like a real one.

- **What good looks like.** A short list of fixes, each with the field, the old value, the new value and
  the buyer's words that prove it. A person approves before anything changes.
- **Common mistakes.** Filling a guess. Proposing what the CRM hygiene run already proposes. Writing to
  HubSpot without approval because the user said "just fix it".

## What you can set up

- **A cleanup now.** Right for "clean up my CRM" before a forecast or a board meeting.
- **Every Monday.** A CRM fixes table for the open deals, waiting for approval.
- **Never a silent write.** Fixes wait for a person, even in a workflow.

## How to build each

### A cleanup now

#### Before you start

- **Know what the CRM hygiene run already covers, and leave it to it.** Northstar's CRM hygiene run
  (Settings, CRM sync, daily or weekly) already compares contact fields with what was learned (job
  title, company, phone, and fills seniority, industry, employee count and LinkedIn when empty), enriches
  and scores contacts nobody created in Northstar, and proposes writing the ICP score back. Those proposals
  wait in its own review. Don't propose them again here: two proposals for one field get approved twice
  or contradict each other.
- **Read the workspace's allowances.** `my_desk` guidelines say which fix kinds may go through without
  asking (for example "CRM hygiene may fill missing next steps"). Only those, and only with a quote. No
  such guideline means every fix waits for approval.
- **Settle the scope.** All open deals by default; one owner's book, one pipeline or one stage when the
  person says so. `whoami` says whose book you can see.

#### Steps

1. **Build the list.** `find { kind: 'deals', filters: { status: 'open' }, sort: 'close_date' }`, with
   `owner` or `pipeline` when scoped, paged through to the end. `context { focus: <deal id> }` for each
   deal gives its stage, amount, close date, owner and people.
2. **Check each deal for the five gaps.**
   - **Missing next step**: no open task (`tasks { focus: <account> }`) and no next step on the latest
     call card (`conversations { account, limit: 3 }`).
   - **Close date in the past**: the deal is open but its close date has gone by.
   - **Stage against what the buyer said**: `conversations { account, since }` and `conversations {
     search }` for timing, budget and decision words ("next quarter", "signed", "on hold", "went with").
     A deal in negotiation whose buyer said "not this year" is wrong; so is one in discovery that already
     has a signed order form.
   - **Empty amount**: no amount, or a number the buyer has since changed on a call.
   - **Suspected duplicates**: two accounts with the same domain or near-identical names
     (`find { kind: 'accounts' }` with a name `search`), or two open deals on one account for the same
     thing. Flag them; merging is a person's call in the CRM.
3. **Find the evidence for each gap.** Read the exact words with `conversations { ref, find }`. The
   newest statement wins: a buyer who said "end of March" in January and "June" last week means June.
   Keep the quote short, with who said it and when. No quote found: the item becomes a question for the
   deal owner, not a fix.
4. **Write the review list** (format below), most important first: past close dates and wrong stages on
   the largest deals lead, because those distort the forecast most.
5. **Write what is approved.** When the person approves items (all, some, or "only the close dates"),
   write each with `records { id: <deal id>, values: { <field key>: <new value> } }`; `records` with no arguments gives
   the field keys. Fix kinds the workspace allows go through the same way without asking, and are listed
   as done. A field that comes back not editable is kept in step with the CRM, so it can only change
   there: list it for the owner to change in the CRM. Then `record` the quote as a fact on the account
   (for example a `timeline` intel for a moved date), so the evidence stays with the account. A missing
   next step that the calls don't answer becomes a task for the owner with `tasks`, not an invented
   step.

#### Output

A review list, in chat: the top ten in full, then the rest as one line each. Over about 30 items, say
so and offer a Play that sends the list to the people who own the deals.

```
CRM review: <scope>, <date> · <n> fixes proposed · <n> questions for owners · <n> applied automatically

| Deal (owner) | Field | Old → New | Evidence |
| Acme, Platform renewal (Dana) | Close date | 2026-10-31 → 2026-12-15 | "We won't get budget sign-off before mid-December." Priya, CFO, call 2026-11-12 |
| Northwind, Pilot (Tom) | Next step | empty → ask Tom | No next step on the last two calls (2026-11-03, 2026-11-10) |
| Helio and Helio Inc | Duplicate | two accounts, helio.io | Same domain, both with open deals |
```

Then one line: "Approve all, approve by number, or tell me which kinds to skip." Items already handled
by the CRM hygiene run don't appear; say how many it has waiting if the person asks.

#### After the run

Say what was written and where, what was left as a question for an owner, and what couldn't be
written because it lives in the CRM. Offer one next move: make the clean-up a weekly workflow, or add a
rule that every meeting ends with a dated next step (`rules`, check `next_step_after_meeting`) when
missing next steps were the biggest gap.

### Every Monday

The CRM cleanup workflow. Read the exact steps with
`plays { action: "playbook", slug: "crm-clean", request: "<their words>" }` and set up the one it names.
It never adds a HubSpot update step: fixes wait for a person.

## What this skill does not do

- Write anything without approval, beyond the fix kinds the workspace allows.
- Propose contact job titles, companies, phones or ICP scores: the CRM hygiene run does.
- Merge duplicates: it flags them; a person merges in the CRM.
- Score or tier accounts: use Classify and score accounts.
- Review or forecast the pipeline: this fixes the data a review reads.
