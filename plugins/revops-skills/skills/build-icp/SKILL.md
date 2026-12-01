---
name: build-icp
description: "Build the Ideal Customer Profile (ICP) from real data, the won, lost and churned deals, the accounts behind them and what was said on their calls, then save it as the workspace's ICP and four pages. Use when someone asks to build, refresh, update or rebuild the ICP, define the ideal customer, work out who to target or who to stop selling to, compare best and worst customers, create buyer personas, define an anti-ICP or disqualifiers, or says \"build my ICP\", \"who should we sell to\", \"refresh the ICP\", \"who are we winning with\", \"why do we lose\", \"what does our ideal customer look like\". Works from deals and calls; never starts by interviewing the person. It defines the ICP; to score accounts against it, use Classify and score accounts."
metadata:
  title: "Build ICP"
  match: "icp, ideal customer, ideal customer profile, who should we sell to, best customers, who are we winning with, anti-icp, disqualifiers, buyer personas"
  source: "Root (https://github.com/usenrthstr/revops-skills)"
---
# Build ICP

Build an Ideal Customer Profile by mining what actually happened: which deals were won, which were lost,
what those companies and buyers looked like, and what was said on the calls. The result is the
workspace's ICP (the definition every score in Northstar is measured against) plus four short pages the
team and every agent can read.

**Who reads this.** The ICP feeds the scoring model, and Classify and score accounts reads the pages to
explain scores. So write for a scorer: clear patterns, ranked signals, concrete thresholds. Not
narrative, not long justifications.

**What this skill does not do.** It doesn't score accounts. Classify and score accounts does that, from
the ICP this skill writes.

## The GTM Brain

The ICP lives in the GTM Brain as brain/icp/core.md (read `brain { action: "read" }` first: brain/BRAIN.md, then
`brain { action: "file", path: "brain/icp/core.md" }`): it is the same ICP `set_icp` writes, so keep what is still
true. A segment is its own file in brain/icp/ that links the personas it buys through. Buyer personas are files in
brain/personas/, suggested with evidence (`brain { action: "propose", section: "personas", title, fields, links }`),
not a separate page.

## How to think about it

Don't interview the person. Their deals and calls have the answers. Pull the won and lost deals, look at
the companies and people behind them, read what was said, and let the data tell the story. When the data
genuinely can't answer something, write it under **Data gaps** on the Win-loss page and raise it as a
follow-up after the run. Don't pad the other pages with gap notes.

**A reality check on structured fields.** Loss reason, competitor and similar fields are usually sparse
or unevenly filled. Read alone, they produce confident nonsense. Treat a low fill rate as a warning, not
as truth. That's why step 2, reading the actual calls of lost deals, is required.

- **What good looks like.** Patterns with counts and quotes, ranked signals and concrete thresholds a
  scorer can use. A single deal is an anecdote, not a pattern.
- **Common mistakes.** Interviewing the person instead of reading the deals. Trusting sparse CRM fields.
  Building from open deals. A long narrative nobody scores against.

## What you can set up

- **Build or refresh the ICP now.** Right for "build my ICP": the ICP itself plus four pages.
- **An ICP evidence page.** A workflow that reads the last 12 months of closed deals, once or every quarter,
  and writes the evidence page that feeds the ICP.

## How to build each

### Build or refresh the ICP now

#### Before you start

1. Read the current ICP: `activity { scope: { foundation: 'icp' } }`. If there is one, this run refreshes
   it: keep what the data still supports, change what it doesn't, and say what changed at the end.
2. Read `records` with no arguments to see what fields the workspace has on companies, people and deals, including its
   own (industry, headcount, funding, source, competitor, loss reason, plan, region, anything custom).
3. Check there's enough to learn from: `find { kind: 'deals', filters: { status: 'won' } }` and
   `{ status: 'lost' }`. Rough guide: 10+ won and 10+ lost gives real patterns. With fewer, still run,
   but say plainly the ICP is early, lean more on the calls, and mark thin findings as such.
   With no closed deals at all, stop: say so, and offer to draft a starting ICP from the company's
   website and the calls so far, clearly marked as a hypothesis to refresh once deals close.

#### Step 1: Structured analysis

Pull the cohorts with `find { kind: 'deals', filters: { status: 'won' | 'lost' } }`, page through them
all, and open accounts with `get_account` or `context { focus }` where you need their fields. Churned
accounts are `find { kind: 'accounts', filters: { stage: 'churned' } }`. Skip any dimension whose field
is missing or mostly empty; note it for Data gaps.

**Company patterns** (from accounts):
- Industry: usually noisy free text. Consolidate into a handful of higher-level buckets before counting.
- Headcount and revenue bands
- Funding stage, company age
- Geography
- Any workspace field that looks like it separates wins from losses

**Deal patterns:**
- Win, loss and churn counts and rates
- Deal size distribution
- Sales cycle length (created to close)
- Source or channel
- Stage where losses happen (stage-by-stage loss rate)

**Buyer patterns** (people on won deals: `find { kind: 'people', filters: { account } }` or the people
in `context`):
- Titles, normalised into role buckets (Founder/CEO, Sales leadership, RevOps, Marketing, Eng/Product,
  Sales IC, Finance, Other). Adjust buckets to the customer base.
- Seniority and department if present
- Who was the champion and who signed, by company size

**Anti-ICP baseline** (structured only, a starting point for step 2):
- Top loss reasons where the field is filled
- Industries and sizes that over-represent in losses
- Competitors named in any competitor field

#### Step 2: Lost-deal deep-dive (required)

Structured numbers underfit the lost cohort. Read what actually happened.

**Pick the sample.** Lost deals (and churned accounts) with no loss reason, most recent activity first,
because recent ones have usable calls and emails. Aim for 20 to 30, spread across lost, churned and
disqualified. Skip deals with no conversations.

**For each, read the conversations.** `conversations { account }` lists the cards. Open the last one or
two with `conversations { ref }` (use `find: "price"`, `"competitor"`, `"decided"` and the like to read
only the passages that matter). `conversations { search: "why we went with", account }` helps too.

Record one row per deal with the same six answers:

1. **Primary reason**, from a closed list: `missing-feature`, `chose-competitor`, `went-silent`,
   `price`, `trial-never-engaged`, `champion-left`, `onboarding-problem`, `scope-too-big`,
   `wrong-use-case`, `compliance-or-security`, `timing-not-ready`, `no-budget`, `other`.
   Adjust the list to the product before you start and keep it fixed for the whole sample.
2. **Feature gaps** they named
3. **Competitor** they chose, if any
4. **Company traits** that predicted the loss
5. **Warning signs** before the loss
6. **Recoverable** later, or **permanent**

Keep this table in your working notes. It's the evidence for the Anti-ICP and Win-loss pages; its rows
are not published.

Also read three to five won deals the same way (`conversations { account, tags: ['section:objections'] }`
is a good start): what triggered the purchase, what they were using before, what they say they care
about. That's the win side of Win-loss.

#### Step 3: Synthesis

From steps 1 and 2, work out:

- **Real loss reasons**, distributed, from the deep-dive (not the structured field)
- **Feature gaps**, ranked by how many lost deals cited each
- **Who beats us**: competitors, structured and deep-dive, saying which source each came from. The
  deep-dive usually surfaces several times more than the field.
- **Persona mistakes that predicted losses**: the wrong person on the demo, the wrong buyer type
- **Warning signs before silent losses**
- **Acquisition channel mix** for wins (check every refresh; it shifts)
- **What they replaced**: prior tools or incumbents on wins
- **Buying triggers**: the trigger × prior-tool situation behind wins
- **The sweet spot**: the firmographic band with the best win rate and enough volume to matter

#### Output

### 1. The ICP itself

Write it with `set_icp { body_md }` in the workspace's ICP layout. Open
`references/icp-layout.md` for the exact sections. They are what the scoring model reads: The buyer, Who
is a fit (segments with a 0 to 100 anchor score, best first), Who is NOT a fit (hard disqualifiers),
Trigger signals, Anchors. Keep the `<!-- nous:icp start -->` block if the current ICP has one; Northstar
writes what it learned from closed deals there.

`set_icp` keeps an existing scoring model's learned weights and says so. Tell the person which happened.

### 2. Four pages

Propose them into the Brain's **icp/** folder with `brain { action: "propose", path: "brain/icp/<file>.md", text }`,
one file per thing. A rerun on the same path proposes the next version of that file and keeps the earlier one.
Open `references/page-templates.md` for what each file holds:

- `ICP/icp.md`, title **ICP**: sweet spot, segments, sizes, funding, incumbents, triggers
- `ICP/buyer-persona.md`, title **Buyer persona**: who buys and who champions, by company size
- `ICP/anti-icp.md`, title **Anti-ICP**: disqualifiers, real loss reasons, gaps, competitors, warning signs
- `ICP/win-loss.md`, title **Win-loss**: conversion patterns, prior-tool and persona indexes, data gaps

Each page opens with `## Summary`: two or three sentences, the single most important takeaway for scoring.

### Writing style

- Back every claim with a count: "12 of 34 won deals", never "most".
- Don't name accounts as evidence. Describe the pattern: "mid-contract with an enterprise incumbent:
  near-impossible to switch". Names live in Anchors only.
- Tables for distributions.
- Each page under about 150 lines.
- Clear thresholds over hedges: "headcount over 500 AND an enterprise CRM contract".
- Data gaps go only on Win-loss.

#### After the run

Tell the person, briefly:

- The ICP is saved and the four pages are in Pages > ICP. Say whether the scoring model was built from it
  (new workspace) or kept its learned weights.
- If this was a refresh, the two or three biggest changes.
- Which parts were limited by thin or missing data.
- Two or three concrete fixes that would make the next refresh better ("fill Loss reason on lost deals",
  "add Industry to companies", "add a Competitor field"), as optional next steps.
- The natural next move: "Want me to score your accounts against it?" (Classify and score accounts).

#### Overwrite or snapshot

Each run replaces the ICP and the four pages; earlier versions are kept in their history. If the person
wants a dated snapshot as well, push copies under `ICP/Snapshots/<YYYY-MM-DD> <title>.md`.

### An ICP evidence page, once or every quarter

The ICP workflow. Read the exact steps with
`plays { action: "playbook", slug: "icp", request: "<their words>" }` and set up the one it names.

## What this skill does not do

- Score accounts (Classify and score accounts)
- Interview the person for missing data; gaps become follow-ups
- Draft outreach, build lists, or change deal stages or records
