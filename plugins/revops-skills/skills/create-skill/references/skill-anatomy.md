# Skill anatomy

Open this when writing or restructuring a skill. It is the layout every Northstar skill follows, with what
belongs in each part and what doesn't.

## The header

```
---
name: Weekly pipeline review
description: Review the open pipeline every Monday: what moved, what slipped, what needs a decision. Use for "pipeline review", "how's my pipeline", "what slipped this week", "prep my forecast call". For one account use the account plan skill instead.
---
```

- **name**: sentence case, a verb phrase or a noun phrase a person would say. Under 60 characters.
- **description**: under about 1,000 characters. What it does, the phrases that should open it, and the
  neighbour it must not steal from. No angle brackets.

## The body

Sections in this order. Leave out any that don't apply; don't add empty ones.

1. **Title and one paragraph.** What the skill produces and why it matters. The agent reads this first
   to decide how seriously to take the rest.
2. **Core principle** (optional). The one idea that, if the agent remembers nothing else, keeps it on
   track. Example from Build ICP: "Don't interview the person. Their deals and calls have the answers."
3. **Before you start.** What to read first (`activity { scope: { foundation: 'icp' } }`, `records`,
   a file in `brain`) and what must exist. Say what to do when it doesn't ("If there's no ICP yet, say so
   and offer the Build ICP skill").
4. **Steps.** Numbered. Each names the tool and what to look for, and says why when it isn't obvious.
   Say how much is enough ("the 20 most recent", "until you have three examples").
5. **Output.** Exactly what the person gets: a message, a file proposed into `brain`, fields set with `records`,
   scores with `score`. Give the sections, their order and the
   length. If it's saved, say where and who can see it.
6. **After the run.** What to tell the person: what changed, the gaps found, the one or two next moves.
7. **What this skill does not do.** The near-misses and which skill handles them.

## A GTM job skill: three parts

A skill for a GTM job (objections, win/loss, the pre-meeting brief, pipeline review, forecast, quiet deals,
call coaching, CRM cleanup, the ICP) is our expertise for the person's agent. Its header adds `match`, the
words that find it when someone starts on the topic (`my_desk { topic }` matches them):

```
---
name: Objections
order: 10
match: [objection, objections, pushback, push back, too expensive, concerns]
description: ...
---
```

Its body has three parts, in this order, each a `##` heading:

1. **How to think about it.** What good looks like, the common mistakes, how to judge the evidence
   (what counts as proven, what is a hunch). This is what makes the agent's advice worth hearing.
2. **What you can set up.** The options in plain words, one line each: a one-off answer, a live dashboard,
   a page that stays current, a workflow, a section in another output (like the pre-meeting brief). For
   each, when it is the right one.
3. **How to build each.** Per option, under its own `###`: the steps, the memory reads, the quality
   rules, which workflow shape or built-in job, and what the person gets. A workflow's exact steps are not
   copied here: they live in the same folder's `workflow.md` (the playbook the `plays` tool reads,
   `plays { action: "playbook", slug }`), so there is one source per job.

The agent uses it two ways, and every opened job skill says so: when the person is exploring, it suggests
two or three of the setups as its own advice, tied to their data ("You had 14 privacy objections this
quarter. I can ..."); when they ask for one thing, it builds exactly that. It never says "the skill" or
"the playbook".

## Reference files

A skill can carry reference files: long templates, rubrics, glossaries, worked examples. The agent opens
one with `my_desk { skill: "<id>", reference: "<name>" }` only when the skill tells it to. Use them to
keep the skill under about 500 lines. In the skill, say when to open each one:

> For the page layouts, open `references/page-templates.md` before writing.

A personal or workspace skill keeps everything in its body today; put the detail at the end under a
heading like `## Appendix: templates` and point to it from the step that needs it.

## Things that make skills worse

- Rules with no reason. The agent follows them literally and breaks on the case you didn't foresee.
- Example names from one customer baked into the steps. The agent copies them into other work.
- Asking the person for things the tools can answer.
- Output sections "in case": every section should be one the person will read.
- Two skills with overlapping descriptions and no "use X instead" between them.
