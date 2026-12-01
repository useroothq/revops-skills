---
name: coach-reps-from-calls
description: "Coach each rep from their own recorded calls over a period, usually the past week. Finds two things they did well and one thing to change, each with a short quote and a link to the call, and lists the objections they met, how they answered and whether it worked. One short page per rep, or one team page with a section per rep. Use for \"coach my reps\", \"weekly coaching for Dana\", \"how did the team sell this week\", \"what should Tom work on\", \"review my calls from last week\", \"coaching report\", \"how are my reps handling pricing objections\", or as the weekly step of a coaching workflow. Needs recorded calls. Do NOT use for one call that just ended (use the after-call review), for preparing answers to an objection before a meeting (use objection prep), or for why deals were won or lost (use win-loss)."
metadata:
  title: "Coach reps from their calls"
  match: "coach, coaching, coach my reps, call review, review my calls, rep feedback, call feedback, how did the team sell, how are my reps"
  source: "Root (https://github.com/usenrthstr/revops-skills)"
---
# Coach reps from their calls

A short coaching page for each rep, built only from what they actually said on their calls this period:
two strengths to keep, one change to make, and how their objection handling went. Reps improve fastest
from their own words, one thing at a time, and managers rarely have the hours to listen to every call.

## How to think about it

Every point stands on a real moment. A strength or a change without a quote from the rep's own call is an
opinion, and reps rightly ignore opinions. If the calls don't show it, it doesn't go on the page.

- **What good looks like.** Two strengths to keep and one change to make, each on a real moment, and how
  the rep's objection handling went. Short enough to read in two minutes.
- **Judge answers by what happened next.** An objection answer "worked" when the buyer agreed to a next
  step, the objection never came back, or the deal moved. Compare with the GTM Brain's Objections
  when it has that objection: when a better answer is already written down, say so.
- **Common mistakes.** Five changes at once. Coaching from a single lucky line. Scoring calls again with a
  scale of your own when Northstar already scored them. Posting coaching in a channel.

## What you can set up

- **Coaching now.** One rep or the team, for the last week: right for "coach Dana" or "how did the team sell".
- **After every call.** Two things done well and one to change, as a row in the Call coaching table.
- **A Friday page per rep.** The week's rows, read together, once the after-call workflow has rows.

## How to build each

### Coaching now, for one rep or the team

#### Before you start

- **Settle who and when.** The rep (or reps) and the period. Default to the last 7 days when nothing is
  said, and to every rep with calls in that period for a team request. A weekly workflow passes both.
- **Know who the reps are.** `whoami` says whose book you can see. A member key sees only its own book:
  coaching a team needs a manager or admin key. If you can't see a rep's calls, say so instead of
  coaching from half of them.
- **Read the team's standard.** `my_desk` for guidelines, and `brain { action: "search", q: "coaching" }` for the
  team's call rubric. For the objection handbook, read the GTM Brain's Objections:
  `brain { action: "read" }`, then `brain { action: "list", folder: "objections" }`. It is kept current each month; when it is empty,
  try the Brain's objections folder (`brain { action: "list", folder: "objections" }`). When the team has written down how a good call goes or how to answer
  an objection, coach against that, in its words, not against your own idea of it.

#### Steps

1. **Find the rep's calls.** `find { kind: 'deals', filters: { owner: <rep email>, status: 'open' } }`
   and `find { kind: 'accounts', filters: { owner: <rep email>, last_activity_after: <period start> } }`
   give the accounts they work. Then `conversations { account, since, until }` for each account, keeping
   calls only (not email threads) and skipping internal ones (`call_type` internal). Two to ten calls is
   a normal week; fewer than two is too thin to coach from, so say that and stop for this rep.
2. **Read Northstar's call reviews first.** `get_account` shows the latest call's scorecard: a score per
   dimension with the exact moment behind it. Northstar already scored the call against the team's rubric,
   so use those scores and moments; don't score the call again with a scale of your own.
3. **Read the calls themselves.** `conversations { ref }` for each call's words, with `find` to jump to
   the moments that matter (the opening, the questions asked, pricing, next step, any pushback). You can
   read a rep's own words only when you were on the call or the rep turned on **Share meetings**
   (Settings > Profile > Permissions): then every business meeting of theirs opens to the team and its
   agents. A call that comes back locked was not shared with you: use its card only and quote nothing
   from it. For a rep with Share meetings off, coach from shared memory (`pulse`, `get_account`: what the
   buyers said, each point with at most one short quote) and say so at the top: "Coached from shared
   memory: <rep> hasn't turned on Share meetings, so their own words weren't read." Never coach from a
   personal or internal call. How much is enough: every call in the period, skimmed; the strongest and weakest two read
   closely.
4. **Pick two strengths and one change.** Look for patterns across calls, not one lucky line: a habit
   that shows up two or three times is worth naming. The change is the single thing that would most
   move this rep's deals, often a missing next step, talking over the buyer, or skipping discovery
   before the demo. One change, because a rep handed five changes makes none of them. For each, take
   one short quote (one or two sentences, the rep's or the buyer's exact words) and the call it came
   from.
5. **List the objections.** `conversations { account, tags: ['section:objections'], since }` finds the
   calls where buyers pushed back; read around each with `ref` and `find`. For each objection: what the
   buyer said, how the rep answered, and whether it worked. "Worked" comes from what happened next, not
   from how the answer sounded: the buyer agreed to a next step on the call, the objection never came
   back on a later call, or the deal moved (`deals { account }`, `context { focus: <deal id> }`). When
   nothing has happened yet, write "too early to tell". Compare the answer with the GTM Brain's
   Objections when it has that objection, and say when a better answer is already written down.
6. **Hand it over.** One readout per rep, or one with a section per rep when the manager asked for the
   team, in chat. Coaching is personal: never post it where the whole team reads it. When they want it
   every week, that is a Play that emails each rep and their manager, and nobody else.

#### Output

One page per rep, short enough to read in two minutes:

```
# Coaching: <rep>, <period>
<n> calls reviewed · <n> objections met

## Keep doing
1. <strength in one line>. "<quote>" (<account>, <date>, <call link>)
2. <strength in one line>. "<quote>" (<account>, <date>, <call link>)

## Change one thing
<the change in one line, and what to do instead next time>. "<quote>" (<account>, <date>, <call link>)

## Objections
| Objection | How it was handled | Worked? |
| <buyer's words, short> (<account>) | <rep's answer, short> | Yes: <what followed> / No: <what followed> / Too early to tell |
```

The call link is the call's page in Northstar when the card or scorecard has one, otherwise its source
ref. A team page puts a two-line summary at the top (the pattern across reps, the objection that came up
most) and then one section per rep in the format above.

#### After the run

Tell the person where the pages are and who can open them, which reps were skipped and why (no calls,
too few calls, calls locked), and offer one next move: suggest a better answer in the GTM Brain's Objections
(`brain { action: "propose", section: "objections" }`) when several reps fumbled the same objection, or run this weekly as a workflow if it isn't already.

#### Honest limits

- It needs recorded calls. Emails, notes and CRM fields are not coaching material for this skill.
- It never invents or tidies a quote. A quote is the exact words from the transcript; when you can't
  find the words, drop the point.
- A locked call is coached from its card only, and the page says so.

### After every call, or a Friday page

The call coaching workflow. Read the exact steps with
`plays { action: "playbook", slug: "coach-reps", request: "<their words>" }` and set up the one it names.
Its memory step reads the GTM Brain's Objections (`brain: ["objections"]`), so each objection is
compared with the answer the team already wrote down.

## What this skill does not do

- Review one call right after it ends: the after-call review does that.
- Prepare a rep for an objection before a meeting: use objection prep.
- Explain why deals were won or lost: use win-loss.
- Score calls or change the rubric: Northstar scores every call; the rubric is the team's.
- Rank or rate reps against each other: the page coaches one person, it is not a performance review.
