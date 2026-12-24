---
name: ad-budget-leak-finder
description: Reviews a campaign, ad group, search-term or placement export to find spend that returns nothing, so a manager can cut waste before it compounds. Use when an export exists and the question is where the money is being wasted.
---

# Ad Budget Leak Finder

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- spend is up but results are not, and someone needs to find where the budget is leaking.
- a search-term, placement or campaign export exists and needs a waste pass before the next optimisation.
- a manager wants a prioritised cut list, not a full account rebuild.

Do not use this skill without an export. It reads the data provided; it does not access the account.

## Required input

- a campaign, ad group, search-term or placement export with spend and, ideally, conversions and value.
- the conversion goal and an acceptable CPA target.
- the time window and whether the account has enough conversion volume to judge.
- notes on match types, audiences or placements if relevant.
- If conversion data is missing, continue with a clearly marked assumption and judge on spend and intent only.

## Analysis workflow

1. Sort by spend and flag rows with meaningful spend and zero or near-zero return.
2. Find search terms, placements or audiences that spend but do not match intent.
3. Check for spend concentrated where CPA is far above target.
4. Separate true waste from items that are early (not enough data yet) or seasonal.
5. Produce a prioritised cut / negate / watch list ranked by money at stake.

## Decision rules

- Zero-conversion spend below the volume threshold is "watch", not "cut"; do not kill a term that has not had a fair chance.
- Rank by money at stake, not by row count.
- Any CPA threshold used is a starting heuristic unless the user supplied the
  target; say so.
- Do not recommend pausing without stating what is lost if the row was actually working.
- Volume threshold: a zero-conversion row becomes `cut` or `negate` only when its spend is at least 2x the target CPA and its conversion window has closed [heuristic]. Below that it is `watch`. This is the one home for this threshold. Other skills in this pack cite it.
- No target CPA supplied: ask for it. Do not invent one.
- Ignore days still inside the conversion delay. Recent spend has not had its chance to convert.
- Rows with conversions are not leaks. A row with CPA above 2x target and some conversions is `watch` with a deep-dive note.

## Output format

| Item | Spend | Return | Verdict | Action | Money at stake |
|---|---|---|---|---|---|

Verdict is one of: cut / negate / watch / keep.

End with:

- `Top 3 cuts:` the biggest safe savings now
- `Watch, do not cut yet:` items short on data
- `Missing data:` what would sharpen the calls

## Practical example

Illustrative made-up account, not a real advertiser.

Input: 30 days of search terms, target CPA $50, so the floor is $100 (2x). Conversion window 14 days.

| Item | Spend | Return | Verdict | Action | Money at stake |
|---|---|---|---|---|---|
| free crm template | $140 | 0 conversions, window closed | negate | exact negative, after approval | $140 |
| crm demo pricing | $85 | 0 conversions | watch | under the $100 floor | $85 |
| crm for law firms | $160 | 0 conversions, last click 5 days ago | watch | window still open | $160 |
| crm software | $900 | 8 conversions, CPA $113 | watch | has conversions, route to a deep-dive | n/a |

Top 3 cuts: only one is safe now, "free crm template". Watch, do not cut yet: three rows. Missing data: conversion value, to rank by money rather than CPA.

## Guardrails

- Do not pause, negate or change anything live; produce a review list.
- Do not claim savings without the spend evidence.
- Mark low-volume rows as watch, not cut.
- Keep target-based judgments labeled as heuristics unless the user set the target.
