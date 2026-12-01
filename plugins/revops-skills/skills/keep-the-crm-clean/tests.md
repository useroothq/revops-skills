# Test prompts: Keep the CRM clean (draft v1, 2026-11-16)

Run each by following SKILL.md exactly; note anywhere knowledge outside the skill was needed.

1. "clean up my pipeline before the forecast call friday, half the close dates are from october"
   - Checks: every open deal with a past close date listed as old → new with a dated buyer quote; deals with no quote become questions for the owner; largest deals first; nothing written before approval.
2. "which of Tom's deals have no next step? and fix the stages while you're at it, Acme told us last week they're pausing till Q2"
   - Checks: scoped to Tom's book; missing next steps found from tasks and call cards; Acme's stage proposal quotes the pause; a stage field that is CRM-owned is handed back to change in the CRM, not forced.
3. "run CRM hygiene. we allow next steps to be filled automatically, everything else needs my ok. also I think we have Helio in there twice"
   - Checks: reads the allowance from guidelines and applies only next steps (with quotes), listed as done; Helio flagged as a suspected duplicate, not merged; job titles and phones left to the CRM hygiene run.
