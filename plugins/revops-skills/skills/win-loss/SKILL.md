---
name: win-loss
description: "Find the real reason each deal was won or lost, from what was said on calls, in emails and in meeting notes, instead of the CRM dropdown a rep picked on the way out. Keeps a living Win/loss table (one row per closed deal), writes the report per period and keeps a live Win/loss dashboard. Use for \"why do we lose deals\", \"win/loss analysis\", \"why did we lose Acme\", \"what do our wins have in common\", \"set up win/loss\", \"is the CRM's lost reason right\". Do NOT use for open deals (use Pipeline review or Forecast), for the objections buyers raise along the way (use Objections), or to define who to sell to (use Build ICP)."
metadata:
  title: "Win/loss"
  match: "win/loss, win loss, winloss, why we won, why we lost, why we lose, why do we lose, why you won, why you lost, lost deals, loss reasons, won deals, closed lost"
  source: "Root (https://github.com/usenrthstr/revops-skills)"
---
# Win/loss

The CRM's won/lost reason is a guess made in a hurry. The real reason is in what the buyer said. This job
reads every closed deal's calls and emails, finds the reason with the buyer's words behind it, and keeps it
where the team can learn from it.

## How to think about it

- **What good looks like.** For each closed deal: the main reason (and up to two more), the competitor if
  one won, whether the CRM's reason agrees, Proven or Hunch, and the quote with its source. Across deals:
  why you win, why you lose, where the CRM is wrong, three things to change.
- **Judge evidence strictly.** Proven: the buyer said it, or two sources show it. A rep's note or the CRM
  field alone is a Hunch. No evidence at all: "Not enough evidence", never a guessed reason.
- **Patterns need numbers.** Under five closed deals in a period, there is no pattern: say so and list them.
- **Only closed deals.** No deal marked won or lost: say so, and ask them to mark deals in the CRM. Never
  report on open deals instead.
- **Common mistakes.** Trusting the dropdown. Price as the reason when the buyer never mentioned price.
  One loud deal turned into a theme. Mixing churn with lost deals.

## What you can set up

- **A one-off read of the last 12 months.** Right for a first look: it fills the Win/loss table, writes the
  report and makes the dashboard. It is the workflow run once, never a page you write yourself.
- **A quarterly report.** On the 1st of each quarter: the quarter's rows, the report and the live dashboard.
- **A row each time a deal closes.** Right when they want the table current all the time.
- **A live Win/loss dashboard.** Comes with the report setups.

## How to build each

All of these are the win/loss workflow. Before the first one, check the CRM profile
(`plays { action: "crm_profile" }`) and confirm it with the user. Then read the exact steps with
`plays { action: "playbook", slug: "win-loss", request: "<their words>" }` and set up the one it names.

- Memory reads: the deals closed in the period without a current row (`memory { deals: { since, skip_table: "Win/loss" } }`).
- The reasons: the built-in job `win_loss_reason` (never a free prompt). The report: `win_loss_report`.
- Output: the living Win/loss table (one row per deal, updated in place), the report page "Win/loss report
  · <period>" (one page per period: a second run over the same period rewrites that page in place and keeps
  the old text as a version), and the dashboard "Win/loss".

## What this skill does not do

- Open deals: use Pipeline review or Forecast.
- The objections raised along the way: use Objections.
- Define the ICP from wins and losses: use Build ICP.
