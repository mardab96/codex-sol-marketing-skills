---
name: channel-revenue-reality-check
description: Turns a pasted spend, conversion and revenue table into a blended read of which channels actually drive revenue, and surfaces the attribution traps distorting the picture. Use when a manager must decide which channel to trust, scale or cut.
---

# Which Channels Actually Drive Revenue

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- the user must decide which channel to scale or cut and the platform numbers disagree with the bank.
- last-click reporting is being used to justify a budget move and nobody has sanity-checked it.
- several channels each claim the same conversions.

Do not use this skill without real numbers. It reads the data the user provides; it does not model attribution from nothing.

## Required input

- a table of channels with spend, conversions and revenue for the same time window.
- the attribution model currently in use: last click, data-driven, or platform-reported.
- the sales cycle length and whether revenue is one-off or recurring.
- backend or CRM revenue for the same window if available, to check platform claims.
- If revenue or backend data is missing, continue with a clearly marked assumption and lower the confidence.

## Analysis workflow

1. Normalize the table: CAC, platform-claimed ROAS and platform-claimed revenue
   share per channel for the same window.
2. Compare platform-claimed conversions against backend/CRM totals and flag double-counting across channels.
3. Separate channels that likely create demand from channels that likely harvest existing demand.
4. Identify where the attribution model is over- or under-crediting a channel.
5. State which read is safe to act on and which needs a holdout or backend check first.

## Decision rules

- Last-click is a starting point, not truth; name where it lies for this data.
- If platform conversions exceed what backend revenue can support, trust the backend.
- Never recommend scaling or cutting on a single-window read without flagging the confidence.
- Any incrementality claim without a test is a hypothesis; label it so.
- Compare platform-claimed revenue with backend revenue for the same matured window. A platform total more than 25% above backend means double counting or attribution overlap: trust the backend [heuristic].
- One window is a hint, not a read. Prefer two non-overlapping windows that agree before recommending a cut or a scale.
- Blended ROAS (backend revenue over total spend) is the safe number. Channel-level revenue splits from platforms are claims.
- Incrementality needs a holdout or geo test. Without one, say `hypothesis`.

## Output format

| Channel | Spend | Platform ROAS | Revenue share (platform claims) | Attribution risk | Read |
|---|---|---|---|---|---|

End with:

- `Safest move:` the one reallocation the data supports now
- `Verify before acting:` the test or backend pull that would raise confidence
- `Missing data:` only what would change the read

## Practical example

Illustrative made-up account, not a real advertiser.

Input: one matured month. Search spend $10,000, platform revenue $42,000. Meta spend $6,000, platform revenue $20,000. Backend revenue $48,000.

| Channel | Spend | Platform ROAS | Revenue share (platform claims) | Attribution risk | Read |
|---|---|---|---|---|---|
| Search | $10,000 | 4.2 | 68% | harvests demand that brand and Meta may create | claim, not proof |
| Meta | $6,000 | 3.3 | 32% | view-through overlap with Search | claim, not proof |

Platforms claim $62,000, backend shows $48,000, a gap of 29% (14,000 of 48,000), above the 25% line. Blended ROAS on backend revenue: $48,000 over $16,000 = 3.0. Safest move: no reallocation on platform ROAS. Verify before acting: a backend revenue split by first-touch source, then a Meta holdout. Missing data: second month for a repeat read.

## Guardrails

- Do not invent revenue, conversions or incrementality.
- Do not present last-click as truth.
- Mark missing backend data clearly and lower confidence accordingly.
- Keep recommendations to what one window of data can honestly support.
