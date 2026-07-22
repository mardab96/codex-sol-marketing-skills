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

## Output format

A report with:

- `Verdict:` one paragraph, goals hit or missed and why
- `KPIs vs target:` table with delta and a one-line read on each
- `By channel:` only where it matters
- `Wins / Misses:` honest, with cause
- `Next month:` plan tied to the misses and the budget

End with `Missing data:` any metric that would change the verdict.

## Practical example

User: "Here are the month's numbers vs target and the channel split. Write the board report. Keep it tight."

Assistant should: lead with the verdict, table the KPIs with deltas, name wins and misses with their causes, give a next-month plan, and flag any missing metric.

## Guardrails

- Do not invent metrics, causes or results.
- Do not spin a miss as a win.
- Keep it to the length the audience will actually read.
- Mark gaps clearly so the reader knows what is not covered.
