---
name: premeeting-brief
description: "Prepare a rep for a meeting from what memory holds about the account: who is attending and what each cares about, where the deal stands, what is still open from earlier conversations, the questions worth asking, and the objections they will likely raise with the answer that worked. One brief for one meeting now, or a workflow that writes one before every external meeting. Use for \"prep me for my call with Acme\", \"brief me before tomorrow's meeting\", \"meeting prep\", \"what should I know before I talk to them\", \"set up briefs before my meetings\". Do NOT use for a full account plan (use the account plan), for a summary after the call (use the after-call review), or for the objections themselves across the book (use Objections)."
metadata:
  title: "Pre-meeting brief"
  match: "pre-meeting brief, premeeting brief, meeting brief, meeting prep, prep for my meeting, prep me, before my meeting, before the call, call prep, brief me, who am i meeting"
  source: "Root (https://github.com/usenrthstr/revops-skills)"
---
# Pre-meeting brief

The minute before a call is when a rep reads anything. A brief that fits on one screen and says who is in
the room, where the deal stands, what is still open and what they will push back on is worth more than a
perfect account plan nobody opens.

## The GTM Brain

Read the GTM Brain before writing: `brain { action: "read" }` gives brain/BRAIN.md first (the rules and the map),
then follow its links (`brain { action: "file", path }`) to the persona each attendee matches, the response that
works for each likely objection (brain/objections/), and how we win against a competitor they named
(brain/competitors/), with the proof points in brain/VALUE-PROP.md and the voice in brain/VOICE.md. Each file links to
the files related to it. The brain is the source for those answers.

## How to think about it

- **What good looks like.** Short and scannable: the people (name, role, what each cares about), where
  the deal stands in one line, what is open from earlier conversations (promises, questions, a pending
  document), two or three questions worth asking, and Likely objections. Under a page.
- **Read before you write.** Every line comes from memory: the account, its deals, its last calls and
  emails. A brief that guesses ("they probably care about ROI") is worse than none.
- **Likely objections are the most useful part.** What this account raised before (date and the buyer's
  words) and what similar accounts raise, each with the answer that worked from the GTM Brain's
  Objections section. No objections in memory: leave the section out, never fill it.
- **Common mistakes.** Restating the whole account history. Listing everyone at the company instead of
  who is in the meeting. Questions the rep could have asked last time. Stale facts presented as current.

## What you can set up

- **One brief now.** "Prep me for my call with Acme": right for the next meeting.
- **A brief before every external meeting.** A workflow, 60 minutes before by default: right when the rep
  has more than a couple of meetings a week.
- **Likely objections in it.** Always on in the brief when memory has them. It gets better once the
  GTM Brain's Objections section has responses (see the Objections skill), because each objection then carries its answer.

## How to build each

### One brief now

1. `context { focus: "<account or person>", intent: "meeting_prep" }` for the account, its people and deal.
2. `conversations { account, since: "90d" }`, then the last one or two calls with `conversations { ref }`.
3. `pulse { focus: "<account domain>" }` for what memory knows by topic, and
   `conversations { account, tags: ["section:objections"] }` for what they pushed back on.
4. `brain { action: "read" }` and the linked objection, persona and competitor files (`brain { action: "file", path }`) for the answer to each objection,
   the persona each attendee matches and how we win against a competitor they named.
5. Give the rep the brief itself, in chat: Purpose and objective, Who is attending, Where the deal
   stands, Open from earlier, Questions to ask, Likely objections (only when there are any). When they
   want one before every meeting, that is a Play, and its own page holds each run's brief.

### A brief before every external meeting

- The workflow: `before_meeting` trigger, `memory {}`, then `agent { action: "premeeting_brief" }`. The
  built-in job writes the sections above and adds Likely objections by itself. Read the exact steps with
  `plays { action: "playbook", slug: "premeeting-brief", request: "<their words>" }`.
- The rep's own focus ("always include the champion's last email") goes in `instructions`.
- Add an email or Slack DM only when asked: the brief is in Artifacts and on the meeting.

## What this skill does not do

- A full account plan: use the account plan.
- A summary or follow-up after the call: use the after-call review.
- The objections across the whole book: use Objections.
