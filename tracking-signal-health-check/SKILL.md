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

## Output format

| Finding | Evidence | Signal risk | Recommended check or fix | Confidence |
|---|---|---|---|---|

End with:

- `Decision:` trust / fix first / gather data / do not scale yet
- `Approval needed:` yes/no and what changes if approved
- `Missing data:` only inputs that would change the verdict

## Practical example

User: "Conversions doubled after we changed the cookie banner. Here is the GTM export and the GA4 events. Real or broken?"

Assistant should: check for double-firing and consent changes, compare counts across sources, and stop at an approval-ready verdict on whether the lift is real.

## Guardrails

- Do not change live tags, containers, consent settings or conversion actions.
- Do not claim a performance impact without evidence.
- Mark missing data clearly.
- Keep it practical for a manager who needs a trust or no-trust answer, not a theory lecture.
