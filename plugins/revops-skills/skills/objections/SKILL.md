---
name: objections
description: "Help a team see and answer what buyers push back on, from what was actually said on calls and in emails. Covers the live Objections dashboard (top objections, what is new or rising, accounts, the best quotes, deals stuck on each), the GTM Brain's Objections kept current by a monthly workflow (what buyers say, the answer that worked, proof, what not to say), Likely objections in the pre-meeting brief, and a one-off answer to \"what are buyers pushing back on\". Use for \"help me with objections\", \"what objections do we get\", \"how should we answer the security pushback\", \"build an objection handbook\", \"why do buyers hesitate\", \"track objections\", or any question about pushback. Do NOT use for why deals were won or lost overall (use Win/loss) or to coach one rep from their calls (use Coach reps from their calls)."
metadata:
  title: "Objections"
  match: "objection, objections, pushback, push back, pushed back, concern, concerns, hesitation, too expensive, price objection, security objection, privacy objection, handle objections, objection handling, objection playbook, objection handbook, what buyers worry about, why buyers say no"
  source: "Root (https://github.com/usenrthstr/revops-skills)"
---
# Objections

What buyers push back on, how often, and the answer that actually moved the deal. Objections are already
in Northstar memory: every call and email read files each pushback as a fact (with the buyer's words and
where it was said), and Pulse groups them by topic (Security, Pricing, Timing). Nothing new has to be
collected. The work is reading them well and putting the answers where reps use them.

## The GTM Brain holds the answers

The GTM Brain's objection files are the team's one source of truth for each objection and the response
that works: one markdown file per objection in brain/objections/. Read `brain { action: "read" }` first
(brain/BRAIN.md: how the brain is organised and the rules for the team), then `brain { action: "list", folder: "objections" }`
and open the files you need (`brain { action: "file", path }`), following their links to the personas who raise
each objection and the competitors behind it. A new or rising objection, or an answer that moved a deal, goes
in as a suggested diff with the buyer's words and the source label
(`brain { action: "propose", section: "objections", title, fields, links, evidence }`); the user accepts it.
Search first (`brain { action: "search", q }` or the folder's list): when a file already covers the same
worry in other words, propose to that file (`path`), with the buyer's words as a quote and the new
phrasing under `fields.phrasings`, not a new file. The brain checks by meaning too and adds a lookalike to
the existing file. When the folder already has near-duplicates, `brain { action: "tidy", folder: "objections" }`
suggests merging each group into one file named by its theme; the user accepts each merge. The brief's Likely objections,
the call coaching and the monthly objections workflow all read and write there. There is no separate
Objection playbook page any more: never write objections to a page, or the page and the
brain drift apart. An old Objection playbook page was imported into the brain once and is not updated.

## How to think about it

- **An objection is a buyer's.** A prospect or a customer pushing back on buying from you. A co-founder
  disagreeing about equity, a partner's view of a product name or an advisor's opinion is not one, however
  it was worded. Memory already counts buyers only (`pulse { tag: "objection" }` shows buyers' points by
  default; `side: "all"` adds everyone's), so the dashboard, the page and the brief agree on the number.
- **An objection is a topic, said in many words.** "Our data can't leave the EU", "who hosts this?" and
  "legal will ask about SOC 2" are one objection: data and security. Count accounts, not mentions: one
  account raising it five times is one account with a big worry, not five objections.
- **One file per objection, named by its theme.** Title a file by the underlying theme in the buyer's
  terms ("Price", "Data privacy", "No proof yet", "Unclear outcome", "We can do this with tools we
  have"), never by one buyer's sentence. "Why not just point Claude at our files" and "Copilot already
  searches our files" are one file: the same answer handles both. Their words go inside, as quotes under
  What they say.
- **What good looks like.** For each objection: what buyers say (their words), the answer that worked,
  the proof to use (a customer, a document, a number), and what not to say. Short enough to read in the
  minute before a call.
- **Judge an answer by what happened next, never by how it sounded.** Proven: after the answer the buyer
  agreed to a next step on the call, the objection never came back on a later call, or the deal moved
  forward. Hunch: it sounded good, or a rep says it works, but the evidence doesn't show it yet. Say which.
  An answer that was given and the deal still stalled is a lesson, not a best practice.
- **Rising and new matter more than big.** The biggest objection is usually known. One that is new this
  quarter, or doubled, is the signal: a competitor's pitch, a market change, a product gap.
- **Common mistakes.** Treating the CRM's lost reason as the objection (it's a dropdown picked on the way
  out). Inventing an answer the team never gave. Mixing what buyers said with what reps said about them.
  One quote turned into a pattern. Answers nobody updates, so reps stop trusting them.
- **Quotes are exact.** A quote is the buyer's words from the transcript or email, with who said it,
  when and where. No words found: drop the quote, never paraphrase into quote marks.

## What you can set up

- **A one-off answer.** "What did buyers push back on this quarter?" Right when they want to know now,
  or before deciding on anything else.
- **A live Objections dashboard** in Artifacts. Right when a leader wants to watch objections move: top
  objections, what is rising or new, accounts per objection, the two best quotes each, deals stuck on each.
  It reads memory every time it opens, so it never goes stale.
- **The GTM Brain's Objections, kept current.** A monthly workflow rereads the quarter's objections and
  updates the section: per objection, the response that worked (proven or hunch), what buyers say, proof,
  what not to say. Right when reps need answers, and it is the handbook the call coaching compares reps
  with. A workflow an admin owns updates the items; anyone else's suggests updates someone accepts.
- **Likely objections in the pre-meeting brief.** Before each meeting, what this account raised before
  (with the date and the quote) and what similar accounts raise, each with the GTM Brain's answer. Right
  when reps walk into calls unprepared for the pushback they will get.
- **A workflow that does any of the above on its own.** The objections update monthly, the brief before
  every meeting. Start with the monthly update when nothing is set up yet: the dashboard and the brief get
  better once answers exist.

When the person is exploring, read their objections first (`pulse { tag: "objection" }`), then suggest two
or three of these, each tied to what you found: "You had 14 privacy objections this quarter, up from 5.
I can keep the Objections in your GTM Brain current each month with the answer that worked for each, and
add likely objections to your pre-meeting briefs."

## How to build each

### A one-off answer

1. `pulse { tag: "objection" }`: every buyer objection point, by topic, with who it came from. Add `q` to narrow
   ("security").
2. `conversations { tags: ["section:objections"], relationship: "prospect", since }` (and again with
   `relationship: "customer"`): the calls and emails where buyers pushed back. Leave out internal, partner
   and network calls.
   Open the two or three that matter with `conversations { ref, find: "<their words>" }` for exact quotes.
3. For what happened next, `deals { account }` and the next conversation on the account.
4. Answer in a few lines: the top three objections with accounts per objection, one quote each with its
   source, and the one that is new or rising. Offer one setup from above that fits.

### A live Objections dashboard

- One step, run once: a workflow with `save_dashboard { template: "objections" }`. Read the exact steps
  with `plays { action: "playbook", slug: "objections", request: "<their words>" }`; it names the
  dashboard setup when they ask for a dashboard.
- It makes the dashboard "Objections" in Artifacts once. After that it reads memory live: the period
  filter above it changes the window. Nothing to schedule.
- Tell them where it is and what it shows in one line. Only the built-in layout reads objections from
  memory, so always use the template above rather than laying one out by hand.

### The GTM Brain's Objections, kept current

- A workflow, monthly by default: `memory { objections: { since: "quarter" }, brain: ["objections"] }`
  then an AI step with `brain: "objections"`. The `brain` setting sends the answer to the Objections
  section, never to a page. The exact steps and prompt are in the playbook (`slug: "objections"`).
- Who owns the workflow decides how it writes: an admin's workflow updates the items directly (each change
  a version, with Undo in the GTM Brain); a member's writes suggested updates that wait for someone to
  accept them. Tell the user which.
- Each objection: the response that worked (Proven or Hunch, and the evidence), how often it was raised
  and its trend, what buyers say with two quotes and their sources, proof to use, what not to say.
- Quality: answers come only from what reps actually said and what happened next; none found means
  "No answer has worked yet", never an invented one. An objection that went quiet stays in the brain.
- A workflow set up before with the Objection playbook page settings keeps running: it now writes to the
  brain the same way. Don't recreate it.
- Run it once right after setting it up, so the section has this quarter's objections today.

### Likely objections in the pre-meeting brief

- Built into the pre-meeting brief (`agent { action: "premeeting_brief" }`): when memory has objections
  for the meeting's account or similar accounts, the brief ends with a short "Likely objections" section,
  each with the GTM Brain's answer when it has one. No objections: no section.
- If they have no brief yet, set up the pre-meeting brief workflow (`slug: "premeeting-brief"`).

## What this skill does not do

- Explain why deals were won or lost overall: use Win/loss.
- Coach one rep on how they handled objections on their calls: use Coach reps from their calls (it reads
  the GTM Brain's Objections to compare).
- Add a new database or table for objections: memory already holds them.
