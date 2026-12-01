---
name: classify-and-score-accounts
description: "Score accounts and people against the workspace's ICP and sort them into tiers, or classify them with a decision model of the person's own (a segment, a motion, a priority, \"worth a founder call\"), writing the result onto every record with the reason. Use when someone asks to score, rescore, tier, rank, grade, qualify, prioritise, triage or classify accounts, leads or a list; \"score my accounts\", \"which accounts fit our ICP\", \"tier my pipeline\", \"rank these leads\", \"who should we go after first\", \"classify these companies by segment\", \"build a decision model\", \"re-score after the ICP change\". Needs an ICP; to define or refresh the ICP itself, use Build ICP first."
metadata:
  title: "Classify and score accounts"
  source: "Root (https://github.com/usenrthstr/revops-skills)"
---
# Classify and score accounts

Put a number and a reason on every account, so the team and every agent work the same list in the same
order. Two kinds of job, often together:

- **Score against the ICP.** Northstar's scoring model gives each account an ICP fit from 0 to 100, a tier
  (Tier 1, 2, 3 or Not a fit), what's still unknown, and a suggested play. The score is written onto the
  record, so every agent reads the same number.
- **Classify with a decision model.** The person's own categories, like segment (SMB, Mid-market,
  Enterprise), motion (Self-serve, Sales-led, Partner), or a yes or no ("worth a founder call"). Each is
  a field on the account, filled with a value and a one-line reason.

## Core principles

- **Unknown is not zero.** When the data can't say, the answer is "unknown" with what's missing, never a
  low score or a guessed category. A guessed value looks exactly like a real one and quietly misleads
  everyone downstream.
- **Every value carries its reason.** One line, from the record or a call: "Series B, 140 people, RevOps
  lead on two calls". A score nobody can explain gets ignored.
- **The model is the source of truth for fit.** Don't invent your own fit number next to Northstar's. If
  the person disagrees with scores, the fix is the ICP (Build ICP), not a second score.

## Before you start

1. Read the ICP: `activity { scope: { foundation: 'icp' } }`. If there isn't one, stop and offer Build
   ICP: scoring without an ICP scores against nothing.
2. Read the Brain's ICP and persona files if they exist (`brain { action: "list", folder: "icp" }`, then
   `personas`): they explain
   the disqualifiers and personas, so your reasons can use the same words.
3. `whoami` says whether the workspace is scored by Northstar's model or by its own scorer (`external`).
   With an external scorer, you write scores with `score { scorer, scores }`; never switch the scorer
   yourself, that's an operator's decision.
4. Settle the scope with the person in one question if it isn't clear: all accounts, the open pipeline,
   one owner's book, a stage, or a list they pasted.

## Job 1: Score against the ICP

1. **Build the list.** `find { kind: 'accounts', filters: {...} }`, adding `include_all: true` to the
   filters when they mean every account, and page through it all. For a pasted list (domains, emails, LinkedIn URLs), use those.
2. **Score in batches.** `score { identifiers: [...] }`, up to 100 per call; loop until done. Each result
   has fit, tier, intent, layers (fit, pain, intent, ability) with `missing`, and a play.
   - An identifier that comes back `unknown_identifier` isn't in Northstar. Collect them; offer to add them
     with `record` and score them after.
   - A cold list that should NOT be written into Northstar (a prospect list from elsewhere): `score { leads:
     [{ job_title, company_type, industry, employee_count, headline, ref }] }`, up to 1,000, scored inline
     and nothing written. Say that's what you did.
3. **Check the result before reporting.** Look at the tier distribution. If nearly everything lands in
   one tier, or well-known customers come out Not a fit, something is off: usually the ICP is too
   narrow or the accounts lack the fields it scores on. Say so, with two or three examples, rather than
   presenting a broken ranking as truth.

## Job 2: Classify with a decision model

1. **Define the model with the person.** For each category: its name, its values, and the rule that
   decides each value, in plain words. Example:

   | Segment | Rule |
   |---|---|
   | Enterprise | 1,000+ people, or a procurement or security review in calls |
   | Mid-market | 100 to 999 people |
   | SMB | under 100 people |
   | Unknown | headcount missing and nothing in calls |

   Rules must be decidable from data Northstar has: fields on the record (`get_account`, `context`) or what
   was said (`conversations`). Order matters when rules overlap: first match wins, and say so.
   Open `references/decision-models.md` for model patterns that work and ones that don't.
2. **Make the field.** Check `records` (no arguments) for an existing field first. If it's new, propose it and get a
   yes, then `records { fields: [{ object: 'company', label, type: 'select', options }] }` (admins
   only; if they're not an admin, show the model and ask an admin to add the field, or deliver it as a
   report instead). Add an `Unknown` option. Describe the rule in the field's description so the next
   person knows what it means.
3. **Classify.** For each account read what the rules need and decide. Write it with
   `records { id, values: { <field_key>: '<value>' } }`. Keep a one-line reason per account; when the
   model has a reason field, write it there too, otherwise put the reasons in the summary.
4. **Ongoing classification from calls**, if they want it kept current: a field with `filled_by: 'ai'`
   is filled from every new call by its description. Test first with `records { fill: { object,
   key } }` (three records, nothing saved), show the answers and quotes, and only then `run: true`.
5. **Spot-check.** Pick five accounts across values and reread them. Wrong ones mean a rule is unclear:
   fix the rule with the person and rerun, don't hand-correct one row.

## Output

Reply with a short summary, in this order:

1. **The counts**: accounts per tier (or per category value), with Unknown called out.
2. **The top of the list**: the 10 best-fit accounts, each with score, tier and the one-line reason.
3. **Surprises**: accounts that moved most since the last score, customers scoring low, prospects
   scoring high. These are where the ICP or the data needs attention.
4. **What's missing**: the fields most often in `missing`, and how many accounts each would sharpen.
5. **Next**: offer one of: "Want the Tier 1 accounts as tasks?" (`tasks`), or "Refresh the ICP first?"
   (Build ICP) when the surprises suggest it.

For more than about 50 accounts, offer the full list as a report (Create visual report) rather than
pasting it.

## What this skill does not do

- Define or change the ICP (Build ICP)
- Switch the workspace to its own scorer
- Change deal stages, owners or other fields outside the decision model it was asked to fill
- Draft outreach to the accounts it scored
