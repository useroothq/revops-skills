# RevOps skills

The skills Root's agents use to run revenue operations: build the ICP from real deals, review the
pipeline from the evidence, forecast from what buyers said, find the real reason deals are won or lost,
keep the CRM clean, coach reps from their calls.

They are the same skills Root serves to your agent. This repo exists so you can read them, install them
and judge them on their own. It is generated from Root's source on every change
(source commit `e48104a6be6364def18d4b35452a32dbed933d2f`); please open issues here, but changes land in Root.

## The skills

| Skill | What it does |
| --- | --- |
| [Create skill](plugins/revops-skills/skills/create-skill/SKILL.md) | Create new skills, change and improve existing ones, and test that they work. |
| [Build ICP](plugins/revops-skills/skills/build-icp/SKILL.md) | Build the Ideal Customer Profile (ICP) from real data, the won, lost and churned deals, the accounts behind them and what was said on their calls, then save it as the workspace's ICP and four pages. |
| [Classify and score accounts](plugins/revops-skills/skills/classify-and-score-accounts/SKILL.md) | Score accounts and people against the workspace's ICP and sort them into tiers, or classify them with a decision model of the person's own (a segment, a motion, a priority, "worth a founder call"), writing the result onto every record with the reason. |
| [Coach reps from their calls](plugins/revops-skills/skills/coach-reps-from-calls/SKILL.md) | Coach each rep from their own recorded calls over a period, usually the past week. |
| [Keep the CRM clean](plugins/revops-skills/skills/keep-the-crm-clean/SKILL.md) | Scan the open deals and accounts for stale or missing fields, then propose each fix as old value to new value with the quote from a call or email that proves it. |
| [Objections](plugins/revops-skills/skills/objections/SKILL.md) | Help a team see and answer what buyers push back on, from what was actually said on calls and in emails. |
| [Pre-meeting brief](plugins/revops-skills/skills/premeeting-brief/SKILL.md) | Prepare a rep for a meeting from what memory holds about the account: who is attending and what each cares about, where the deal stands, what is still open from earlier conversations, the questions worth asking, and the objections they will likely raise with the answer that worked. |
| [Win/loss](plugins/revops-skills/skills/win-loss/SKILL.md) | Find the real reason each deal was won or lost, from what was said on calls, in emails and in meeting notes, instead of the CRM dropdown a rep picked on the way out. |
| [Pipeline review](plugins/revops-skills/skills/pipeline-review/SKILL.md) | Review the open pipeline from the evidence: what moved, what slipped, what is at risk and the five deals to work this week, each with the buyer's words or a link behind it, plus a live Pipeline dashboard. |
| [Forecast](plugins/revops-skills/skills/forecast/SKILL.md) | Forecast the quarter from what buyers said, not from the stage a rep set: Commit, Best case and Pipeline, each deal placed by the evidence, the deals that decide the quarter, and what moved since last week, plus the live Pipeline dashboard. |
| [Deals going quiet](plugins/revops-skills/skills/quiet-deals/SKILL.md) | Find the open deals where the buyer has gone quiet (no reply or meeting in 14 days by default), each with the last real conversation, the buyer's last words and one suggested next step, in a Quiet deals table. |

Each skill folder holds the skill itself (`SKILL.md`: how to think about the job, what you can set up,
how to build each), and for most a `workflow.md` with the exact steps of the Play that keeps it running.

## What they need

The skills read your company's context and act through Root's tools over MCP: the GTM Brain (your ICP,
positioning and how you sell), the Context Graph (accounts, people, deals and what was said on calls and
in emails), and Plays (work that runs on a schedule or after a call). Connect Root to your agent first:
`https://github.com/usenrthstr` has the setup, and `whoami` tells your agent what it can reach.

Without Root, a skill is still a written method: read it, adapt it, or point it at your own tools.

## Install

**Claude Code**

```bash
claude plugin marketplace add usenrthstr/revops-skills
claude plugin install revops-skills@revops-skills
```

Or copy one folder from `plugins/revops-skills/skills/` into `~/.claude/skills/`.

**Claude (claude.ai and desktop)**: zip a skill's folder and upload it under Settings, Capabilities, Skills.

**Other agents**: each `SKILL.md` is plain markdown with a short YAML header. Give it to your agent as
instructions, or load it the way your agent loads skills.

## License

AGPL-3.0, the same as Root.
