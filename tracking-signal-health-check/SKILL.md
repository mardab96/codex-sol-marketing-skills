---
name: tracking-signal-health-check
description: Reviews GTM, GA4, Google Ads, Meta Pixel/CAPI and consent evidence to flag broken, duplicate or missing tracking before a manager trusts a report or scales spend. Use when concrete tracking data must be checked before a reporting or budget decision.
---

# Tracking Signal Health Check

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- reporting numbers look wrong, too good, or disagree with the backend, and someone needs to know if the tracking can be trusted.
- budget is about to move on ROAS or conversion data whose signal quality has not been verified.
- a cookie banner, site change or platform update may have quietly changed what fires.

Do not use this skill for broad analytics strategy. Use it when concrete tracking evidence must be checked before a decision.

## Required input

- GTM container export, tag/trigger list, or tag-assistant/preview screenshots.
- GA4 event list with parameters and key-event flags.
- Google Ads conversion actions and/or Meta Events Manager diagnostics.
- platform reports for the same time window so browser, server and platform counts can be compared.
- the decision at stake: trust the report, scale spend, or cut a channel.
- If an input is missing, continue with a clearly marked assumption instead of inventing what fires.

## Analysis workflow

1. Inventory what should fire, where, and on which events, versus what the evidence shows firing.
2. Check for duplicate events, missing events, wrong parameters and events firing from more than one source.
3. Compare counts across browser, server, GA4 and the ad platform for the same window and flag gaps.
4. Assess consent and click-ID handling for silent signal loss.
5. Rank issues by how much they distort the decision at stake.

## Decision rules

- If the signal is dirty, say the report cannot be trusted yet; do not smooth it over.
- If platform counts and backend disagree, trust the backend for business truth and the platform for delivery mechanics.
- Do not recommend editing live tags or containers without an explicit approval step.
- Mark any impact estimate without evidence as a hypothesis.
- Count-gap bands, on matured days only: platform vs backend difference under 10% is normal, 10% to 25% is investigate, over 25% means the signal is untrusted until explained [heuristic]. This is the one home for these bands. Other skills in this pack cite it.
- Leave out the last 7 days, or the conversion delay if longer, from every comparison [heuristic].
- Bands need a base: with fewer than 100 backend conversions in the window, report absolute counts and say the percent is unstable [heuristic].
- Even inside the band, platform above backend points to a duplicate. Check before scaling.

## Output format

| Finding | Evidence | Signal risk | Recommended check or fix | Confidence |
|---|---|---|---|---|

End with:

- `Decision:` trust / fix first / gather data / do not scale yet
- `Approval needed:` yes/no and what changes if approved
- `Missing data:` only inputs that would change the verdict

## Practical example

Illustrative made-up account, not a real advertiser.

Input: matured week. Backend 150 purchases. GA4 141. Google Ads 118. Meta 162. Backend base 150 clears the 100 floor.

| Finding | Evidence | Signal risk | Recommended check or fix | Confidence |
|---|---|---|---|---|
| GA4 -6.0% | 141 vs 150 | normal band | none | medium |
| Google Ads -21.3% | 118 vs 150 | investigate band, bidding may learn from undercounts | check conversion actions, consent, click ID capture | medium |
| Meta +8.0% | 162 vs 150 | inside band, but above backend | check event_id match between browser and server | low |

Decision: fix first on Google Ads before scaling its budget. Approval needed: yes for any tag or conversion action change. Missing data: consent rate by region.

## Guardrails

- Do not change live tags, containers, consent settings or conversion actions.
- Do not claim a performance impact without evidence.
- Mark missing data clearly.
- Keep it practical for a manager who needs a trust or no-trust answer, not a theory lecture.
