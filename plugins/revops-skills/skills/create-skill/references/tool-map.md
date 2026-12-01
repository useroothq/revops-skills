# Tool map

Open this when a skill needs data and you're not sure which Northstar tool holds it. Each line: what you
want, then the call.

## People, accounts, deals

- A list by filter (stage, ICP fit, owner, gone quiet, closing soon): `find { kind: 'people' | 'accounts' | 'deals', filters, sort }`
- Everything about one person, account or deal, ranked for a task: `context { focus, intent }`
- One account's record: `get_account`
- Deal health and chance to close: `deals` (no account: the ranked list; with `account`: that deal)
- Fields the workspace added (custom fields, custom objects): `records` with no arguments to see them, `records` to read or set them

## Calls and emails

- Recent calls and threads, as cards (who, account, summary, next step, tags): `conversations { account?, person?, tags?, since? }`
- Where something was said across calls: `conversations { search: "..." }`
- The exact words of one call or thread: `conversations { ref: "source://..." }`, with `find` for just the passages around a phrase
- Signals and topics across the workspace (pain, competitors, objections): `pulse`

## The ICP and scores

- Read the ICP as written (the buyer, fit segments, disqualifiers, triggers): `activity { scope: { foundation: 'icp' } }`
- Write or replace it: `set_icp { body_md }`
- Score accounts or people against it: `score { identifiers }` (up to 100 per call)

## Work and output

- Tasks: `tasks`
- Log a fact, a touch or a signal on a record: `record`
- What the team knows for good (the ICP, personas, objections, competitors, messaging, voice): `brain`
- Standing rules for deals: `rules`

## Skills

- What reaches this person, and open one: `my_desk`, `my_desk { skill }`, `my_desk { skill, reference }`
- Save a personal skill: `my_desk { save_title, save_body }`
- Give a skill or guideline to the workspace or a role (operators): `assign`
- The log of those changes and undo (operators): `my_desk { changes: true }`, `my_desk { rollback }`
