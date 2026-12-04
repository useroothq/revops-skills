# RevOps skills

The skills Root's agents use to run revenue operations: build the ICP from real deals, review the
pipeline from the evidence, forecast from what buyers said, find the real reason deals are won or lost,
keep the CRM clean, coach reps from their calls.

They are the same skills Root serves to your agent. This repo exists so you can read them, install them
and judge them on their own. It is generated from Root's source on every change
(source commit `9e776713ff98ca0cc7b1d6c7c6900f664c459ca7`); please open issues here, but changes land in Root.

## The skills

| Skill | What it does |
| --- | --- |
| [Create skill](plugins/revops-skills/skills/create-skill/SKILL.md) | Create new skills, change and improve existing ones, and test that they work. |
| [ICP review](plugins/revops-skills/skills/build-icp/SKILL.md) | Review the Ideal Customer Profile against what actually closed. |
| [Score accounts](plugins/revops-skills/skills/classify-and-score-accounts/SKILL.md) | Score accounts and people against the workspace's ICP and sort them into tiers, each with the reason. |
| [Coach reps from their calls](plugins/revops-skills/skills/coach-reps-from-calls/SKILL.md) | Coach each rep from their own recorded calls over a period, usually the past week. |
| [Keep the CRM clean](plugins/revops-skills/skills/keep-the-crm-clean/SKILL.md) | Scan the open deals and accounts for stale or missing fields, then propose each fix as old value to new value with the quote from a call or email that proves it. |
| [Objections](plugins/revops-skills/skills/objections/SKILL.md) | Help a team see and answer what buyers push back on, from what was actually said on calls and in emails. |
| [Pre-meeting brief](plugins/revops-skills/skills/premeeting-brief/SKILL.md) | Prepare a rep for a meeting from what memory holds about the account: who is attending and what each cares about, where the deal stands, what is still open from earlier conversations, the questions worth asking, and the objections they will likely raise with the answer that worked. |
| [Win/loss](plugins/revops-skills/skills/win-loss/SKILL.md) | Find the real reason each deal was won or lost, from what was said on calls, in emails and in meeting notes, instead of the CRM dropdown a rep picked on the way out. |
| [Pipeline review](plugins/revops-skills/skills/pipeline-review/SKILL.md) | Review the open pipeline from the evidence: the pipeline hygiene score out of 100, what moved, what slipped, what is at risk and the five deals to work this week, each with the buyer's words or a link behind it. |
| [Forecast](plugins/revops-skills/skills/forecast/SKILL.md) | Forecast the quarter from what buyers said, not from the stage a rep set: Commit, Best case and Pipeline, the commit split into evidenced and worth questioning, the questions to ask each rep, our number next to theirs, and what moved since the last review. |
| [Deals going quiet](plugins/revops-skills/skills/quiet-deals/SKILL.md) | Find the open deals where the buyer has gone quiet (no reply or meeting in 14 days by default), each with the last real conversation, the buyer's last words and one suggested next step, in a Quiet deals table you write in your own host. |
| [GTM audit](plugins/revops-skills/skills/gtm-audit/SKILL.md) | Run the full GTM audit: every area of the revenue system scored red, yellow or green, a ranked roadmap with effort and owner and one fix per area in full, and a one-page readout drawn as a leadership deck, an interactive view or a written summary. |

Each skill folder holds the skill itself (`SKILL.md`: what it needs, how to think about the job, what
you can make with it, how to do each), and for some a `tests.md` and `references/`.

## Where they run

In your own agent: Claude Code, Claude or ChatGPT. The agent does the work and writes the result where
it works (an artifact, a canvas, a markdown file). To run one every week, schedule it in your agent (for
example a Claude Code scheduled task).

## What they need

Each skill opens with **What this skill needs**: the data it reads (CRM deals and stage history, calls,
emails, calendar, the GTM Brain) and the Root tools it calls. Your agent checks that first, with
`whoami`, and tells you what is missing and how to connect it before it runs. The tools come from Root
over MCP: the GTM Brain (your ICP, positioning and how you sell), the Context Graph (accounts, people,
deals and what was said on calls and in emails) and metrics computed in code. When Root has no CRM
synced, a skill reads from your agent's own CRM connector (HubSpot or Salesforce) instead.

Without Root, a skill is still a written method: read it, adapt it, or point it at your own tools.

## Install

**Claude Code**

```bash
claude plugin marketplace add useroothq/revops-skills
claude plugin install revops-skills@revops-skills
```

Or copy one folder from `plugins/revops-skills/skills/` into `~/.claude/skills/`.

**Claude (claude.ai and desktop)**: zip a skill's folder and upload it under Settings, Capabilities, Skills.

**Other agents**: each `SKILL.md` is plain markdown with a short YAML header. Give it to your agent as
instructions, or load it the way your agent loads skills.

## License

AGPL-3.0, the same as Root.
