---
name: monthly-marketing-report-builder
description: Turns the month's marketing numbers and goals into an executive or board-ready report with narrative, wins, misses and a next-month plan. Use when a manager has the data and needs a clear written report fast, not another dashboard.
---

# Monthly Marketing Report Builder

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the month is over, the numbers exist, and a report is due to leadership or a client.
- the manager needs narrative and next steps, not just a metrics dump.
- the same report has to be readable by a CEO who does not live in the dashboards.

Do not use this skill to invent results. It writes up the numbers the user provides.

## Required input

- KPIs versus targets for the month: spend, leads or sales, CAC, ROAS, pipeline, whatever the goals were.
- per-channel numbers if a channel breakdown is wanted.
- the goals that were set for the month and any context on wins and misses.
- the audience for the report (board, CEO, client) and its length appetite.
- next-month priorities or budget if a plan section is wanted.
- If a metric is missing, continue with a clearly marked gap instead of inventing it.

## Analysis workflow

1. Open with the one-paragraph verdict: did the month hit its goals, and the single reason why.
2. Lay out KPIs versus targets with the delta and a one-line read on each.
3. Break down by channel only where it changes a decision.
4. Name the two or three wins and the two or three misses honestly, with the cause.
5. Close with the next-month plan tied to the misses and the budget.

## Decision rules

- Lead with the verdict, not the methodology.
- Never round a miss into a win; state it plainly with the cause.
- Include a table or chart only if it changes what the reader decides.
- If a number is missing, show the gap rather than filling it.
- Show a data cut-off date. Conversions and qualified leads from the last weeks are still filling in, so mark those columns as immature and do not compare them with a full month.
- A miss is stated as a miss, with the cause and the source of the cause. A cause from a note is labeled as such.
- Quote deltas with units, for example "-12.7% vs target" or "+$3.50 vs target CPL".
- Never fill a missing number. Show the gap.

## Output format

A report with:

- `Verdict:` one paragraph, goals hit or missed and why
- `KPIs vs target:` table with delta and a one-line read on each
- `By channel:` only where it matters
- `Wins / Misses:` honest, with cause
- `Next month:` plan tied to the misses and the budget

End with `Missing data:` any metric that would change the verdict.

## Practical example

Illustrative made-up account, not a real advertiser.

Input: goals 300 leads, CPL at or below $45, 40 SQLs. Actual 262 leads on $12,700, 27 SQLs so far. Cut-off 9 Oct. Meta was paused 9 days for a creative review (from the user's notes).

- Verdict: missed volume and cost. Leads 262 vs 300 (-12.7%). CPL $48.5 vs $45 (+$3.50). Cause per notes: Meta paused 9 days.
- KPIs vs target: SQLs 27 vs 40, but leads from the last 3 weeks have not matured, so this is a floor, not the result.
- Wins: Search CPL held under target. Misses: Meta gap, no creative backup ready.
- Next month: restart Meta with two creatives ready, and report SQLs again with a 60-day cut-off for mature leads.

Missing data: SQL definition and the last 3 weeks of lead outcomes.

## Guardrails

- Do not invent metrics, causes or results.
- Do not spin a miss as a win.
- Keep it to the length the audience will actually read.
- Mark gaps clearly so the reader knows what is not covered.
